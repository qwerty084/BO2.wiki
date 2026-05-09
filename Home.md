# BO2 Developer Wiki

This wiki records the runtime findings and validation workflows used by the BO2 WinUI 3 desktop app and the sibling BO2-CLI development tool. The desktop app targets the current Steam Zombies `t6zm.exe` build, runs as an x86 Windows app, and reads player stats, game timing facts, and monitor snapshots through read-only production paths. BO2-CLI is separate controlled local/offline testing tooling and may expose only explicitly verified write targets.

Use these pages when changing memory reads, VM notify handling, box event tracking, timers, or future runtime features. Keep new notes evidence-driven and aligned with the app terms **Detected Game**, **Game Connection Session**, **Event Monitor**, **Player Stats Read**, **Game Timing Read**, and **Game Timer State** from the main repository context.

## Project Setup

- Main app repository: `<repo-root>`
- Build command: `dotnet build .\BO2.csproj -p:Platform=x86`
- Native payloads packaged with the app: `BO2Monitor.dll` and `BO2InjectorHelper.exe`
- Unit tests: `dotnet test .\BO2.Tests\BO2.Tests.csproj`
- CLI repository: `..\BO2-CLI`
- CLI build command: `dotnet build .\BO2-CLI.slnx`

## Runtime Reference

- [Confirmed Memory Addresses](Confirmed-Memory-Addresses)
- [VM Notify Production Events](VM-Notify-Production-Events)
- [In-Game And Round Timers](In-Game-And-Round-Timers)
- [BO2 Box Weapon Tracking](BO2-Box-Weapon-Tracking)
- [BO2 Chat and Console Write Research](BO2-Chat-and-Console-Write-Research)
- [BO2-CLI Current State](BO2-CLI-Current-State)
- [Upcoming Feature Recon](Upcoming-Feature-Recon)
- [Ghidra and x32dbg Workflow](Ghidra-and-x32dbg-Workflow)

## Documentation Rules

- Prefer read-only validation and static analysis before changing production code.
- For the desktop app, keep production behavior read-only.
- For BO2-CLI, document only verified controlled local/offline write targets and their safety boundaries. Do not document generic memory-writing procedures.
- Do not document generic injection workflows, anti-cheat bypassing, or process hiding.
- Keep exact addresses, function names, dvars, notify names, and snapshot versions when they are validated for the current Steam Zombies build.
