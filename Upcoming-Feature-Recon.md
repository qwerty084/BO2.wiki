# Upcoming Feature Recon

Research date: 2026-04-26.

Target: current Steam Zombies `t6zm.exe`, 32-bit.

Scope: future app features for backward movement speed, FOV/FPS configuration, chat/console interaction, and history persistence, plus historical recon notes for the now-implemented v1 round/game timers. Keep implementation notes read-only unless a future design explicitly chooses a safe in-game command/config path. Do not document memory-writing procedures here.

## Tooling Used

| Tool | Result |
| --- | --- |
| Ghidra 12.0.4 headless | Confirmed static dvar registrations, command registrations, notify/script layout, and selected global references. |
| x32dbg headless | Binary starts and accepts script/command options, but the validation run did not produce useful command output before shutdown. Prefer x32dbg GUI for small live inspections, or read-only process-memory probes for repeatable value validation. |
| Read-only live process inspection | Validated active-match stat/player fields and live dvar structs, then repeated after a BO2 restart. |
| Short-lived in-process dvar diagnostic | Directly called the native dvar lookup/type helpers in Town and compared returned dvar pointers against direct struct reads. |

## Timer And History

The 2026-04-26 read-only increasing-counter scan over `0x01000000-0x04000000` did not find a clean standalone millisecond timer candidate. Later timer-source validation identified a memory-backed client game-time primitive now used by the desktop app's v1 timers.

Current timer design:

| Feature | Source | Notes |
| --- | --- | --- |
| Game time source | `int32[uint32[0x0119DC04] + 0x58]` | Primary memory-backed game/level time. It advances during active play and freezes during true solo pause. |
| Active-match gate | `sv_running` at `0x02A09F00` | DVAR bool current value. Read as a byte, not int32. |
| Pause evidence | `cl_paused` at `0x02A09DE0` | Int32 bool; useful solo pause evidence, but co-op/non-host pause semantics are not validated. |
| Round timer | Existing `start_of_round` and `end_of_round` notify events plus memory-backed game time | Capture the current game-time value at `start_of_round`; compute elapsed as current game time minus the round baseline; freeze/finalize on `end_of_round`. |
| Game timer | Observed round 1 `start_of_round` plus memory-backed game time | Start only after observed round 1 for the current match and a valid Game Timing Read. Do not invent a baseline after a late connect. |
| History save trigger | Existing `end_game` notify target | Treat `end_game` as the reliable game-over signal. Persist current stats, recent events, timers, box rolls, and final timestamps when this event arrives. |

Do not build the history feature around a string named `game_over`: static search found `end_game` as the existing production target, while `game_over` did not produce a useful referenced command/notify path in this pass.

Current timer documentation lives in [In-Game And Round Timers](In-Game-And-Round-Timers). Exact timing addresses are listed in [Confirmed Memory Addresses](Confirmed-Memory-Addresses#game-timing-sources).

## Map Name Detection

Live Town validation after BO2 restart found the map identity split across dvars:

| Dvar | Static name | Live struct | Type | Observed value | Notes |
| --- | ---: | ---: | --- | --- | --- |
| `mapname` | `0x00BC617C` | `0x02A32AA8` | string | `zm_transit` | Engine/base map name. |
| `ui_mapname` | `0x00C1B074` | `0x02A0A1E8` | string | `zm_transit` | UI-facing base map name. |
| `ui_zm_mapstartlocation` | `0x00C42324` | `0x02A0A308` | string | `town` | Zombies start-location/submap token. |
| `ui_zm_gamemodegroup` | `0x00BEBB0C` | `0x02A371E8` | enum/int | `1` | Not a useful map string in this pass. |

The full internal Town name, `zm_transit_gump_town`, was also present in loaded map memory at `0x0129C9F0`, `0x012BD218`, `0x012C4D98`, `0x017DAD60`, and `0x02C86904`. These looked like loaded asset/string-pool occurrences rather than the best primary app source.

A Farm recheck in the same BO2 process confirmed the same dvar struct for `ui_zm_mapstartlocation` changed to current/latched value `farm` with current value pointer `0x02C182F4`. `mapname` and `ui_mapname` stayed at `zm_transit`. An exact read-only scan for `zm_transit_gump_farm` over `0x01000000-0x04000000` returned no direct hits, so full-token memory strings should remain validation evidence only, not the primary source.

Recommended app design:

| Step | Source | Result |
| --- | --- | --- |
| 1 | Read `mapname` or `ui_mapname` | Base map token, currently `zm_transit`. |
| 2 | Read `ui_zm_mapstartlocation` | Submap/start location, currently `town`. |
| 3 | If base map is `zm_transit` and start location is non-empty, derive `base + "_gump_" + startLocation` | Current Town full internal token: `zm_transit_gump_town`. |
| 4 | Use a small lookup table | Convert tokens to friendly labels such as `Town`; keep fallback display as the raw token. |

For maps without a start-location split, fall back to the base `mapname` value. Validate the same dvars on at least one non-Green-Run map before treating this as complete.

Current implementation state: BO2-CLI has an internal read-only dvar resolver definition for `mapname`, `ui_mapname`, and `ui_zm_mapstartlocation`. The BO2 desktop app does not yet expose map identity UI or history persistence.

## FOV Configurator

Ghidra confirmed FOV dvar registrations in `FUN_004f3710`. Live process inspection confirmed matching dvar structs in an active Zombies match.

| Dvar | Pointer slot / source | Live struct | Type | Current | Default | Range / notes |
| --- | ---: | ---: | --- | ---: | ---: | --- |
| `cg_fov` | `0x0111810C` | `0x02A18A08` | float | `65` | `65` | Static registration: default `65`, min `1`, max `160`, flags `0x80`. |
| `cg_fovScale` | `0x01116710` | `0x02A18A68` | float | `1` | `1` | Static registration: default `1`, min `0.2`, max `2.0`, flags `0x80`. |
| `cg_fovMin` | `0x0108008C` | `0x02A18AC8` | float | `10` | `10` | Static registration: default `10`, min `1`, max `160`, flags `0x80`. |
| `cg_fovExtraCam` | `0x011168F4` | `0x02A18B28` | float | `30` | `30` | Static registration: default `30`, min `1`, max `160`, flags `0x80`. |
| `cg_fov_default` | `0x029F0540` candidate slot | `0x029F5728` | float | `65` | `65` | Registered in `FUN_00623020`; validated after restart. |

Observed dvar struct shape:

| Offset | Meaning observed |
| ---: | --- |
| `+0x00` | ASCII name pointer |
| `+0x0C` | Flags |
| `+0x10` | Type (`2` for float, `6` for int) |
| `+0x18` | Current value |
| `+0x28` | Latched value |
| `+0x38` | Reset/default value |

Future configurator should prefer a safe dvar/config/command abstraction. Do not hard-code heap dvar struct addresses as the only path; use pointer slots or name lookup where possible.

Current implementation state: BO2-CLI has an internal read-only resolver definition for `cg_fov`; no FOV write/configurator command is exposed.

## FPS Configurator

Ghidra confirmed `com_maxfps` registration in `FUN_0088a0d0`. Live process inspection confirmed the dvar struct in an active match.

| Dvar | Pointer slot | Live struct | Type | Current | Default | Range / notes |
| --- | ---: | ---: | --- | ---: | ---: | --- |
| `com_maxfps` | `0x025BA4B0` | `0x02A09048` | int | `0` | `0` | Static registration: default `0`, min `0`, max `1000`, flags `0x1`. `0` appears to mean uncapped/default behavior. |
| `r_vsync` | `0x0342AD50` | `0x02A0F168` | bool | `0` | `1` | Static registration in renderer dvar setup; active-match current value was off. |

Related timing dvars also confirmed:

| Dvar | Pointer slot | Live struct | Type | Current | Notes |
| --- | ---: | ---: | --- | ---: | --- |
| `com_timescale` | `0x02538A74` | `0x02A09B88` | float | `1` | Static range includes `0.001` to `10`. Not an FPS limiter; useful for diagnostics only. |
| `timescale` | `0x025BA47C` | `0x02A09BE8` | float | `1` | Gameplay speed/time scaling dvar; do not use for FPS configuration. |

Current implementation state: BO2-CLI has an internal read-only resolver definition for `com_maxfps`; no FPS write/configurator command is exposed.

## Backward Movement Speed

Live dvar structs were found by scanning for dvar records whose name pointer matched the static string addresses. Ghidra did not produce normal code xrefs for these names, but live values were stable across one full BO2 restart.

| Dvar | Static name address | Live struct | Type | Current/default | Notes |
| --- | ---: | ---: | --- | ---: | --- |
| `g_speed` | `0x00BC725C` | `0x029F6E08` | int | `190` | Matches the already-confirmed local speed field value `0x02346B34 = 190` in the active match. |
| `player_sprintSpeedScale` | `0x00BC52D4` | `0x029FFDA8` | float | `1.5` | Sprint speed multiplier. |
| `player_backSpeedScale` | `0x00C0C32C` | `0x029FFAA8` | float | `0.7` | Likely target for a backward-movement-speed fix. |
| `player_strafeSpeedScale` | `0x00C54408` | `0x029FFA48` | float | `0.8` | Useful comparison when designing movement presets. |

Future design should expose user-facing presets and validation, not raw memory edits. If the fix is implemented through dvars, use a safe command/config path and clearly constrain values.

Current implementation state: BO2-CLI has an internal read-only resolver definition for `g_speed` and `player_sprintSpeedScale`. `player_backSpeedScale` remains research evidence and is not exposed as a CLI command or writable target.

## Script Dvar Lookup

BO2 includes script-facing dvar lookup names in `t6zm.exe`: `getdvar`, `getdvarint`, `getdvarfloat`, `getdvarvector`, `getdvarcolorred`, and related set/reset variants. The binary also contains the shared error text `getdvar* expecting string or hash, given %s`, which supports the public GSC model where script calls pass the dvar name as argument 0.

Current status:

| Topic | Status | Notes |
| --- | --- | --- |
| GSC API existence | Confirmed by local strings and public BO2 script evidence | Examples use `getDvar("name")`, `getDvarFloat("name")`, and `getdvarint("name")`. |
| BO2 GSC wrapper cluster | Observed in Ghidra | Interpreter cases `0x68-0x6f` call dvar wrappers at `0x008F39E0-0x008F3E90`. |
| Native dvar-by-name lookup | Directly validated in-process | `0x006DC400` is callable as cdecl `dvar* (const char*)`; it returns null for empty/missing names and valid dvar structs for known names. |
| Current app-facing read path | Confirmed separately | The map-name checks read the dvar struct directly with read-only `ReadProcessMemory`; they did not call GSC. |
| Recommended implementation direction | Native dvar lookup or validated dvar slots | Calling the GSC builtin directly from native code would require valid script VM argument/return state, so it is not the first choice for the app. |

Ghidra wrapper mapping:

| VM case | Function | Inferred script builtin | Native path |
| ---: | ---: | --- | --- |
| `0x68` | `0x008F39E0` | `getdvar` | Resolves by name through `FUN_006DC400`, reads string through `FUN_004188D0`. |
| `0x69` | `0x008F3A70` | `getdvarint` | Reads dvar string through `FUN_006622C0`, then converts to int with `FUN_00A6CC1A`. |
| `0x6A` | `0x008F3B00` | `getdvarfloat` | Reads dvar string through `FUN_006622C0`, then converts to float with `_atof`. |
| `0x6B` | `0x008F3BA0` | `getdvarvector` | Resolves dvar, checks type with `FUN_0065EBC0`, reads `+0x18/+0x1C/+0x20` via `FUN_0054BF10`. |
| `0x6C-0x6F` | `0x008F3CB0`, `0x008F3D50`, `0x008F3DF0`, `0x008F3E90` | `getdvarcolor*` | Reads packed color bytes from current value at `+0x18` and scales to float. Byte order appears to be red, green, blue, alpha. |

Native helper details:

| Function | Inferred role | Evidence |
| ---: | --- | --- |
| `0x006DC400` | Dvar lookup by non-empty name | Called by the GSC dvar wrappers and many UI/menu dvar paths; returns `0` for null/empty names. |
| `0x008C6DA0` | Lowercase/hash name, then lookup | Walks the input chars through `_tolower`, then calls `0x008C6D30`. |
| `0x008C6D30` | Dvar lookup by hash | Uses `0x029F4548 + (hash & 0x3ff) * 4`; walks dvar `+0x58` until dvar `+0x08` hash matches. |
| `0x006622C0` | Dvar get string by name | Calls `0x006DC400`, then `0x004188D0`; valid in GSC/game context, but not a safe generic app thread helper. |
| `0x004188D0` | Dvar current value to string | Returns empty string for null dvar, copies current value union, then dispatches through `0x008C6270`. Formatted values call the game's formatter and failed from the foreign diagnostic thread. |
| `0x008C6270` | Dvar value formatter dispatch | Uses dvar type at `+0x10`; confirmed jump-table entries include type `1` bool, `2` float, `6` int, `8` string, `9` color. |
| `0x0065EBC0` | Dvar type helper | Directly validated as cdecl `int (dvar*)`; returns dvar `+0x10`, or `0xD` for null. |
| `0x0054BF10` | Dvar vector reader | Reads current vector floats from `+0x18`, `+0x1C`, and `+0x20`. |
| `0x004FB1D0`, `0x0062A750`, `0x004C5FD0`, `0x0063BCA0` | Dvar color component readers | Read byte lanes `0`, `8`, `16`, and `24` from current packed color at `+0x18`, scaled by the global `1/255` float. |

Direct in-process validation in Town on 2026-04-27:

| Name | `0x006DC400` result | Type helper | Direct current value | Notes |
| --- | ---: | ---: | --- | --- |
| empty string | `0x00000000` | `13` | null | Confirms empty names do not resolve. |
| `bo2_missing_dvar` | `0x00000000` | `13` | null | Confirms missing names do not resolve. |
| `mapname` | `0x02A32AA8` | `8` | `zm_transit` | Name/hash matched the read-only bucket validation. |
| `ui_mapname` | `0x02A0A1E8` | `8` | `zm_transit` | Shared current string pointer with `mapname` in this run. |
| `ui_zm_mapstartlocation` | `0x02A0A308` | `8` | `town` | Confirms the current Green Run submap token during Town validation. |
| `g_speed` | `0x029F6E08` | `6` | `190` | Current int read from dvar `+0x18`. |
| `cg_fov` | `0x02A18A08` | `2` | `65.0` | Current float read from dvar `+0x18`. |
| `player_backSpeedScale` | `0x029FFAA8` | `2` | `0.7` | Relevant to backward movement speed fix. |
| `com_maxfps` | `0x02A09048` | `6` | `0` | Relevant to FPS configurator. |
| `r_vsync` | `0x02A0F168` | `1` | `false` | Bool formatter returns constant string `"0"`; direct value is still better for the app. |

Important boundary from the same test: `0x004188D0` / `0x006622C0` returned the empty-string constant for null inputs and the `"0"` constant for false bool, but formatted string/int/float values faulted from the diagnostic thread. The wrappers are meant to run inside valid game/script context; app code should resolve the dvar pointer and read the current value union by type instead of calling the formatter from its own thread.

The large public script function name table contains the dvar names at `0x00D63B5C-0x00D63B78`: `getdvar`, `getdvarcoloralpha`, `getdvarcolorblue`, `getdvarcolorgreen`, `getdvarcolorred`, `getdvarfloat`, `getdvarint`, and `getdvarvector`. Its table index for `getdvar` is `0x227`; this is not the same as the VM interpreter case `0x68`, so treat the name table as compiler/name metadata rather than the runtime wrapper dispatch table.

Observed direct dvar layout used by the read-only probes:

| Offset | Meaning observed |
| ---: | --- |
| `+0x00` | Dvar name pointer |
| `+0x08` | Lowercase name hash used by the dvar lookup table |
| `+0x0C` | Flags |
| `+0x10` | Type (`2` float, `4` vector, `6` int, `8` string, `9` color observed/inferred) |
| `+0x18` | Current value; string dvars store the current string pointer here |
| `+0x28` | Latched value; string dvars store the latched string pointer here |
| `+0x38` | Reset/default value; string dvars store the reset/default string pointer here |
| `+0x58` | Next pointer in the dvar hash bucket chain |

Read-only live validation of the hash bucket table:

| Dvar | Struct | Hash | Bucket | Bucket head | Chain result |
| --- | ---: | ---: | ---: | ---: | --- |
| `mapname` | `0x02A32AA8` | `0xB4B895C4` | `452` | `0x02A32AA8` | Head is `mapname`; next `0x02A324A8`. |
| `ui_mapname` | `0x02A0A1E8` | `0x32F384A1` | `161` | `0x02A34968` | Chain contains `net_socksPassword -> dwFileFetchTryMaxAttempts -> cg_fuelHudVersion -> con_gameMsgWindow3LineCount -> ui_mapname`. |
| `ui_zm_mapstartlocation` | `0x02A0A308` | `0xC955B4CD` | `205` | `0x02A0A308` | Head is `ui_zm_mapstartlocation`; current value `farm` during Farm check. |
| `g_speed` | `0x029F6E08` | `0xE2684A3C` | `572` | `0x02A20C88` | Chain contains `snd_boat_pitch_low_max -> perk_weapSwitchMultiplier -> g_speed`. |
| `cg_fov` | `0x02A18A08` | `0xF64B6F99` | `921` | `0x02A18A08` | Head is `cg_fov`; current value `65`. |

The low-level bucket array is `0x029F4548`, indexed as `hash & 0x3ff`. This gives a fully read-only generic lookup path by walking bucket chains and comparing dvar names, even if production never calls the native lookup function directly.

Future research target: validate the `FUN_006DC400` calling convention and value-reader helpers in x32dbg/Ghidra before any injected monitor code calls them. External tooling can avoid that risk by traversing the bucket table read-only and comparing names.

Current implementation state: BO2-CLI models this as a read-only resolver spike with fakeable value-reader tests. It intentionally does not add arbitrary dvar reads, native helper calls from the app thread, dvar writes, or configurator commands.

## Chat And Console

Detailed page: [BO2 Chat and Console Write Research](BO2-Chat-and-Console-Write-Research).

Static Ghidra findings:

| Area | Function/address | Finding |
| --- | ---: | --- |
| Chat command registration | `FUN_0046bd90` | Registers `say` and `say_team` through command registration paths. |
| Server/client command parser | `FUN_00513290` | Reads a command string into a 1024-byte local buffer, compares `say` and `say_team`, then dispatches chat behavior. |
| Chat dispatch candidate | `FUN_006472A0` | Called from the `say`/`say_team` branches with a team/public mode argument. |
| UI chat commands | `FUN_00409EA0` | Registers `chatmodepublic` at handler `0x007E80C0` and `chatmodeteam` at handler `0x007E80E0`. |
| Console commands | `FUN_00409EA0` | Also registers `clear` and `con_echo`. |
| Chat UI submit path | `FUN_007EA760` | Formats `say "%s"\n` or `say_team "%s"\n`, then calls `FUN_00574360(localClientNum, commandText)`. |
| Reliable command writer candidate | `FUN_00574360` | Appends command text into the active `clientConnections` reliable command queue; live prologue and queue globals validated read-only. |

Current recommendation: the first future implementation target should be the normal engine reliable-command path, not GSC and not raw queue memory edits. Use `FUN_00574360` only after prologue/global compatibility checks, active-game checks, message length limits, quote/newline sanitization, and rate limiting. If visible chat UI control is needed later, research `chatmodepublic` / `chatmodeteam` separately.

Current implementation state: neither BO2 nor BO2-CLI exposes chat, console, command-buffer, or reliable-command sending behavior. BO2-CLI classifies these findings as future chat/console research, not gameplay memory targets.

## Active Match Validation Snapshot

Observed in active Zombies match on 2026-04-26:

| Field | Address | Value |
| --- | ---: | ---: |
| Round | `0x0233FA10` | `1` |
| Points | `0x0234C068` | `500` |
| Position X/Y/Z | `0x02346AC8` / `0x02346ACC` / `0x02346AD0` | `1675`, `-417`, `-59.786846` |
| Gravity | `0x02346B2C` | `800` |
| Local speed field | `0x02346B34` | `190` |
| Player info health | `0x02346CD8` | `100` |
| GEntity health | `0x021C5868` | `100` |
| View angle X/Y | `0x02346C9C` / `0x02346CA0` | `-178.5843`, `0` |

These values are consistent with the existing confirmed player/stat layout.

Restart validation in Town, paused in round:

| Field | Address / slot | Value |
| --- | ---: | ---: |
| Round | `0x0233FA10` | `1` |
| Points / kills | `0x0234C068` / `0x0234C080` | `630`, `1` |
| Position X/Y/Z | `0x02346AC8` / `0x02346ACC` / `0x02346AD0` | `832.0066`, `-370.39484`, `-61.875` |
| Speed / gravity | `0x02346B34` / `0x02346B2C` | `190`, `800` |
| Health | `0x02346CD8` / `0x021C5868` | `100`, `100` |
| FOV dvars | `0x0111810C`, `0x01116710`, `0x0108008C`, `0x011168F4` | same live struct pointers and values as first run |
| FPS dvars | `0x025BA4B0`, `0x0342AD50` | `com_maxfps = 0`, `r_vsync = 0` |
| Movement dvars | name-pointer lookup | `g_speed = 190`, `player_backSpeedScale = 0.7`, `player_strafeSpeedScale = 0.8`, `player_sprintSpeedScale = 1.5` |

## Follow-Up Validation

- Validate `player_backSpeedScale` behavior in a controlled offline movement test before building a preset.
- Complete the remaining timer HITL validation before broadening timer support claims: game-over freeze, lobby clear, full process restart repeat, co-op/non-host pause behavior, and degraded timing-state behavior.
- Validate history behavior with the monitor loaded: capture `start_of_round`, `end_of_round`, and `end_game` in one complete match before implementing persistence.
- Use x32dbg GUI only for narrow inspection windows around the static functions above if read-only validation is insufficient.
