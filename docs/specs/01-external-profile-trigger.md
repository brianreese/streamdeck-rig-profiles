# Spec 01 — External profile trigger

- **Status:** Proposed
- **Date:** 2026-12-03
- **Requirement prefix:** `TRG-`. Prefixes in this repository are per spec.
- **Prompted by:** the Mario Kart Arcade GP DX setup
  (`arcade-kart-setup/mkdx.md`). Playnite has to apply a rig profile and know
  whether it worked. Today only a Stream Deck key can apply one.

## What this is for

A rig profile can be applied from outside the plugin: by a Playnite script, a
batch file, or any local program. The caller gets back the same verified,
per-provider result that a key press produces.

The first caller is Playnite's before-start script for Mario Kart. It already
switches the Fanatec base to slot S4 itself, verifies it, and cancels the launch
if it can't. That stays the safety gate (decided by Brian). The trigger adds
everything else in the profile, like the pedals and the lights. It also sets the
wheel slot again, which is redundant.

## Current behaviour

- The plugin sends deep links (`src/providers/aceDriver.js`) and receives none.
- A profile is applied only by `profileKey.js`'s `#switch`. That method also
  repaints every key, shows the toasts, and writes `active-profile.json`
  through `writeState`.
- `active-profile.json` in `%APPDATA%\streamdeck-rig-shared\` means "which
  human is at the rig". `src/rigState.js` keeps it separate from
  `rig-flags.json` because companion plugins read it as a safety signal.
  Nothing in the sibling repositories reads it yet.

## Transport: a request file and a result file

**Decision.** A caller writes a request file into a directory under
`%APPDATA%\streamdeck-rig-shared\`. The plugin watches that directory. It
applies the profile and writes a result file beside it, which it updates as each
provider's `verify()` returns.

Alternatives considered:

| Option | Why not |
|---|---|
| Incoming `streamdeck://` deep link | One-way, so there is no result to read back. Delivering one raises the Stream Deck window (`[bug][deep-link-steals-focus]`), which is worst while a full-screen game is starting |
| HTTP endpoint on the editor server | That server runs only while the editor is open, on an ephemeral port with a per-start token. A permanent loopback listener can also be reached from any web page in the browser. A file can only be written by a local process running as the user |
| Named pipe | Works, but every caller needs a client for it. A file can be written from PowerShell, a batch file or Node with no client code |

The plugin already talks to other programs through this directory
(`active-profile.json`, `rig-flags.json`), and it already depends on `chokidar`.

The same transport could carry the ace-driver → race-launcher message and fix
`[bug][deep-link-steals-focus]` (option (c) in the backlog). That needs the race
launcher to read it, so it is a separate change with an issue in that repository
(ADR-0013). It is not part of this spec.

### Files

```
%APPDATA%\streamdeck-rig-shared\
  requests\<requestId>.json     written by the caller, deleted by the plugin
  results\<requestId>.json      written by the plugin, read by the caller
```

Request:

```json
{
  "version": 1,
  "requestId": "k3v9q2m8x7",
  "action": "activate-profile",
  "profileId": "mario-kart",
  "createdAt": "2026-12-03T18:04:11.204Z",
  "requestedBy": "playnite: Mario Kart Arcade GP DX"
}
```

Result:

```json
{
  "version": 1,
  "requestId": "k3v9q2m8x7",
  "profileId": "mario-kart",
  "state": "done",
  "status": "verified",
  "summary": "all hardware confirmed",
  "results": [
    { "providerId": "fanatec-base", "label": "Fanatec Wheelbase", "status": "verified", "detail": "wheelbase confirmed Setup 4" },
    { "providerId": "moza", "label": "MOZA mBooster", "status": "verified", "detail": "pedal confirmed from \"Kart Brake\" peak force 20.00kg" }
  ],
  "acceptedAt": "2026-12-03T18:04:11.260Z",
  "finishedAt": "2026-12-03T18:04:33.812Z"
}
```

`status` and each provider's `status` use the existing values in
`src/providers/status.js`. `state` is one of `accepted`, `running`, `done` or
`rejected`.

## Requirements

### Requests

- **TRG-1.** The plugin MUST watch `requests\` under the shared state directory
  for as long as it runs, and MUST create the directory at startup if it is
  missing.
- **TRG-2.** A caller MUST write a request to a temporary name and rename it to
  `<requestId>.json`. The plugin MUST ignore any file in `requests\` that does
  not end in `.json`.
- **TRG-3.** `requestId` MUST be an opaque random string chosen by the caller,
  1 to 64 characters from `[A-Za-z0-9_-]`, and MUST match the file name
  (ADR-0005).
- **TRG-4.** The plugin MUST delete a request file once it has read it, whether
  it accepts the request or rejects it.
- **TRG-5.** The plugin MUST reject a request whose `createdAt` is more than 15
  seconds old when the plugin reads it, with reason `expired`.

  #### Scenario: the plugin starts after the request was written
  - GIVEN a request written at 18:04:11 while the plugin was not running
  - WHEN the plugin starts at 18:20:00 and finds it
  - THEN the profile is not applied
  - AND the result has `state: "rejected"` and `reason: "expired"`

  *Rationale.* A switch nobody is waiting for any more must never happen. A
  request left behind by a crashed caller would otherwise change the rig the
  next time Stream Deck starts, possibly with a child in the seat.

- **TRG-6.** The plugin MUST reject a request whose `version` it does not know,
  whose `action` is not `activate-profile`, or whose `profileId` names no
  stored profile. The reason MUST say which of these it was.
- **TRG-7.** The plugin MUST reject a request for a profile marked
  `restricted`, with reason `restricted`.

  #### Scenario: a script asks for the full-torque profile
  - GIVEN Brian's profile is marked `restricted`
  - WHEN any request names it
  - THEN nothing is applied
  - AND the result is `rejected` with reason `restricted`

  *Rationale.* On a key, a restricted profile needs a one-second hold. That
  makes the dangerous direction a deliberate act. A file can't show that a
  person meant it, and any Playnite game's script can write one.

### Applying

- **TRG-8.** An accepted request MUST be applied through the same code path as
  a key press: the same providers, ordering, key repaint, toasts and
  `active-profile.json` write.
- **TRG-9.** The plugin MUST apply at most one profile at a time, whether it
  came from a key or a file. Requests MUST be handled in the order they are
  read.

  #### Scenario: two requests close together
  - GIVEN a request for profile A is running
  - WHEN a request for profile B arrives
  - THEN B's result reads `state: "accepted"` until A's switch has finished
  - AND B's switch then runs to completion

- **TRG-10.** The plugin MUST write the result file with `state: "accepted"`
  within one second of reading the request.

  *Rationale.* A caller that sees no result can then tell "the plugin isn't
  running" (nothing in a few seconds) from "the pedals are slow" (accepted,
  then 20 seconds of running). Pedal curves take about 20 seconds today.

- **TRG-11.** The plugin MUST rewrite the result file each time a provider
  reports, with `state: "running"` and that provider's line added to
  `results`.
- **TRG-12.** The final result MUST have `state: "done"` and the aggregate
  `status` that `applyProfile` returns. A provider status there MUST be the
  one its own `verify()` returned. It MUST NOT be raised because the command
  was sent.
- **TRG-13.** Every write of a result file MUST be atomic: a temporary file
  renamed over the target.
- **TRG-14.** The plugin SHOULD delete result files more than one hour old,
  at startup and after each request.

### Callers

- **TRG-15.** The repository MUST ship one PowerShell caller,
  `tools/Invoke-RigProfile.ps1`, that writes a request, waits for its result,
  and prints each provider's line.
- **TRG-16.** The caller MUST exit 0 only when the final `status` is
  `verified`. Any other status MUST exit non-zero, with one code each for:
  not verified, rejected, and no result.
- **TRG-17.** The caller MUST give up with "the rig profiles plugin is not
  running" if no `accepted` result appears within 5 seconds. It MUST give up
  if no `done` result appears within 60 seconds.
- **TRG-18.** The caller MUST NOT apply anything itself or fall back to another
  route when the plugin does not answer.

### Kart-specific use

Guidance, not requirements. Playnite's before-start script runs the caller
after `enter-kart-slot.ps1` and waits for it. If the caller exits non-zero,
the script decides. A pedal failure is not a safety failure, because the wheel
slot is already verified by then. The recommended handling is to show the
caller's output and let the launch go ahead. Waiting adds about 20 seconds to
the launch, which ensures the pedals are written before the game starts.

## What this must not do

- Activate a restricted profile (TRG-7).
- Act on a request nobody is waiting for (TRG-5).
- Report success the hardware didn't confirm (TRG-12).
- Change who `active-profile.json` says is at the rig in any way a key press
  wouldn't (TRG-8). Whether a game profile should be written there at all is
  open question 1.
- Replace Playnite's own verified S4 switch as the kart safety gate.

## Open questions

### 1. Is a game profile a person?

**For Brian.** Applying any profile writes its id to `active-profile.json`,
the file that says which human is at the rig. A "Mario Kart" profile is not a
person. It is a hardware setup that a child uses.

The kart profile has to set the wheel slot and the pedals. Both providers are
declared profile-only (`contexts: ['profile']`), so it cannot be a Mode
without changing that.

| Option | What `active-profile.json` says during kart | Cost |
|---|---|---|
| **A. A profile, as today** | `"mario-kart"` | The file no longer always names a human. A consumer must treat an id it doesn't recognise as the most restricted person. No consumer exists yet, so this costs nothing today |
| **B. A Mode** | Whoever was there before, for example `"brian"` | fanatec-base and moza would have to allow `mode`. A consumer would then think Brian is at the rig while a child drives on the kart slot. After the game exits, the base stays on S4 while the file still says Brian |
| **C. A third kind, "setup"** | The person, plus a separate `"setup": "mario-kart"` | A new concept, a schema change to `active-profile.json`, and an editor change. It can say both "a child" and "kart" at once, which neither A nor B can |

**Recommendation: A, plus one added rule.** Any reader of
`active-profile.json` treats an unknown id as the most restricted person.
That fails in the safe direction, and it needs no new concept. If a consumer
ever needs to know both the person and the game, C is the upgrade, and A
doesn't block it.

This spec's requirements hold under any of the three. TRG-8 says only that
the trigger does whatever a key press does.

### 2. Should Modes be triggerable too?

Not in this version. `action` is a field so that `activate-mode` and
`deactivate-mode` can be added without a version change.

## Sequencing

1. Extract `profileKey.js`'s `#switch` into a module both the key and the
   trigger call (TRG-8, ADR-0002). Pure refactor, with existing tests green.
2. `src/trigger/` with the watcher, request validation and result writer,
   each in its own file, with tests on injected paths.
3. `tools/Invoke-RigProfile.ps1`.
4. Wire into `enter-kart-slot.ps1` in `arcade-kart-setup`. That is a separate
   repository, so it is a separate change.
