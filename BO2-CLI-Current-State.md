# BO2-CLI Current State

This page tracks implementation state for the sibling `BO2-CLI` repository. BO2-CLI is controlled local/offline development tooling, separate from the read-only BO2 desktop app.

## Target

| Field | Value |
| --- | --- |
| Repository | `..\BO2-CLI` |
| Runtime | .NET Framework 4.8.1 command-line app |
| Supported game | Steam Zombies `t6zm.exe` |
| Supported architecture | x86 |
| Intended use | Private local/offline testing against a process the developer controls |

## Current Commands

The default command catalog exposes:

| Command | Memory access | Status |
| --- | --- | --- |
| `help` | Neither | Lists available commands and memory access classification. |
| `status` | Neither | Shows Detected Game process metadata without reading or writing process memory. |
| `addresses verify [group <name>|target <name>...]` | Reads memory | Read-only gameplay address verifier for supported Steam Zombies. |
| `points set <value>` | Reads and writes memory | Verified local-player points write for controlled testing. |
| `ammo set <value>` | Reads and writes memory | Verified active-magazine ammo write for controlled testing. |
| `exit`, `quit` | Neither | Ends the interactive shell. |

`god` is not exposed by the default catalog because no safe writable target or reversible on/off mechanism is verified.

## Verified Write Targets

BO2-CLI write targets live in `Game/MemoryTargetRegistry.cs`. The registry currently contains only:

| Target | Address | Value type | Range | Verification |
| --- | ---: | --- | ---: | --- |
| `points` | `0x0234C068` | `int32` | `0` to `2,000,000` | Verified on 2026-05-02 in a local/offline Steam Zombies session: `600 -> 700`, in-game HUD updated, then restored to `600`. |
| `ammo` | `0x02346ECC` | `int32` | `0` to `1,000` | Verified on 2026-05-02 in a local/offline Steam Zombies session: active magazine `1 -> 2`, in-game HUD updated to `2/32`, then restored to `1`. |

A confirmed read address is not write proof. Write validation checks supported variant, process identity, x86 architecture, address provenance, value type, valid range, local-player scope, and verified write status before opening a write handle.

## Read Address Catalog

`Game/MemoryAddressCatalog.cs` mirrors the confirmed BO2 app addresses and carries additional validation metadata for CLI verification output.

Important 2026-05-02 read-validation updates:

| Entry | Address | Current status | Evidence |
| --- | ---: | --- | --- |
| `height integer` | `0x02346CA4` | Confirmed | Crouch/stand/jump sampling changed `60 -> 40 -> 60`, matching stance height. |
| `height float` | `0x02346CA8` | Confirmed | Crouch/stand/jump sampling changed `60 -> 40 -> 60`, matching stance height. |
| `legacy health` | `0x02346C48` | Needs validation | Stayed `0` while confirmed health reads changed `100 -> 40 -> 100`. |
| `ads amount` | `0x02346C84` | Needs validation | ADS/zoom hold and release sampling stayed `0`. |
| `view angle y` | `0x02346CA0` | Needs validation | Look up/down sampling stayed `0`. |
| `ammo slot 0`, `ammo slot 2`, `tactical ammo`, `ammo slot 3`, `ammo slot 4` | inventory cluster | Needs validation | Fire/equipment sampling stayed `0`; exact semantics remain unconfirmed. |

## Read-Only Dvar Resolver

`Game/ReadOnlyDvarResolver.cs` is an internal read-only resolver spike. It models known dvars by name, expected value type, and preferred resolution source:

| Dvar | Value type | Resolution source |
| --- | --- | --- |
| `cg_fov` | `float32` | Pointer slot |
| `com_maxfps` | `int32` | Pointer slot |
| `g_speed` | `int32` | Bucket traversal |
| `player_sprintSpeedScale` | `float32` | Bucket traversal |
| `mapname` | string | Bucket traversal |
| `ui_mapname` | string | Bucket traversal |
| `ui_zm_mapstartlocation` | string | Bucket traversal |

The resolver does not expose arbitrary dvar reads, dvar writes, configurator commands, native helper calls from the CLI app thread, or generic script-VM calls.

## Explicit Non-Features

BO2-CLI currently does not expose:

- `god on` / `god off`
- health-as-god writes
- movement, camera, position, or stance-height writes
- dvar writes or FOV/FPS/movement configurator commands
- chat, console, command-buffer, or reliable-command sending
- raw reliable-queue field edits
- generic memory-writing commands

Any future feature in those areas needs a separate design and live local/offline validation before it can become a default command.
