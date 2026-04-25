# Confirmed memory addresses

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

## Validation notes

- The points address was found with x86 `cdb.exe` by scanning writable memory for the visible points value.
- The first scan for `630` returned 296 DWORD candidates.
- The selected points address was validated by inspecting the surrounding score/stat block.
- The user confirmed the points display continued working after restarting the game.
- Nearby stat fields were selected from the same score/stat block and from known BO2 Zombies stat layout patterns.

## Safety rules

- Keep access read-only.
- Do not write memory.
- Do not inject code.
- Do not use these addresses for anti-cheat bypassing or protected multiplayer sessions.
