# Ghidra and x32dbg Workflow

## Target

| Field | Value |
| --- | --- |
| Process | `t6zm.exe` |
| Mode | Zombies |
| Build | Steam Zombies, 32-bit |
| Access | Read-only research and validation |
| Ghidra | `C:\Users\w\ghidra_12.0.4_PUBLIC` |
| x32dbg headless | `C:\Users\w\Downloads\snapshot_2026-04-20_19-04\release\x32\headless.exe` |

## Safety And Scope

- Keep notes read-only and Zombies/offline focused.
- Do not commit game binaries, raw memory dumps, large reverse-engineering projects, or generated live output logs.
- Do not document anti-cheat bypassing, process hiding, memory writing, or generic injection workflows.
- Store temporary Ghidra projects and runtime captures outside the source tree or under ignored local folders such as `.reverse/`.

## Ghidra Static Workflow

Use Ghidra for stable layout discovery before changing production code.

Recommended headless pattern:

```powershell
$ghidra = 'C:\Users\w\ghidra_12.0.4_PUBLIC\support\analyzeHeadless.bat'
$projectDir = 'C:\Users\w\source\repos\BO2\.reverse'
$script = 'C:\Users\w\source\repos\BO2\tools\ghidra\BO2ScriptRecon.java'
$target = '<private-copy-of-t6zm.exe>'
$out = 'C:\Users\w\source\repos\BO2\.reverse\bo2-ghidra-recon.txt'
& $ghidra $projectDir BO2Recon -import $target -postScript $script $out
```

Keep `.reverse/` ignored. Do not commit imported binaries or Ghidra project files.

## Confirmed Static Findings

| Item | Address/layout | Status |
| --- | ---: | --- |
| Local `VM_Notify` entry | `0x008F31D0` | Confirmed for current Steam Zombies build |
| Public T6 `VM_Notify` candidate | `0x008F3620` | Rejected locally; decodes as the middle of a call immediate |
| `SL_GetStringOfSize` | `0x00418B40` | Confirmed by prologue and runtime use |
| Script string data pointer | `0x02BF83A4` | Confirmed |
| Child buckets pointer slot | `0x02DEFB00 + inst * 0x200` | Confirmed, but not needed by current box production path |
| Child variables pointer slot | `0x02DEFB80 + inst * 0x200` | Confirmed and used |
| Child variable stride | `0x1C` | Confirmed |
| Child variable key | `+0x10` | `(parentId << 16) | (name >> 8)` |

## Live Read-Only Validation Workflow

Use the app/shared-memory output to get notify owner IDs, then use off-hook PowerShell readers for proof.

1. Start Zombies and let the monitor reach `Monitor compatible`.
2. Read the current snapshot:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\Read-BO2MonitorSharedMem.ps1
```

3. Roll the box and record the `randomization_done` owner ID.
4. While the weapon is visible, optionally pause the game.
5. Run the Ghidra-layout owner scan:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\Find-BO2BoxWeaponByGhidraLayout.ps1 -OwnerIds <owner> -DumpOwnerFields -ScanWeaponStringValues
```

6. A result is useful only if it ties a weapon alias, such as `rpd_zm`, to the same owner that emitted `randomization_done`.

## x32dbg Guidance

x32dbg can be useful when a live breakpoint or visual process inspection is needed, but prefer Ghidra plus read-only PowerShell scans for repeatable evidence.

Recommended use:

- Use x32dbg after static Ghidra analysis identifies a small set of addresses or functions.
- Keep sessions short and scoped.
- Pause only when you need to inspect transient state, such as a visible box weapon.
- Save conclusions as wiki notes, not raw dumps.

Avoid:

- Long-running breakpoint scripts in the game thread.
- Reusing the earlier CDB/WinDbg VM notify trace approach that froze the game during testing.
- Any workflow that writes to game memory or attempts to hide/debug around protections.

### 2026-04-26 headless note

`x32dbg` headless at `C:\Users\w\Downloads\snapshot_2026-04-20_19-04\release\x32\headless.exe` starts and accepts `-c` / `-cf`, but in the 2026-04-26 recon run it entered the command loop and shut down without useful command output. For now:

- Use Ghidra headless for repeatable static findings.
- Use read-only process-memory probes for value validation.
- Use x32dbg GUI only when a small live code window or breakpoint is genuinely needed.

### Dvar Resolver Research Note

BO2 contains script-facing dvar builtin strings such as `getdvar`, `getdvarint`, `getdvarfloat`, `getdvarvector`, and the diagnostic string `getdvar* expecting string or hash, given %s`.

Focused Ghidra research on 2026-04-26 found the script wrapper cluster in the VM interpreter:

| VM case | Function | Inferred builtin |
| ---: | ---: | --- |
| `0x68` | `0x008F39E0` | `getdvar` |
| `0x69` | `0x008F3A70` | `getdvarint` |
| `0x6A` | `0x008F3B00` | `getdvarfloat` |
| `0x6B` | `0x008F3BA0` | `getdvarvector` |
| `0x6C-0x6F` | `0x008F3CB0`, `0x008F3D50`, `0x008F3DF0`, `0x008F3E90` | `getdvarcolor*` |

The native dvar-by-name helper is `0x006DC400`. A direct in-process diagnostic on 2026-04-27 validated it as cdecl `dvar* (const char*)`: empty and missing names returned null, while `mapname`, `ui_zm_mapstartlocation`, `g_speed`, `cg_fov`, `player_backSpeedScale`, `com_maxfps`, and `r_vsync` returned the expected dvar structs. The lower-level lookup at `0x008C6D30` uses bucket heads at `0x029F4548`, bucket index `hash & 0x3ff`, name hash at dvar struct `+0x08`, and next pointer at `+0x58`.

Additional focused findings:

- `getdvarint` and `getdvarfloat` wrappers use the string path (`0x006622C0`) and then convert through `FUN_00A6CC1A` / `_atof`.
- `getdvarvector` validates dvar type through `0x0065EBC0` and reads vector components through `0x0054BF10`.
- The color wrappers read byte lanes from packed current value `+0x18`; observed helper order is low byte, `>>8`, `>>16`, `>>24`, matching red/green/blue/alpha convention.
- The public script function name table has `getdvar` at table index `0x227` (`0x00D63B5C`), followed by the color/vector/numeric dvar names, but that table index is not the runtime VM case. Do not use it as the wrapper dispatch ID.
- `0x0065EBC0` was directly validated as cdecl `int (dvar*)`, returning the type at `+0x10` and `13` for null.
- `0x004188D0` and `0x006622C0` are context-sensitive formatter helpers. They returned the expected empty/null and false-bool constants, but formatted values for string/int/float dvars faulted from the diagnostic thread. Treat them as GSC/game-context helpers, not generic app-thread helpers.

Research guidance:

- Treat these as evidence that the GSC API exists, not as a native callable script-VM path.
- Prefer the validated native dvar lookup plus direct value-union reads, or external read-only bucket traversal, before production code depends on generic dvar-by-name reads.
- Validate any native lookup candidate against already-known dvars from `Confirmed-Memory-Addresses`, including `cg_fov`, `g_speed`, `mapname`, and `ui_zm_mapstartlocation`.
- Keep Ghidra passes narrow. Broad xref/decompile scripts over all strings can time out; start from exact string VAs and table references, then decompile only the small number of candidate registration/handler functions.
- Do not document or implement a generic script-VM call path just to read dvars. The app should use read-only native lookup or validated dvar slots unless a future feature genuinely needs script VM semantics.
- A repeat live diagnostic load crashed BO2 after the first successful run. Avoid repeat in-process diagnostic probes; if live confirmation is needed, prefer x32dbg GUI inspection or external read-only memory reads.

## Debugging Box Weapon Tracking

The useful debug sequence is:

1. Confirm the app is using the rebuilt packaged DLL. Visual Studio `BO2 (Package)` launches from `bin\x86\Debug\net8.0-windows10.0.19041.0\win-x86\AppX`.
2. Close BO2 before rebuilding if `AppX\BO2Monitor.dll` must be replaced; the game process locks the loaded DLL.
3. Roll the box and check WinUI for `randomization_done: <alias>`.
4. If missing, read shared memory to capture the owner.
5. Pause while the weapon is visible and run `Find-BO2BoxWeaponByGhidraLayout.ps1`.
6. If the owner scan finds a valid `_zm` alias, adjust production code only to match that proven path.

## Tooling In This Repository

| Tool | Use |
| --- | --- |
| `tools/ghidra/BO2ScriptRecon.java` | Ghidra headless post-script for script/notify layout reconnaissance. |
| `tools/Find-BO2BoxWeaponByGhidraLayout.ps1` | Read-only live owner scan using the confirmed child-variable layout. |
| `tools/Search-BO2ScriptFieldBytes.ps1` | Raw memory search for script field IDs and encoded forms. |
| `tools/Read-BO2MonitorSharedMem.ps1` | Decode the current monitor shared-memory snapshot. |

## Evidence Standard

Before implementing a new runtime memory path, capture:

| Evidence | Required |
| --- | --- |
| Static source | Ghidra address/layout or known public T6 source reference |
| Runtime owner | Owner ID from the actual notify record |
| Runtime value | Decoded value tied to that owner |
| Repeat validation | At least one repeat roll or changed value proving the result is not stale |
| Failure behavior | Lookup failure must preserve legacy events and avoid stale aliases |
