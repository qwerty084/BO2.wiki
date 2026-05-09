# Confirmed Memory Addresses

This page records BO2 Zombies memory addresses that have been confirmed for the current Steam `t6zm.exe` build.

## Target

| Field | Value |
| --- | --- |
| Process | `t6zm.exe` |
| Mode | Zombies |
| Bitness | 32-bit |
| Access | Read-only |
| Address type | Absolute process address |

## Local player stats

| Stat | Address | Type | Notes |
| --- | ---: | --- | --- |
| Points | `0x0234C068` | `int32` | Confirmed live and after process restart. |
| Kills | `0x0234C080` | `int32` | Nearby score-block field; confirmed as plausible in live memory. |
| Downs | `0x0234C084` | `int32` | Nearby score-block field; confirmed as plausible in live memory. |
| Revives | `0x0234C088` | `int32` | Nearby score-block field; confirmed as plausible in live memory. |
| Headshots | `0x0234C08C` | `int32` | Nearby score-block field; confirmed as plausible in live memory. |

## Derived player state

| Stat | Address | Type | Status | Notes |
| --- | ---: | --- | --- | --- |
| Local player base | `0x02346AA0` | `address` | Confirmed | Structural base address used by derived player-state reads. |
| Position X candidate | `0x02346AC8` | `float32` | Confirmed | Validated with live movement tracking. |
| Position Y candidate | `0x02346ACC` | `float32` | Confirmed | Validated with live movement tracking. |
| Position Z candidate | `0x02346AD0` | `float32` | Confirmed | Validated with live movement tracking. |

## Player candidates

| Stat | Address | Type | Status | Notes |
| --- | ---: | --- | --- | --- |
| Velocity X | `0x02346AD4` | `float32` | Confirmed | Validated with live movement correlation. |
| Velocity Y | `0x02346AD8` | `float32` | Confirmed | Validated with live movement correlation. |
| Velocity Z | `0x02346ADC` | `float32` | Confirmed | Validated with live movement correlation. |
| Gravity field | `0x02346B2C` | `int32` | Confirmed | Validated as changing plausibly during play. |
| Speed field | `0x02346B34` | `int32` | Confirmed | Validated as changing plausibly during play. |
| Last jump height | `0x02346B64` | `float32` | Confirmed | Validated during jumping. |
| Player info health | `0x02346CD8` | `int32` | Confirmed | Validated with live health correlation. |
| GEntity player health | `0x021C5868` | `int32` | Confirmed | Validated with live health correlation. |
| View angle X | `0x02346C9C` | `float32` | Confirmed | Validated as behaving plausibly. |
| View angle Y | `0x02346CA0` | `float32` | Needs validation | 2026-05-02 look up/down sampling stayed `0`; address is readable but camera-axis semantics remain unclear. |
| Height integer | `0x02346CA4` | `int32` | Confirmed | 2026-05-02 crouch/stand/jump sampling changed `60 -> 40 -> 60`, matching stance height. |
| Height float | `0x02346CA8` | `float32` | Confirmed | 2026-05-02 crouch/stand/jump sampling changed `60 -> 40 -> 60`, matching stance height. |
| Ammo slot 1 | `0x02346ECC` | `int32` | Confirmed | Validated with live ammo correlation. |
| Lethal ammo | `0x02346ED0` | `int32` | Confirmed | Validated with live lethal count correlation. |

## Counter candidates

| Stat | Address | Type | Status | Notes |
| --- | ---: | --- | --- | --- |
| Alternate kills | `0x0234C06C` | `int32` | Confirmed | Validated with live counter behavior. |
| Alternate headshots | `0x0234C098` | `int32` | Confirmed | Validated with live counter behavior. |
| Secondary kills | `0x0234C0C0` | `int32` | Confirmed | Validated with live counter behavior. |
| Secondary headshots | `0x0234C0FC` | `int32` | Confirmed | Validated with live counter behavior. |
| Round candidate | `0x0233FA10` | `int32` | Confirmed | Validated with live round tracking. |

## Game timing sources

These addresses support the desktop app's v1 Steam Zombies solo timers. They are read-only timing inputs, not player stats.

| Source | Address / path | Read type | Status | Notes |
| --- | ---: | --- | --- | --- |
| `sv_running` current value | `0x02A09F00` | byte bool | Confirmed | Coarse active-match gate. Read exactly one byte; int32 reads can include neighboring bytes and falsely produce a non-boolean value. |
| `cl_paused` current value | `0x02A09DE0` | int32 bool | Confirmed for solo pause evidence | High-confidence for true solo in-match pause on the current Steam Zombies Town target. Co-op/non-host semantics are not validated. |
| Client active pointer | `uint32[0x0119DC04]` | uint32 pointer | Confirmed | Pointer to the active client timing block used by Game Timing Read. |
| Snapshot valid | `clientActivePtr + 0x50` | int32 | Confirmed | Must be `1` before game-time samples are trusted. |
| Game time milliseconds | `clientActivePtr + 0x58` | int32 milliseconds | Confirmed | Primary memory-backed game/level time source. Advances during active play, freezes during true solo pause, resumes after unpause, and continues across round transitions. |

Round elapsed time is not read from a separate round timer address. The app captures a game-time baseline when `start_of_round` is observed and computes `currentGameTimeMs - roundStartGameTimeMs`. The confirmed round address `0x0233FA10` remains a round marker only and must be lifecycle-gated.

Rejected timer/pause primitives for this target include `sv_paused`, `com_timescale`, `timescale`, `fixedtime`, and `0x0119DD70` (`cl_delta_0119dd70`). They either did not distinguish true pause or advanced outside active gameplay.

## Additional current-Steam research candidates

| Stat | Address | Type | Status | Notes |
| --- | ---: | --- | --- | --- |
| Legacy health candidate | `0x02346C48` | `int32` | Needs validation | Matches older BO2 Zombies `+0x1A8` health layout, but 2026-05-02 controlled damage/down sampling stayed `0` while confirmed health reads changed `100 -> 40 -> 100`. |
| ADS amount | `0x02346C84` | `float32` | Needs validation | 2026-05-02 ADS/zoom hold and release sampling stayed `0`; no semantic ADS correlation observed. |
| Ammo slot 0 | `0x02346EC8` | `int32` | Needs validation | Same current ammo cluster as confirmed `Ammo slot 1` and `Lethal ammo`; 2026-05-02 fire/equipment sampling stayed `0`. |
| Ammo slot 2 | `0x02346ED4` | `int32` | Needs validation | Research-backed adjacent ammo field in the current local-player inventory block; 2026-05-02 fire/equipment sampling stayed `0`. |
| Tactical ammo | `0x02346ED8` | `int32` | Needs validation | Research-backed adjacent equipment/ammo field; 2026-05-02 fire/equipment sampling stayed `0`. |
| Ammo slot 3 | `0x02346EDC` | `int32` | Needs validation | Research-backed adjacent ammo/equipment field; 2026-05-02 fire/equipment sampling stayed `0`. |
| Ammo slot 4 | `0x02346EE0` | `int32` | Needs validation | Research-backed adjacent ammo/equipment field; 2026-05-02 fire/equipment sampling stayed `0`. |

## Address candidates

| Stat | Address | Type | Status | Notes |
| --- | ---: | --- | --- | --- |
| GEntity array | `0x021C56C0` | `address` | Confirmed | Structural address, not player-facing stat. |
| Zombie0 GEntity | `0x021C9B28` | `address` | Confirmed | Structural address, not player-facing stat. |
| GEntity size | `0x0000031C` | `stride` | Confirmed | Entity stride/size value, not absolute process address. |

## Runtime dvar pointers

These are useful for the upcoming FOV/FPS/movement configurator work. They were validated in active Zombies matches before and after a full `t6zm.exe` restart on 2026-04-26.

| Dvar | Pointer slot / lookup | Live struct | Type | Observed value | Status | Notes |
| --- | ---: | ---: | --- | ---: | --- | --- |
| `cg_fov` | `0x0111810C` | `0x02A18A08` | float | `65` | Observed | Static registration default `65`, min `1`, max `160`. |
| `cg_fovScale` | `0x01116710` | `0x02A18A68` | float | `1` | Observed | Static registration default `1`, min `0.2`, max `2.0`. |
| `cg_fovMin` | `0x0108008C` | `0x02A18AC8` | float | `10` | Observed | Static registration default `10`, min `1`, max `160`. |
| `cg_fovExtraCam` | `0x011168F4` | `0x02A18B28` | float | `30` | Observed | Static registration default `30`, min `1`, max `160`. |
| `cg_fov_default` | `0x029F0540` candidate slot | `0x029F5728` | float | `65` | Observed after restart | Registered in renderer/client setup. |
| `com_maxfps` | `0x025BA4B0` | `0x02A09048` | int | `0` | Observed | Static registration default `0`, min `0`, max `1000`; `0` appears to mean uncapped/default behavior. |
| `r_vsync` | `0x0342AD50` | `0x02A0F168` | bool | `0` | Observed | Static registration default/reset was `1`; active match current value was off. |
| `g_speed` | name-pointer lookup | `0x029F6E08` | int | `190` | Observed | Matches local speed field `0x02346B34`. |
| `player_sprintSpeedScale` | name-pointer lookup | `0x029FFDA8` | float | `1.5` | Observed | Movement tuning dvar. |
| `player_backSpeedScale` | name-pointer lookup | `0x029FFAA8` | float | `0.7` | Observed | Likely target for backward movement speed fix research. |
| `player_strafeSpeedScale` | name-pointer lookup | `0x029FFA48` | float | `0.8` | Observed | Useful movement comparison value. |
| `mapname` | name-pointer lookup | `0x02A32AA8` | string | `zm_transit` | Observed on Town | Base map token; current value pointer observed at `0x02BFD8C4`. |
| `ui_mapname` | name-pointer lookup | `0x02A0A1E8` | string | `zm_transit` | Observed on Town | UI-facing base map token; shared current value pointer observed at `0x02BFD8C4`. |
| `ui_zm_mapstartlocation` | name-pointer lookup | `0x02A0A308` | string | `town` | Observed on Town | Green Run submap/start-location token; current value pointer observed at `0x02BFF664`. |

## Runtime dvar lookup support

These addresses describe the current Steam dvar hash table and helpers observed in Ghidra and validated with read-only live memory reads.

| Item | Address / offset | Status | Notes |
| --- | ---: | --- | --- |
| Dvar bucket head array | `0x029F4548` | Observed live | 1024 bucket heads; bucket index is `dvarHash & 0x3ff`. |
| Dvar name hash | struct `+0x08` | Observed live | Compared by the native lookup against the requested dvar hash. |
| Dvar next pointer | struct `+0x58` | Observed live | Singly linked bucket-chain pointer. |
| Native dvar-by-name helper | `0x006DC400` | Directly validated | cdecl `dvar* (const char*)`; returns `0` for null/empty/missing names and valid structs for known names. |
| Name lowercase/hash helper | `0x008C6DA0` | Static candidate | Lowercases the input dvar name, then calls the lower-level hash lookup. |
| Lower-level hash lookup | `0x008C6D30` | Static candidate | Looks up `0x029F4548 + (hash & 0x3ff) * 4`, then walks `+0x58` until struct `+0x08` matches. |
| Dvar type helper | `0x0065EBC0` | Directly validated | cdecl `int (dvar*)`; returns struct `+0x10`, or `0xD` for null. |
| Dvar string-by-name helper | `0x006622C0` | GSC-context helper | Calls `0x006DC400`, then `0x004188D0`; used by `getdvarint` and `getdvarfloat` wrappers before numeric conversion. Not recommended as an app-thread helper. |
| Dvar value formatter | `0x004188D0` | GSC-context helper | Returns empty string for null dvar, then dispatches through `0x008C6270`; direct app-thread calls faulted for formatted string/int/float values during validation. |
| Dvar formatter dispatch | `0x008C6270` | Static confirmed | Dispatches by dvar type at struct `+0x10`; observed types include bool `1`, float `2`, vector `4`, int `6`, string `8`, color `9`. |
| Dvar vector helper | `0x0054BF10` | Static candidate | Reads three current float/vector values from `+0x18`, `+0x1C`, and `+0x20`. |
| Dvar color component helpers | `0x004FB1D0`, `0x0062A750`, `0x004C5FD0`, `0x0063BCA0` | Static candidate | Read packed color byte lanes from current value `+0x18`, scaled to float. |

Current implementation state:

- The BO2 desktop app does not expose dvar configurator writes.
- BO2-CLI has an internal read-only resolver spike for known dvars. `cg_fov` and `com_maxfps` use pointer-slot metadata; `g_speed`, `player_sprintSpeedScale`, `mapname`, `ui_mapname`, and `ui_zm_mapstartlocation` use bucket-traversal metadata.
- BO2-CLI does not expose arbitrary dvar reads, dvar writes, configurator commands, native helper calls, or generic script-VM calls.

Example direct in-process validation on 2026-04-27 in Town:

| Dvar | Struct from `0x006DC400` | Type from `0x0065EBC0` | Direct current value |
| --- | ---: | ---: | --- |
| empty string | `0x00000000` | `13` | null |
| `bo2_missing_dvar` | `0x00000000` | `13` | null |
| `mapname` | `0x02A32AA8` | `8` | `zm_transit` |
| `ui_mapname` | `0x02A0A1E8` | `8` | `zm_transit` |
| `ui_zm_mapstartlocation` | `0x02A0A308` | `8` | `town` |
| `g_speed` | `0x029F6E08` | `6` | `190` |
| `cg_fov` | `0x02A18A08` | `2` | `65.0` |
| `player_backSpeedScale` | `0x029FFAA8` | `2` | `0.7` |
| `com_maxfps` | `0x02A09048` | `6` | `0` |
| `r_vsync` | `0x02A0F168` | `1` | `false` |

The direct diagnostic was useful once, but a repeat load/rerun crashed the BO2 process. Do not build a repeat diagnostic workflow around running these helpers inside the game. Prefer external read-only bucket traversal, or a production monitor path that calls only the validated resolver/type helpers and reads the dvar value union directly.

Read-only bucket-chain validation:

| Dvar | Struct | Hash | Bucket | Bucket head | Chain evidence |
| --- | ---: | ---: | ---: | ---: | --- |
| `mapname` | `0x02A32AA8` | `0xB4B895C4` | `452` | `0x02A32AA8` | Head is `mapname`. |
| `ui_mapname` | `0x02A0A1E8` | `0x32F384A1` | `161` | `0x02A34968` | Chain reaches `ui_mapname` after four earlier dvars. |
| `ui_zm_mapstartlocation` | `0x02A0A308` | `0xC955B4CD` | `205` | `0x02A0A308` | Head is `ui_zm_mapstartlocation`. |
| `g_speed` | `0x029F6E08` | `0xE2684A3C` | `572` | `0x02A20C88` | Chain reaches `g_speed` after two earlier dvars. |
| `cg_fov` | `0x02A18A08` | `0xF64B6F99` | `921` | `0x02A18A08` | Head is `cg_fov`. |

## Map identity

Green Run validation in active Zombies, paused in round:

| Location | Field | Source | Observed value | Notes |
| --- | --- | --- | --- | --- |
| Town | Base map | `mapname` / `ui_mapname` | `zm_transit` | Read from string dvars above. |
| Town | Start location | `ui_zm_mapstartlocation` | `town` | Distinguishes the Green Run submap. |
| Town | Derived internal token | `zm_transit` + `_gump_` + `town` | `zm_transit_gump_town` | Matches the expected internal map name and loaded-memory string hits. |
| Farm | Base map | `mapname` / `ui_mapname` | `zm_transit` | Rechecked in the same process after loading Farm. |
| Farm | Start location | `ui_zm_mapstartlocation` | `farm` | Same dvar struct `0x02A0A308`; current value pointer observed at `0x02C182F4`. |
| Farm | Derived internal token | `zm_transit` + `_gump_` + `farm` | `zm_transit_gump_farm` | Derived from the same rule; exact scan over `0x01000000-0x04000000` did not find the full token directly. |

Loaded-memory occurrences of `zm_transit_gump_town` were observed at `0x0129C9F0`, `0x012BD218`, `0x012C4D98`, `0x017DAD60`, and `0x02C86904`. Prefer the dvars for app code; treat direct full-token string hits as validation evidence and fallback research only.

## Validation notes

- The points address was found with x86 `cdb.exe` by scanning writable memory for the visible points value.
- The first scan for `630` returned 296 DWORD candidates.
- The selected points address was validated by inspecting the surrounding score/stat block.
- Restart validation confirmed the points display continued working after restarting the game.
- Nearby stat fields were selected from the same score/stat block and from known BO2 Zombies stat layout patterns.
- Live validation confirmed the derived player-state, velocity, gravity, speed, jump-height, health, ammo, round, and counter candidate fields listed above.
- `View angle Y` remains uncertain because 2026-05-02 look up/down sampling still showed `0`; keep it listed as needing more semantic validation.
- `Height integer` and `Height float` were promoted to confirmed read-only stance-height fields after 2026-05-02 crouch/stand/jump sampling changed `60 -> 40 -> 60`.
- The 2026-05-02 BO2-CLI validation pass kept `legacy health`, `ADS amount`, `ammo slot 0`, `ammo slot 2`, `tactical ammo`, `ammo slot 3`, and `ammo slot 4` as needs-validation fields because controlled actions did not produce semantic value changes.
- The additional current-Steam research candidates were kept separate from the confirmed rows because they are structurally well-supported by the current player/inventory cluster and older BO2 Zombies layouts, but they still need live validation on the current Steam build.
- Address-candidate fields are useful support addresses for interpreting memory layout and entity traversal. They are intentionally shown as addresses/stride values rather than gameplay counters.
- Dvar heap struct addresses remained stable across one full process restart during 2026-04-26 validation, but production code should still prefer static pointer slots or name-based lookup over hard-coding heap addresses.
- Map identity on Town should be read as `mapname`/`ui_mapname` plus `ui_zm_mapstartlocation`; validate the same dvars on other maps before expanding the friendly-name lookup table.
- The dvar hash bucket table gives a generic read-only name lookup path: walk all buckets or use known hashes, compare names through struct `+0x00`, then read values according to struct `+0x10`.
- Direct calls validated `0x006DC400` and `0x0065EBC0`, but the formatter/string helpers are context-sensitive. For app work, resolve a dvar pointer and read `+0x18` by type instead of calling `0x004188D0` / `0x006622C0` from an arbitrary thread.

## BO2-CLI write validation boundary

The BO2 desktop app remains read-only. BO2-CLI is separate controlled local/offline testing tooling and currently exposes only verified write targets:

| Target | Address | Command | Range | Status |
| --- | ---: | --- | ---: | --- |
| Local-player points | `0x0234C068` | `points set <value>` | `0` to `2,000,000` | Verified on 2026-05-02: `600 -> 700`, HUD updated, then restored to `600`. |
| Active magazine ammo | `0x02346ECC` | `ammo set <value>` | `0` to `1,000` | Verified on 2026-05-02: `1 -> 2`, HUD updated to `2/32`, then restored to `1`. |

Confirmed read metadata is not write proof. BO2-CLI intentionally has no default `god` writable target, no movement/camera writes, no dvar writes, and no chat/console sending surface.
