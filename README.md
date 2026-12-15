<h1 align="center">Epic Games Twinmotion 2025 - Real-Time Architectural Visualization on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ea580c?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Epic Games Twinmotion 2025 - real-time renderer, Datasmith import, path tracing, VR walkthrough</i></p>

<p align="center"><img src="./assets/cover.png" alt="Epic Games Twinmotion 2025 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Quick Setup for Windows</h2>
​
<p align="center">
  <a href="https://menonvolkan.github.io/epic-games-twinmotion-2025/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a path tracer denoiser that resolves interior GI noise in roughly half the samples previously required.
* Fixed a crash when re-importing a Datasmith scene that referenced missing texture paths on a mapped network drive.
* Improved viewport frame time in large-scene mode by batching instanced foliage and library assets into fewer draw calls.
* Removed the legacy exporter for 3ds Max 2019 and earlier, which no longer ships with the bundled Datasmith plugin set.
* Updated the bundled Datasmith plugin installers for Unreal Engine 5.5 and added a refresh prompt on the Plugins page.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2025.2.1 | 2025-11-18 | Path tracer denoiser, Datasmith re-import fix, large-scene draw batching |
| 2025.2 | 2025-10-07 | Path tracer overhaul, VR walkthrough presets, library search filters |
| 2025.1.3 | 2025-08-26 | Video export stability, 8K still fixes, media encoder update |
| 2025.1.2 | 2025-07-15 | Datasmith live sync fixes, material library refresh, UI scaling |
| 2025.1 | 2025-06-03 | New scene library, updated path tracer, Windows 11 theme support |

## Core features

* Import CAD and BIM scenes through Datasmith from Revit, SketchUp, Archicad, Rhino and 3ds Max.
* Render stills and video in real time with the rasterizer or switch to path tracing for final frames.
* Walk scenes in VR with headset support and one-click walkthrough presets for client reviews.
* Populate scenes from a large asset library of vegetation, people, vehicles and materials.
* Sync geometry and materials from supported CAD tools with Datasmith live sync during design changes.
* Export video, stills and 360 panoramas at up to 8K through the built-in media exporter.
* Switch between presentation modes, including orthographic views, section cuts and animated transitions.

## Migration from previous versions

Projects saved in Twinmotion 2024 open in 2025 and are converted on first save, but the older rasterizer settings are not carried over, so lighting and post-process values need a review in the new render settings panel. The legacy media encoder preset folder moved to `%LOCALAPPDATA%\Twinmotion\Presets`, and scenes that referenced the old 3ds Max 2019 exporter need a re-export from a supported version.

Before upgrading, copy your project folder and export a preset backup from the Settings page, or duplicate `Documents\Twinmotion` to another drive. Install 2025.2.1 over the existing installation, then pull the bundled Datasmith plugins from the Plugins page and reopen each project once to let it convert.

## FAQ

### Can Twinmotion 2025 open scenes created in Twinmotion 2024?

Yes. Scenes convert on first open and save in the current format. Keep a backup copy of the 2024 scene because the converted file cannot be reopened in the older release.

### Which CAD tools sync live with Twinmotion 2025?
​
Datasmith live sync supports Revit, SketchUp, Archicad, Rhino and 3ds Max at the versions listed on the Plugins page. Other formats, including FBX and OBJ, import as one-time updates.

### Does path tracing replace real-time rendering?

No. Path tracing runs alongside the rasterizer and is used for final stills and video. The viewport stays in raster mode while you work, and you choose the renderer per export.

### Where are Twinmotion 2025 presets and license files stored?

Presets live under `%LOCALAPPDATA%\Twinmotion\Presets` and license data under `%PROGRAMDATA%\Epic\Twinmotion`. Back both folders up before reinstalling or rolling back to an earlier build.

## Notes

Twinmotion is a product of Epic Games, Inc. Windows is a trademark of Microsoft Corporation. Product names and logos referenced here belong to their respective owners and are used for identification only.

<!-- m:40b3928ba3 -->

