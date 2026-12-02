# OBS Studio UI/UX exploration

This is a local exploration based on OBS Studio 33.0.3 (`f2aa9ce69caa7239ef26660b5889de4f53d9880e`) on branch `codex/ui-ux-exploration`. It is separate from LanDrop. Nothing has been pushed upstream.

## What is implemented in the OBS application

- **Studio Plus theme:** a selectable top-level theme in **Settings → Appearance → Theme**. It inherits Yami, improves palette contrast, focus states, dock headings, selected rows, tabs, and progress bars. The Style control is disabled for this base theme because it does not define style variants.
- **View → Workspaces:** Quick Start, Recording, Streaming, Studio, and Advanced presets show or hide existing docks. Studio restores the dock layout captured at startup. The presets leave scenes, sources, and output configuration untouched.

Both features were built in Release and smoke-tested in the isolated portable build. Studio Plus appeared in the Theme picker, applied immediately without restarting, and the Recording preset hid the Transition dock; switching back to Studio restored it. The smoke test used a clean temporary profile and did not start a stream or recording.

## What is a design prototype only

`ux-prototype/index.html` is an interactive visual concept, not an OBS plugin or production UI. It demonstrates these additional directions:

1. Guided first session with a sample readiness checklist.
2. Task-focused Quick Start, Recording, Streaming, Studio, and Advanced layouts.
3. A clearer preview, audio, and system status area.
4. Scene and source search, selection, and visibility affordances.
5. Contextual readiness cards for stream setup, audio, scenes, and network checks.
6. A responsive layout that stacks panels for narrow windows.

Prototype controls only simulate their interactions. They do not enumerate devices, run a network test, inspect OBS state, change real settings, or start a real stream/recording. The application itself still uses OBS's existing onboarding wizard and status/settings panels for those workflows.

## Run the project

### Interactive UX concept

Open `ux-prototype/index.html` in a browser. For a direct Windows command from the repository folder:

```powershell
Start-Process .\ux-prototype\index.html
```

### Modified OBS build

Run `build_x64\rundir\Release\bin\64bit\obs64.exe` from its own folder with `--portable --multi` for an isolated profile. This is a development build, not an installer or upstream release.

To rebuild the app after code changes:

```powershell
cmake --build build_x64 --config Release --target obs-studio -- /m
```

The theme is included in that build and appears under **Settings → Appearance → Theme**. If installing the `.obt` separately into an already-running OBS, restart OBS once to discover the newly copied theme; changing themes after discovery applies live.

## Guardrails

- Keep OBS's advanced controls, plugins, hotkeys, scene data, and dock customization available.
- Treat the prototype as a design review artifact until its interactions and visual direction are accepted.
- Keep the upstream repository unchanged while the local build is being reviewed.
