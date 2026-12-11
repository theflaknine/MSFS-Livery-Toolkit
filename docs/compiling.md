---
title: Compiling
layout: default
nav_order: 5
---

# Compiling your package
{: .no_toc }

1. TOC
{:toc}

---

Compiling turns your source PNG artwork into sim-ready files (DDS or KTX2) and builds your livery package, ready to include in your Community folder. Select **Compile** at the top of the [Workspace]({{ '/workspace.html' | relative_url }}), or on the project row's right-click menu: the build screen opens in place of the Workspace, and the back arrow, the project name at the top, or **Esc** takes you back.

Liveries with a [mesh model]({{ '/mesh-liveries.html' | relative_url }}) have it compiled and merged in the same build.

{: .warning }
> **Compilation drives the live simulator.** Texture compilation uses the official MSFS SDK compiler, which opens and closes your Microsoft Flight Simulator once for each livery being compiled. Don't start a build while you're using the sim, or if you want to avoid it launching in the background.

## Running a build

1. Select **Compile project**, then **Compile** to confirm. The app locks navigation for the whole build to protect your data.
2. A progress bar tracks status (for example "Building livery N of M"), including while [mesh decals]({{ '/mesh-decals.html' | relative_url }}) are prepared, which can take a while on a large aircraft.
3. On success, the message starts with the time the build finished. Use the quick actions to **Open build log** or **Open folder** for the built package.

If you click **Cancel**, the toolkit stops its build chain, but it won't force-terminate a simulator run the SDK has already started.

### Textures you take off a livery

When you remove a texture from a livery, the next compile removes its built files from the package, so it no longer shows in the simulator. Only files a compile wrote, and that haven't changed since, are removed. Files you added to the built livery yourself are left alone.

## Other build actions

- **Update layout.json only:** regenerates just `layout.json` (no texture recompile, no sim launch). The page shows that file's last-modified time. Every full compile also regenerates `layout.json` from scratch, so file sizes and verification hashes always stay in sync.
- **Launch:** starts the sim directly (fast-launch, skipping intro videos) to test your livery in-game. If both a Steam and an MS Store copy of the required generation are installed, the app asks which to launch. An MSFS 2020 project gets a button for each simulator you have installed, **Launch MSFS 2020** and **Launch MSFS 2024**.

## Enabling the package in MSFS Addons Linker

The simulator loads your package only from its Community folder. If you use MSFS Addons Linker to manage that folder, the Compile page works with it once the project has been compiled.

- A line under the Launch buttons shows the package's status in MSFS Addons Linker, with a dot coloured as MSFS Addons Linker shows it: **Enabled**, **Not enabled**, or **Not listed** (grey) when the package isn't in any of its **My Addons Folders**. For that last one, the line gives the folder to add, with a **Copy** button.
- Select **Enable in MSFS Addons Linker when launching**, and **Launch** enables the package first, if it isn't already. The setting applies to every project. Disable the package in MSFS Addons Linker itself.

The toolkit only reads MSFS Addons Linker's settings, never changes them: enabling the package makes the same link in the Community folder that MSFS Addons Linker would.

## Warnings that do not block compiling

The build screen can show warnings above the build button. None of them stops you compiling, but they
are worth reading before you do.

- **Missing textures.** Lists any livery with textures that have no local image and no fallback reaching a
  compiled copy. Those will render as a pink checkerboard in the simulator. Select the livery's **Textures**
  folder and use its **Fallback** section to see the full list and fix it. See
  [Texture fallbacks]({{ '/creating-liveries.html' | relative_url }}#texture-fallbacks).
- **Textures with no image yet.** Lists textures you have added but not given an image. The build skips them.
- **Missing shared simulator folders.** Lists any livery that leaves out one of the simulator's own shared
  texture folders that its aircraft uses, such as `..\..\..\..\texture\detailMap` for frost and detail
  textures. Those parts will render pink. In the livery's **Fallback** section, select the folders marked
  **Base aircraft**. New liveries include them automatically, so this mostly catches older ones.
- **No matching configuration.** Lists any livery on a modular aircraft whose tags do not match any
  configuration the aircraft offers. The build will succeed, but the livery will never appear in the
  simulator with nothing to say why. Change which configurations it appears under on its **Availability**
  node.
- **Textures extracted incorrectly by an earlier version.** Lists normal maps and composite textures extracted before version 2.8, which look different in the simulator from the base aircraft's own textures. Select **Fix textures** at the end of the line to repair them. See [Extracted textures from earlier versions]({{ '/creating-liveries.html' | relative_url }}#extracted-textures-from-earlier-versions).
- **Texture coverage not checked.** Shown instead of the checks above for an aircraft protected by the
  simulator, whose files that say which textures are needed can't be read. Check the livery in the
  simulator for pink areas. See [Supported aircraft]({{ '/supported-aircraft.html' | relative_url }}).

## Sim-running warning

If Microsoft Flight Simulator is already running for your project's generation, the Workspace and the build screen show a dismissible warning: editing or compiling files the sim has open can cause instability. It's a soft warning you can dismiss and proceed past, not a hard block.

If you hand-edit `package_version`, `manufacturer`, or `creator` directly in the package's `manifest.json`, the app picks up your change the next time the project is opened and keeps both in sync.
