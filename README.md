# WH Observer Lab

A Windows **read-only process metadata inspector** for learning how Windows exposes processes and virtual-memory layouts.

## What it shows

- Running Windows processes and their PIDs.
- Process executable path when Windows permits access.
- Loaded module names, paths, base addresses and image sizes.
- Virtual-memory region metadata queried with `VirtualQueryEx`: base address, region size, state, protection and type.
- A timestamped log of inspector API calls, results and access errors.
- Color highlighting in the memory-map table for committed, reserved and executable regions.

## Important limits

This project does **not** read the bytes stored in another process's memory. It does not use `ReadProcessMemory`, write process memory, inject DLLs, hook a game, decode game objects, obtain player coordinates, or draw an overlay over a game. The memory map contains descriptors supplied by Windows, not the contents of those regions.

When selecting BlueStacks, Windows inspection applies to the selected Windows emulator process. It does not automatically expose Android application internals.

## Run

1. Install the .NET 8 SDK or Visual Studio 2022 with the **.NET desktop development** workload.
2. Open `src/WHObserverLab/WHObserverLab.csproj` in Visual Studio.
3. Build and run for **x64**.
4. Press **Refresh**, select a process, then press **Inspect**.
5. Use **Export log** to save the trace.

Some processes restrict metadata access. In that case the app reports the Windows error rather than trying to bypass it.

## Build from a terminal

```powershell
dotnet restore .\src\WHObserverLab\WHObserverLab.csproj
dotnet build .\src\WHObserverLab\WHObserverLab.csproj -c Release
```

A GitHub Actions workflow also publishes a self-contained Windows x64 build and stores it as a workflow artifact.
