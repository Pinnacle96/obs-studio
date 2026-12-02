# OBS Studio UI/UX modification

This branch contains a local UI/UX exploration based on OBS Studio 33.0.3. It is an independent feature branch for review and testing; it has not been merged into or released by the OBS Project.

## Included

- **Studio Plus theme:** available under **Settings → Appearance → Theme**. It is based on Yami and updates colors, focus states, dock headings, selected rows, tabs, progress bars, and the status bar. Theme changes apply without restarting OBS.
- **Workspace toolbar:** a single row below the standard menu with Quick Start, Recording, Streaming, Studio, and Advanced workspaces, a scene collection selector, and an overflow menu.
- **Status footer:** persistent Ready/Live/Recording state, CPU use, current FPS, dropped frames, active output indicators, and profile/output resolution.
- **Audio mixer UI:** improved channel presentation and controls.
- **Interactive concept:** [`ux-prototype/index.html`](ux-prototype/index.html) demonstrates a broader proposed OBS layout. It is a visual prototype; its simulated controls do not control OBS.

The original OBS scene, source, streaming, recording, plugin, and hotkey functionality remains part of the application.

## Run the development build

From a PowerShell prompt in the repository directory:

```powershell
Start-Process .\build_x64\rundir\Release\bin\64bit\obs64.exe -ArgumentList '--portable','--multi'
```

Portable mode keeps the review profile separate from a regular OBS installation. To open the prototype instead:

```powershell
Start-Process .\ux-prototype\index.html
```

## Build the application

Use the configured Visual Studio build tree:

```powershell
cmake --build build_x64 --config Release --target obs-studio -- /m
```

The output executable is `build_x64\rundir\Release\bin\64bit\obs64.exe`.

## Build a Windows installer

The configured build tree supports CPack. The NSIS generator requires NSIS 3.x and `makensis.exe` available on `PATH`. From the repository directory:

```powershell
cmake --build build_x64 --config Release --target obs-studio -- /m
cpack --config build_x64\CPackConfig.cmake -G NSIS -C Release -B build_x64\installer
```

CPack writes the installer to `build_x64\installer\obs-studio-33.0.3-windows-x64.exe` and creates a `.sha256` checksum beside it. If the machine does not have NSIS installed, install NSIS 3.x and open a new terminal so `makensis.exe` is on `PATH` before running CPack.

The installer uses OBS's existing Windows packaging configuration. Review the installer destination and options before installing. Installing over another OBS copy may replace files in that destination; the portable development build can be run independently for testing.

## Review status

The Release application has been built and opened in portable mode for visual review. The workspace row, status footer, scene collection menu, and mixer have been inspected. Build and package the installer from this branch to reproduce the result.

This is an unofficial modification. For upstream contribution, follow the OBS Project's contribution and code style guidelines.
