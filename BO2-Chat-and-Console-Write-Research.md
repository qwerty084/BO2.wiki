# BO2 Chat and Console Write Research

Research date: 2026-04-27.

Target: current Steam Zombies `t6zm.exe`, 32-bit.

Scope: identify the safest BO2-native path for a future app feature that sends text to in-game chat or console. This page records static and read-only runtime evidence only. Do not implement raw reliable-queue writes, arbitrary memory writes, or generic injection workflows from this page.

## Research Context

Prior engine-family research was treated as untrusted background and validated against BO2-specific evidence. Its recommendation, "prefer the reliable command path over GSC", matches the Ghidra findings below.

## Confirmed BO2 Static Findings

| Area | Address/function | Finding |
| --- | ---: | --- |
| UI command registration | `FUN_00409EA0` | Registers `chatmodepublic`, `chatmodeteam`, `clear`, and `con_echo` through `FUN_00430BF0`. |
| Public chat mode handler | `0x007E80C0` | Pushes `(0, 0, 0x24C)` then calls `FUN_007E8020`. |
| Team chat mode handler | `0x007E80E0` | Pushes `(0, 1, 0x21F)` then calls `FUN_007E8020`. |
| Chat key/submit handler | `FUN_007EA760` | On Enter-style keys, formats either `say "%s"\n` or `say_team "%s"\n`, then calls `FUN_00574360(localClientNum, commandText)`. |
| Reliable command writer candidate | `FUN_00574360` | Appends a command string into the active `clientConnections` reliable command queue. This is the strongest app-facing candidate found so far. |
| Client connection pointer slot | `0x0119DC08` | Runtime pointer to `clientConnections`, initialized by `FUN_006F1310`. |
| Command registration helper | `FUN_00430BF0` | Adds command name/handler records to the command list at `DAT_0250EA54` when the name is not already present. |
| Alternate command registration helper | `FUN_00606D40` | Adds command name/handler records to a second command list at `DAT_0250EA50`. |
| `say` / `say_team` registration | `FUN_0046BD90` | Registers `say` and `say_team` through both command registration helpers. |
| Server/client command parser | `FUN_00513290` | Reads a 1024-byte command string, compares it with `say` and `say_team`, and dispatches chat behavior. |
| Chat dispatch implementation | `FUN_006472A0` | Builds/logs `say;...` or `sayteam;...`, sanitizes names/text, and sends localized chat messages to active clients. |

## Chat UI Submit Path

`FUN_007EA760` is the clearest BO2-specific proof for the client-side chat submit flow:

| Step | Evidence |
| --- | --- |
| Uses local client stride | Computes `localClientNum * 0x1128`. |
| Checks submit keys | Branches on `0x0D` and `0xBF`; `0x1B` exits/cancels. |
| Requires non-empty chat text | Checks byte at chat field `+0x18`. |
| Requires active key state | Checks `DAT_0119D6D8 == 10`. |
| Chooses public/team format | Uses team flag at `0x01194EC8 + localClientNum * 0x1128`. |
| Formats command text | Public uses `say "%s"\n`; team uses `say_team "%s"\n`. |
| Submits command | Calls `FUN_00574360(localClientNum, formattedCommand)`. |
| Clears chat mode | Clears bit `0x20` from `DAT_0119D6D4` and resets the chat field. |

This confirms the validated engine-family model: chat send is a client command/reliable-command path, not a GSC call path.

## Reliable Command Writer Candidate

`FUN_00574360` takes the local client number and command string on the stack. Ghidra and instruction windows show:

| Offset/source | Meaning observed |
| ---: | --- |
| arg 0 | `localClientNum` |
| arg 1 | Command text pointer |
| `DAT_0119DC08` | Active `clientConnections` pointer |
| `clientConnections + 0x134` | Reliable sequence |
| `clientConnections + 0x138` | Reliable acknowledge |
| `clientConnections + 0x13C + (sequence & 0x7F) * 4` | Per-command metadata pointer/offset slot |
| `clientConnections + 0x33C` | Reliable text buffer used/position field |
| `clientConnections + 0x340` | Reliable text buffer base |
| `0x4000` | Text buffer capacity passed to the copy helper |
| `0x80` | Queue depth threshold before `EXE_ERR_CLIENT_CMD_OVERFLOW` |

Important: these offsets are recorded to understand the function and validate it read-only. Production should call an engine-level command path after compatibility checks; do not write these queue fields directly.

## Read-Only Live Validation

Example read-only validation from a live Steam Zombies process:

| Field | Value |
| --- | --- |
| `FUN_00574360` prologue | `53-55-56-57-8B-7C-24-14-57-E8-82-94-04-00-50-E8` |
| `FUN_007EA760` prologue | `8B-C7-69-C0-28-11-00-00-81-EC-00-04-00-00-56-8D` |
| `0x0119DC08` | `0x2D477290` |
| Reliable sequence at `clientConnections + 0x134` | `7` |
| Reliable acknowledge at `clientConnections + 0x138` | `7` |
| Reliable buffer used at `clientConnections + 0x33C` | `75` |

The live values are consistent with the static layout and indicate the reliable command queue was initialized.

## Server/Command Parser Path

`FUN_00513290` is not the easiest app-facing send path, but it explains what happens when `say` or `say_team` reaches server/client command parsing:

| Step | Finding |
| --- | --- |
| Reads command text | Calls `FUN_0063B850(0, local_400, 0x400)`. |
| Public chat branch | Compares command with `say`; if active, calls `FUN_006472A0(playerEntity, 0, 0, argText)`. |
| Team chat branch | Compares command with `say_team`; if active, calls `FUN_006472A0(playerEntity, 0, 1, argText)`. |
| Dispatch behavior | `FUN_006472A0` logs either `say;%d;%d;%s;%s\n` or `sayteam;%d;%d;%s;%s\n`, then sends localized chat text with `EXE_ALL` or `EXE_SV_INFO_TEAM`. |

This supports the conclusion that `FUN_00574360` should be the first practical target for a future in-process app helper, because it submits the same command text the chat UI submits naturally.

## Recommended Future Design

Preferred path for the app:

| Decision | Recommendation |
| --- | --- |
| Primary send target | `FUN_00574360(localClientNum, commandText)` after compatibility checks. |
| Command text | Match the UI path: formatted `say "%s"\n` or `say_team "%s"\n`. |
| Local client | Start with local client `0`; validate split-screen assumptions before generalizing. |
| Preconditions | Only enable in an active game state with initialized `clientConnections`. |
| Validation | Before any write-capable feature ships, test with a short offline Zombies message and verify it reaches the normal `FUN_00513290` / `FUN_006472A0` path. |
| Safety | Bound message length, sanitize quotes/newlines, rate-limit sends, and fail closed if any prologue/global check differs. |

Secondary path:

- `chatmodepublic` / `chatmodeteam` are useful if the app needs to open the visible chat input UI.
- They are not necessary for simply sending a line, because the UI submit path ultimately formats text and calls the reliable command writer.

Fallback path:

- `clear` and `con_echo` registration confirms console commands exist.
- Command-buffer/console fallback still needs more BO2-specific validation. Do not assume another engine's `Cbuf_AddText` address or wrapper string.

Current implementation state: neither the BO2 desktop app nor BO2-CLI exposes chat, console, command-buffer, reliable-command sending, command registration, parser dispatch calls, or direct reliable-queue writes. BO2-CLI keeps these findings outside the gameplay memory target catalog until a separate PRD defines safety boundaries and local/offline validation.

## Open Questions

- Confirm whether `FUN_00574360` is safe to call from the monitor worker thread directly or whether it should be marshaled to the game's main/client thread.
- Confirm behavior when paused, in menu, loading, host migration, or disconnected states.
- Confirm whether team chat is meaningful in solo Zombies and grief/turned modes.
- Confirm exact maximum safe message length after quote/newline sanitization.
- Confirm whether command text should preserve quotes exactly like the UI path for all characters.
