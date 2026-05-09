# In-Game And Round Timers

This page documents the v1 desktop app timer model for the current Steam Zombies `t6zm.exe` build.

## Scope

| Field | Value |
| --- | --- |
| Process | `t6zm.exe` |
| Mode | Zombies |
| Build | Steam Zombies, 32-bit |
| Supported timer scope | Solo v1 |
| Access | Read-only process memory plus Event Monitor lifecycle events |

V1 does not promise co-op pause correctness, timer widgets, timer history, pause badge UI, previous-round history UI, or native Event Monitor shared snapshot timer fields.

Unsupported timing state affects only timer display. Player stats, Event Monitor events, connection status, and widgets should continue to work when timer support is unsupported, invalid, stale, or temporarily unavailable.

## App Model

The Current Game Page renders projected timer text from the Game Connection Snapshot. Presentation code does not know timing addresses, event cursors, pause evidence, or stale-state reasons.

Game Timing Read is separate from Player Stats Read. It reads Steam Zombies timing facts and returns one of these timer-only result states:

| Result | Meaning |
| --- | --- |
| Supported timing | A valid game-time sample is available. |
| Unsupported timing | The detected game has no timing map. |
| Invalid timing source state | Timing state is internally inconsistent or not ready. |
| Inactive lobby state | `sv_running` indicates the game is not in an active match. |
| Generic read failure | Process memory could not be read. |

Game Timer State belongs to the Game Connection Session. It combines Game Timing Read samples with Event Monitor lifecycle events and publishes placeholder, active, or frozen timer display state.

## Timing Sources

| Source | Address / path | Read type | Purpose |
| --- | ---: | --- | --- |
| `sv_running` current value | `0x02A09F00` | byte bool | Coarse active-match gate. `false` means inactive/lobby timer state. |
| `cl_paused` current value | `0x02A09DE0` | int32 bool | Solo pause evidence for display state and diagnostics. |
| Client active pointer | `uint32[0x0119DC04]` | uint32 pointer | Base pointer for client timing fields. |
| Snapshot valid | `clientActivePtr + 0x50` | int32 | Must be `1` before timing is trusted. |
| Game time milliseconds | `clientActivePtr + 0x58` | int32 milliseconds | Primary memory-backed game/level time source. |

The game-time source advances during active play, freezes during true solo pause, resumes after unpause, continues across round transitions, and becomes inactive/zero after post-game lobby state. Round time is computed as `currentGameTimeMs - roundStartGameTimeMs`, where the round baseline is captured from the current game-time source when `start_of_round` is observed.

`sv_running` is a DVAR bool and must be read as one byte. A 2026-05-09 runtime regression showed that reading `0x02A09F00` as int32 can include neighboring bytes and produce a non-boolean value, causing Game Timing Read to report invalid timing even while a match is active.

## Lifecycle Events

| Event | Timer behavior |
| --- | --- |
| `start_of_round` round 1 | Arms or captures the in-game timer baseline and starts the round timer baseline when a valid timing read is available. |
| `start_of_round` later rounds | Starts or resets the round timer baseline. It does not invent a missing in-game timer if round 1 was missed. |
| `end_of_round` | Freezes the current round timer at the last known good value and leaves it visible between rounds. |
| `end_game` | Freezes any known in-game and round timer values. Missing timers remain placeholders. |
| Inactive/lobby timing state | Clears timer state after inactive/lobby state is confirmed. |
| Disconnect or Detected Game change | Clears timer state. |

If a lifecycle event arrives before a valid timing read, Game Timer State keeps a pending baseline and captures it on the first valid timing read. Event Monitor sequence gaps fail closed: timers preserve only trustworthy known values or placeholders until a reset boundary is observed.

## Display Rules

- The in-game timer remains a placeholder until round 1 start is observed for the current match.
- The round timer can start on any observed round start, even when the in-game timer is still a placeholder because round 1 was missed.
- Timers display whole seconds through the shared duration formatter.
- Negative or backward game-time samples are invalid/stale and are not clamped into normal output.
- Generic read failures do not clear final or in-progress values.
- Missing or unsupported timer state projects placeholders.

## Runtime Validation Status

Town solo validation on 2026-05-09 first failed because `sv_running` was read as int32. After changing `sv_running` to a byte read, runtime sampling observed:

- Pre-match Town lobby placeholders while connected to Steam Zombies.
- Round 1 timer values appearing after `start_of_round`.
- Both timers advancing across active play.
- Timers staying stable during pause.
- Timers resuming after unpause.
- Round timer freeze/reset behavior across a round transition.

Do not treat this as full support for every v1 acceptance criterion. Game-over freeze, lobby clear, full process restart repeat, co-op/non-host pause behavior, and full degraded-state runtime behavior require separate validation before broadening the support claim.

## Related Pages

- [Confirmed Memory Addresses](Confirmed-Memory-Addresses)
- [VM Notify Production Events](VM-Notify-Production-Events)
- [Upcoming Feature Recon](Upcoming-Feature-Recon)
