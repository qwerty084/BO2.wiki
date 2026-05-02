# BO2 Developer Wiki

This wiki records the runtime findings and validation workflows used by the BO2 WinUI 3 desktop app. The app targets the current Steam Zombies `t6zm.exe` build, runs as an x86 Windows app, and reads player stats plus monitor snapshots through read-only production paths.

Use these pages when changing memory reads, VM notify handling, box event tracking, or future runtime features. Keep new notes evidence-driven and aligned with the app terms **Detected Game**, **Game Connection Session**, **Event Monitor**, and **Player Stats Read** from the main repository context.

## Project Setup

- Main app repository: `<repo-root>`
- Build command: `dotnet build .\BO2.csproj -p:Platform=x86`
- Native payloads packaged with the app: `BO2Monitor.dll` and `BO2InjectorHelper.exe`
- Unit tests: `dotnet test .\BO2.Tests\BO2.Tests.csproj`

## Runtime Reference

- [Confirmed Memory Addresses](Confirmed-Memory-Addresses)
- [VM Notify Production Events](VM-Notify-Production-Events)
- [BO2 Box Weapon Tracking](BO2-Box-Weapon-Tracking)
- [BO2 Chat and Console Write Research](BO2-Chat-and-Console-Write-Research)
- [Upcoming Feature Recon](Upcoming-Feature-Recon)
- [Ghidra and x32dbg Workflow](Ghidra-and-x32dbg-Workflow)

## Documentation Rules

- Prefer read-only validation and static analysis before changing production code.
- Do not document generic injection workflows, anti-cheat bypassing, process hiding, or direct memory-writing procedures.
- Keep exact addresses, function names, dvars, notify names, and snapshot versions when they are validated for the current Steam Zombies build.
