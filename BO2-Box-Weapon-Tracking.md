# BO2 Box Weapon Tracking

## Target

| Field | Value |
| --- | --- |
| Process | `t6zm.exe` |
| Mode | Zombies |
| Build | Steam Zombies, 32-bit |
| Access | Read-only monitoring |
| Primary notify | `randomization_done` |
| Production source | Script child string field on the notify owner |

## Confirmed Finding

The box roll weapon alias is available from script state tied to the same owner that emits `randomization_done`.

Confirmed live examples:

| Alias | User-visible result | Status |
| --- | --- | --- |
| `python_zm` | Python | Confirmed while weapon was visible/paused |
| `rpd_zm` | RPD | Confirmed through the app UI |
| `hamr_zm` | HAMR | Confirmed through the app UI |

The authoritative production event for future averages is `randomization_done`, not `opened` or `user_grabbed_weapon`.

## Production Algorithm

The current production path is intentionally narrow:

1. Resolve the fixed VM notify allowlist at monitor startup.
2. In the `VM_Notify` detour, return immediately for non-target notifies.
3. For box weapon lookup, call the original `VM_Notify` first.
4. Only after the original call, handle weapon-capable box notifies.
5. Resolve the script child-variable table for the notify `inst`.
6. Scan child variables whose parent ID equals the notify owner ID.
7. Accept only script string/istring values that look like internal Zombies weapon aliases: lowercase letters, digits, underscores, ending in `_zm`.
8. Store the alias in shared snapshot v6 `WeaponName[64]`.

This owner-scoped alias scan is the proven path for `randomization_done`. Current code also probes `user_grabbed_weapon` for a context/acceptance alias when available, but roll averages should still count only `randomization_done` until separate evidence proves a better acceptance source.

## Confirmed Runtime Layout

Ghidra and read-only live validation confirmed the child-variable layout used by the production reader.

| Item | Value | Notes |
| --- | ---: | --- |
| Script string data pointer | `0x02BF83A4` | Points to script string records |
| Script string stride | `0x18` | Text starts at record offset `+0x04` |
| Child variables pointer slot | `0x02DEFB80 + inst * 0x200` | Use `inst` from `VM_Notify` |
| Child variable stride | `0x1C` | Array entry size |
| Child variable value | `+0x00` | String ID for string/istring fields |
| Child variable type/name | `+0x0C` | Type byte plus low name byte/flags |
| Child variable key | `+0x10` | `(parentId << 16) | (name >> 8)` |

The production path only needs the child-variable array and script string table. It does not need the child hash buckets because it scans only one owner's string fields and validates the alias shape.

## What Not To Reintroduce

Do not re-add these earlier approaches unless new evidence proves a better source:

| Approach | Reason |
| --- | --- |
| Trusting `tag_bolt` resolved at startup | Live testing showed the resolved ID could be a low newly-created ID, while the actual runtime owner field used a different existing string ID. |
| Direct `weapon_string` lookup for `randomization_done` | Public scripts name this field, but the live Steam build did not expose it reliably at the notify moment. |
| Full child-table match counters inside `VM_Notify` | Useful during research, but too expensive for the game-thread hook path. Use off-hook tools instead. |
| Counting `opened` for box rolls | It adds UI noise and does not identify the rolled weapon. |
| Counting `user_grabbed_weapon` aliases for averages | Not yet proven. Current code may populate an alias when the owner-scoped scan succeeds, but averages should still count roll results from `randomization_done`. |

## Current Production Behavior

| Event | Weapon name | Notes |
| --- | --- | --- |
| `randomization_done` | Populated when alias scan succeeds | Use this for future roll averages. |
| `user_grabbed_weapon` | Alias scan attempted when available | Keep as acceptance/context signal only after separate validation. Do not use for roll averages yet. |
| `opened` | Not tracked | Removed from production target list. |
| `closed`, `chest_accessed`, move/fly-away events | No weapon name | Useful for box state/context only. |

## Validation Workflow

Use this quick validation loop when changing the box reader:

1. Start Steam Zombies and let the monitor publish compatible snapshots.
2. Roll the mystery box.
3. Confirm the app UI shows `randomization_done: <alias>`, for example `randomization_done: rpd_zm`.
4. If the alias is missing, pause while the weapon is visible and run the Ghidra-layout finder against the `randomization_done` owner:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\Find-BO2BoxWeaponByGhidraLayout.ps1 -OwnerIds <owner> -DumpOwnerFields -ScanWeaponStringValues
```

5. Treat a result as proven only when the alias is tied to the same owner ID as the `randomization_done` notify.

## Related Source Files

| File | Purpose |
| --- | --- |
| `BO2Monitor/Hook.cpp` | Reads owner-scoped weapon aliases after weapon-capable box notifies. |
| `BO2Monitor/SharedSnapshot.h` | Snapshot v6 event record includes `WeaponName[64]`. |
| `Services/GameEventMonitor.cs` | Decodes snapshot v6 weapon name. |
| `Services/GameEventFormatter.cs` | Formats box events with aliases when present. |
| `tools/Find-BO2BoxWeaponByGhidraLayout.ps1` | Off-hook proof tool for owner fields and alias values. |
