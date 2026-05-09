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

## Production Design

Production does not use capture-all logging. Capture-all discovery generated hundreds of thousands of records and overflowed under normal gameplay spam.

Current production flow:

1. Resolve a fixed allowlist of notify names at monitor startup with `SL_GetStringOfSize`.
2. Store only numeric `stringValue` IDs in the native production target table.
3. In the `VM_Notify` detour, compare `stringValue` against the target table and return immediately for non-target notifies.
4. Queue only matched events into a small native ring.
5. Resolve event names from the static target table, not by scanning the script string pool.
6. For round-transition events, read the confirmed round address off-hook.
7. For box weapon lookup, call the original notify first, then read owner-scoped script child string fields.
8. Publish a compact shared-memory snapshot for the UI.

Current shared-memory snapshot shape:

| Field | Notes |
| --- | --- |
| Version | `6` |
| Event buffer | 128-record circular buffer |
| Event record | Type, value, owner ID, script string ID, name, weapon name |
| Counters | Summary drops, matched notify drops, published notify count |
| Write sequence | Odd/even generation used by the app to avoid reading torn snapshots |

## Used Events

These events drive current app behavior or are intentionally published for UI context. Anything not listed here should be treated as research inventory, not active product behavior.

| Notify | How it is used | Why this event | Used for |
| --- | --- | --- | --- |
| `start_of_round` | Production target. The hook treats it as a trigger, then the worker reads round memory at `0x0233FA10` and publishes that value. | The notify does not carry the round number, but it is the clean transition signal for a new round. | Current round display; Game Timer State round baseline; observed round 1 game-timer baseline; future match-history round boundary. |
| `end_of_round` | Production target. The hook treats it as a trigger, then the worker reads round memory at `0x0233FA10` and publishes that value. | It is the clean transition signal for a completed round. | Current round/session display; Game Timer State round freeze; future match-history round boundary. |
| `end_game` | Production target. Published directly without an extra memory read. | Static and live research did not find a better standalone game-over notify. | Session-ended display; Game Timer State final-value freeze; future match-history persistence trigger. |
| `randomization_done` | Production target. The detour calls the original notify first, then scans owner-scoped script child string fields for a weapon alias ending in `_zm`. | This is the authoritative box-roll result event. It is the only currently proven event that can carry the offered weapon alias. | Box events UI; box tracker widget; future box-roll averages. |
| `chest_accessed` | Published as a box context event without weapon lookup. | It marks a completed box interaction and helps correlate surrounding box flow. | Box events UI and widget context only. Not used for averages. |
| `user_grabbed_weapon` | Published as a box context/acceptance event. Current code also attempts the owner-scoped alias scan, but this is not yet a proven source for averages. | It can distinguish a player accepting the offered weapon from simply rolling the box, but it should not replace `randomization_done`. | Box events UI and widget context only. Not used for roll averages. |
| `box_moving` | Published as a box context event. | Indicates teddy/joker move flow. | Box events UI and widget context only. |
| `weapon_fly_away_start` | Published as a box context event. | Marks the level-wide start of fly-away movement. | Box events UI and widget context only. |
| `weapon_fly_away_end` | Published as a box context event. | Marks the level-wide end of fly-away movement. | Box events UI and widget context only. |
| `arrived` | Published as a box context event. | Indicates box arrival animation completed. | Box events UI and widget context only. |
| `left` | Published as a box context event. | Indicates box departure animation completed. | Box events UI and widget context only. |
| `closed` | Published as a box context event. | Indicates box close animation completed. | Box events UI and widget context only. |

Important box-tracking rule: future roll averages should count `randomization_done`, not `opened`, `chest_accessed`, or `user_grabbed_weapon`. See [BO2 Box Weapon Tracking](BO2-Box-Weapon-Tracking).

## Available Events

These notify names were observed or identified during research and may be useful later. They are intentionally kept as inventory; do not promote one into the production target table without a concrete feature and validation pass.

Base gameplay:

- `zom_kill`
- `death`
- `damage`
- `zombie_death_no_headshot`

Wall weapon and point-spend flow:

- `weapon_bought`
- `spent_points`

Mystery box flow:

- `opened`
- `weapon_grabbed`

Hack/lock box flow:

- `box_hacked_respin`
- `box_hacked_rerespin`
- `box_locked`
- `locked`
- `unlocked`

Internal box control/debug flow:

- `box_spin_done`
- `zbarrier_state_change`
- `kill_chest_think`
- `unregister_unitrigger_on_kill_think`
- `lid_closed`
- `kill_weapon_movement`
- `kill_respin_think_thread`
- `kill_respin_respin_think_thread`
- `mb_hostmigration`
- `stop_open_idle`

Do not treat these box-related strings as emitted high-level notify names without new evidence:

- `initial`
- `arriving`
- `open`
- `close`
- `leaving`
- `away`
- `locking`
- `unlocking`

## Event Evidence

Confirmed live capture:

- `start_of_round`
- `end_of_round`
- `zom_kill`
- `weapon_bought`
- `spent_points`
- Round 1 completion followed by round 2 start
- `randomization_done` with weapon aliases such as `rpd_zm` and `hamr_zm`

Confirmed by script-source or static research, still useful to validate live before product use:

- Mystery-box flow events listed in Available Events
- Hack/lock box flow events listed in Available Events
- Internal box control/debug flow events listed in Available Events

## Timer And History Implications

The Event Monitor provides lifecycle boundaries for timers. It does not publish continuous timer fields, and v1 timers do not use native event ticks as their elapsed-time source.

| Feature | Event Monitor role | Notes |
| --- | --- | --- |
| Round timer start/reset | `start_of_round` lifecycle boundary | Game Timer State captures the current memory-backed game time as the round baseline. |
| Round timer stop/finalize | `end_of_round` lifecycle boundary | Game Timer State freezes the current round timer at the last known good value. |
| Match/game timer | Observed round 1 `start_of_round` lifecycle boundary | Game Timer State starts the in-game timer only after round 1 is observed and a valid Game Timing Read is available. |
| Game-over freeze | `end_game` lifecycle boundary | Game Timer State freezes known timer values and leaves missing timers as placeholders. |
| History persistence trigger | `end_game` lifecycle boundary | Future history work can use this notify to save final stats/events/timers. |

The continuous elapsed-time source is documented in [Confirmed Memory Addresses](Confirmed-Memory-Addresses#game-timing-sources). Treat `end_game` as the production game-over signal; do not wait for a separate `game_over` notify unless live evidence later proves one.

## Implementation Validation

Validated in-game on 2026-04-26 against Steam Zombies `t6zm.exe`.

| Area | Status | Notes |
| --- | --- | --- |
| `VM_Notify` event path | Working | Native monitor publishes matched script notify events to the app without high-frequency external polling. |
| Shared-memory snapshot | Confirmed | Snapshot version is `6`; app reads only stable even write generations to avoid torn event records and decodes `WeaponName[64]`. |
| Production build | Confirmed | `BO2Monitor` `Production|Win32` enables `BO2MONITOR_ENABLE_VM_NOTIFY_HOOK`; non-production builds report `CaptureDisabled` instead of silently claiming hook support. |
| Fallback behavior | Preserved | Polling fallback remains diagnostic/degraded behavior when the hook is unavailable or unsupported. |

## Related Source Files

| File | Purpose |
| --- | --- |
| `BO2Monitor/Hook.cpp` | Production VM notify allowlist, hook detour, and box weapon alias lookup. |
| `BO2Monitor/SharedSnapshot.h` | Snapshot v6 event record includes `WeaponName[64]`. |
| `Services/GameEventMonitor.cs` | Decodes snapshot v6 events and maps notify names to app event types. |
| `Services/GameEventFormatter.cs` | Formats recent game events, box events, and box tracker text. |
| `Widgets/WidgetWindowManager.cs` | Sends formatted box events to the widget window. |
| `tools/Find-BO2BoxWeaponByGhidraLayout.ps1` | Off-hook proof tool for owner fields and alias values. |
