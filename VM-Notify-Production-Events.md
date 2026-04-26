# VM Notify Production Events

## Target

| Field | Value |
| --- | --- |
| Process | `t6zm.exe` |
| Mode | Zombies |
| Build | Steam Zombies, 32-bit |
| Access | Read-only monitoring |
| Hook entry | `VM_Notify` local entry candidate `0x008F31D0` |
| String resolver | `SL_GetStringOfSize` candidate `0x00418B40` |

## Confirmed Runtime Findings

Capture-all discovery confirmed that `VM_Notify` emits stable script notify names for round transitions, zombie kill flow, wall weapon purchases, and mystery-box flow.

Round transition events:

| Notify | Owner | Value source |
| --- | ---: | --- |
| `start_of_round` | `3` | Use notify as trigger, then read round memory |
| `end_of_round` | `3` | Use notify as trigger, then read round memory |

Round number is not present in the captured notify fields. Production should treat `start_of_round` and `end_of_round` as triggers, then read the confirmed round address `0x0233FA10` off-hook.

Zombie kill events:

| Notify | Notes |
| --- | --- |
| `zom_kill` | Cleanest kill signal observed; emitted for killed-zombie path |
| `death` | Very noisy; appears during startup/map activity and should not be used alone |
| `damage` | Useful context but too frequent for a high-level kill signal |
| `zombie_death_no_headshot` | Observed near kill flow after production target expansion |

Wall weapon purchase events:

| Notify | Owner | Notes |
| --- | ---: | --- |
| `weapon_bought` | `3` | Captured once after buying a wall weapon |
| `spent_points` | `3` | Captured with the purchase, but not currently a production target |

## Mystery Box Notify Names

High-signal box events:

| Notify | Meaning |
| --- | --- |
| `chest_accessed` | Full box interaction finished |
| `user_grabbed_weapon` | Player accepted offered box weapon |
| `weapon_grabbed` | Grab sequence resolved |
| `randomization_done` | Weapon/teddy randomization finished |
| `box_moving` | Teddy/joker move path |
| `weapon_fly_away_start` | Level-wide start of fly-away sequence |
| `weapon_fly_away_end` | Level-wide end of fly-away sequence |
| `arrived` | Box arrival animation completed |
| `left` | Box departure animation completed |
| `closed` | Box close animation completed |

`opened` is confirmed as a real box notify, but production intentionally does not track it because `randomization_done` is the useful roll event and now carries the weapon alias. See [BO2 Box Weapon Tracking](BO2-Box-Weapon-Tracking).

Hack/lock box events:

| Notify | Meaning |
| --- | --- |
| `box_hacked_respin` | Hackable-box respin fired |
| `box_hacked_rerespin` | Second-stage hack respin/rerespin |
| `box_locked` | Chest marked locked |
| `locked` | Lock animation/state transition completed |
| `unlocked` | Unlock animation/state transition completed |

Internal box control events, useful for debugging but noisier. `trigger` was validated as too noisy for production and is intentionally excluded:

| Notify | Notes |
| --- | --- |
| `box_spin_done` | Internal end-of-spin control signal |
| `zbarrier_state_change` | Generic state transition notify |
| `kill_chest_think` | Stops chest think thread |
| `unregister_unitrigger_on_kill_think` | Cleanup bridge with `kill_chest_think` |
| `lid_closed` | Lid animation close complete |
| `kill_weapon_movement` | Stops weapon movement threads |
| `kill_respin_think_thread` | Stops first respin think thread |
| `kill_respin_respin_think_thread` | Stops second respin thread |
| `mb_hostmigration` | Box host-migration maintenance signal |
| `stop_open_idle` | Origins-specific open-idle stop notify |

Do not treat these box-related strings as emitted notify names: `initial`, `arriving`, `open`, `close`, `leaving`, `away`, `locking`, `unlocking`. They are state labels/inputs in script flow, not high-level emitted notifies.

## Production Design

Production should not use capture-all logging. Capture-all discovery generated hundreds of thousands of records and overflowed under normal gameplay spam.

Recommended production flow:

1. Resolve a fixed allowlist of notify names at monitor startup with `SL_GetStringOfSize`.
2. Store only numeric `stringValue` IDs in a small production target table.
3. In the `VM_Notify` detour, compare `stringValue` against the target table and return immediately for non-target notifies.
4. Queue only matched events into a small native ring.
5. Resolve event names from the static target table, not by scanning the script string pool.
6. For `start_of_round` and `end_of_round`, read the current round address off-hook and publish that value.
7. For `randomization_done`, call the original notify first, then read the owner-scoped weapon alias from script child variables.
8. Publish a compact shared-memory snapshot for the UI.

Current shared-memory snapshot shape:

| Field | Notes |
| --- | --- |
| Version | `6` |
| Event buffer | 128-record circular buffer |
| Event record | Type, value, owner ID, script string ID, name, weapon name |
| Counters | Summary drops, matched notify drops, published notify count |
| Write sequence | Odd/even generation used by the app to avoid reading torn snapshots |

## Timer And History Implications

The upcoming game/round timer and match-history features do not need a newly confirmed timer address yet.

| Feature | Recommended event source | Notes |
| --- | --- | --- |
| Round timer start | `start_of_round` | Use the native `Tick` already stored in shared snapshot event records. |
| Round timer stop/finalize | `end_of_round` | Freeze or record the completed round duration when this event arrives. |
| Match/game timer | First `start_of_round` or first gameplay event in the current match | Use event ticks to compute elapsed wall-clock time in the app. |
| History persistence trigger | `end_game` | Save final stats/events when this notify arrives. |

Static recon on 2026-04-26 did not find a better standalone writable millisecond timer candidate. Treat `end_game` as the production game-over signal; do not wait for a separate `game_over` notify unless live evidence later proves one.

## Implementation Validation

Validated in-game on 2026-04-26 against Steam Zombies `t6zm.exe`.

| Area | Status | Notes |
| --- | --- | --- |
| `VM_Notify` event path | Working | Native monitor publishes matched script notify events to the app without high-frequency external polling. |
| Shared-memory snapshot | Confirmed | Snapshot version is `6`; app reads only stable even write generations to avoid torn event records and decodes `WeaponName[64]`. |
| Production build | Confirmed | `BO2Monitor` `Production|Win32` enables `BO2MONITOR_ENABLE_VM_NOTIFY_HOOK`; non-production builds report `CaptureDisabled` instead of silently claiming hook support. |
| Fallback behavior | Preserved | Polling fallback remains diagnostic/degraded behavior when the hook is unavailable or unsupported. |

## Current Production Target Set

Base gameplay:

- `start_of_round`
- `end_of_round`
- `end_game`

Mystery box:

- `chest_accessed`
- `user_grabbed_weapon`
- `randomization_done`
- `box_moving`
- `weapon_fly_away_start`
- `weapon_fly_away_end`
- `arrived`
- `left`
- `closed`

## Validation Status

Confirmed by live capture:

- `start_of_round`
- `end_of_round`
- `zom_kill`
- `weapon_bought`
- `spent_points`
- Round 1 completion followed by round 2 start
- `randomization_done` with weapon aliases such as `rpd_zm` and `hamr_zm`

Confirmed by script-source research, still useful to validate with live box interaction:

- Mystery-box events listed above

