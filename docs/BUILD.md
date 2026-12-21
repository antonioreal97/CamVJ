# Building CamVJ

**Status: M0 engine implemented; M1 discovery awaiting Windows validation;
scene presets and FX-026 overlays build on both backend seams.**
CamVJ builds on macOS (Metal) and Windows (Direct3D 11). CMake picks the GPU
backend from the host. DeckLink discovery is a separate, opt-in Windows build
feature.

The only required external dependency is Dear ImGui. DeckLink discovery uses
the external Blackmagic DeckLink SDK when enabled (see below). Logging is a small `printf`
wrapper in `src/core/Log.cpp` — spdlog is planned, not linked. Catch2 is not
wired; the eleven portable tests are standalone C++ registered with CTest, with
no additional dependency. There is no general app JSON config; presets, venue
boot and overlay manifests use small scoped hand-written schemas.

---

## macOS

Requirements: macOS 11 or newer, Xcode command line tools, CMake 3.21+.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j8
./build/bin/atem_fx
```

## Windows

Requirements: Windows 10 1703 or newer, Visual Studio 2022 (Desktop
development with C++) or the Build Tools, CMake 3.21+, a GPU with Direct3D 11
feature level 11_0. The Windows SDK supplies Direct3D, DXGI and the HLSL
compiler.

```bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
build\bin\Release\atem_fx.exe
```

The executable is a console application on both platforms. That is deliberate
for M0: the diagnostic log is the fastest way to see what the engine is doing.

CMake targets: `imgui` (static), `atem_fx` (the app), `atem_fx_shaders` (copies
`shaders/` next to the binary on every build). Output directory:
`${CMAKE_BINARY_DIR}/bin`.

### DeckLink discovery (FX-010, Windows only)

The SDK is needed to enumerate Blackmagic hardware through its COM API. It is
not bundled, downloaded or required for the default build. Obtain the
DeckLink SDK and a compatible Desktop Video driver from
[Blackmagic Developer Support](https://www.blackmagicdesign.com/developer/products/capture-and-playback).
Extract the SDK outside the repository and install Desktop Video on the
Windows machine used for discovery.

Use **x64 Native Tools Command Prompt for VS 2022** for both commands below.
The Windows SDK must supply `midl.exe`; its preprocessing also requires the
MSVC compiler and SDK include environment.

```bat
cmake -S . -B build-decklink -G "Visual Studio 17 2022" -A x64 -DATEMFX_ENABLE_DECKLINK=ON -DATEMFX_DECKLINK_SDK_DIR="C:/SDKs/Blackmagic DeckLink SDK"
cmake --build build-decklink --config Release
build-decklink\bin\Release\atem_fx.exe --list-decklink
```

`ATEMFX_DECKLINK_SDK_DIR` names the extracted root containing
`Win/include/DeckLinkAPI.idl` and `DeckLinkAPIVersion.h`. CMake generates COM
bindings with MIDL into the build tree and links the Windows system libraries
`ole32` and `oleaut32`. `ATEMFX_MIDL_EXECUTABLE` can select a specific MIDL
executable; the developer shell environment is still required. The enabled
integration currently supports MSVC x64. See the
[Blackmagic Windows SDK FAQ](https://www.blackmagicdesign.com/developer/support/faq/desktop-video-developer-support-faqs)
for the IDL generation and COM apartment requirements.

`--list-decklink` completes before creating `App`, the GPU device or a window.
It logs the SDK/runtime API versions, device display and model names, active
profile capture/playback capabilities, and supported video connection types.
Connection types are capabilities, not cable or signal detection. Enumeration
indices are temporary, not saved device identities. Attributes that cannot be
read produce warnings and remain unavailable; they are not reported as zero.
Unknown connection bits remain visible in the numeric mask.
The diagnostic logger writes Unicode to Windows consoles and UTF-8 when
redirected to a file, preserving non-ASCII device names without changing the
console code page. See Microsoft's
[console output guidance](https://learn.microsoft.com/en-us/windows/console/writeconsole).

| Result | Exit code |
| --- | --- |
| Enumeration completed, including zero devices | 0 |
| Unsupported/disabled build, COM/driver failure, or enumeration failure | 1 |
| Discovery combined with rendering options, or invalid CLI | 2 |

Missing optional metadata does not fail an otherwise complete enumeration.
The `--list-` options are separate commands: `--list-decklink`,
`--list-sources` and `--list-displays` cannot be combined with each other or
with rendering options such as `--source`, `--output` or `--check-shaders`. `--help` takes precedence when encountered. Discovery does not open capture
or playback streams, register hotplug callbacks, or alter device profiles.

Validation status: the default macOS build and CLI are testable here. Windows
compilation, MIDL generation and hardware discovery must still be verified on
a Windows workstation before FX-010 is marked done. On that workstation:

1. Build with discovery both disabled and enabled.
2. Verify a missing driver produces exit 1 with a useful HRESULT and guidance.
3. With Desktop Video installed, verify no hardware produces an empty list
   (exit 0 when the iterator is available).
4. With hardware, compare names and capabilities against Desktop Video Setup;
   check capture-only/output-only and multi-device configurations when available.
   Verify accented device names in the console and in redirected UTF-8 logs.
5. Run the headless GPU check as well. Listing devices does not validate SDI
   throughput, 1080p59.94 mode support or dropped-frame behaviour.

---

## The self-test

```bash
./build/bin/atem_fx --headless --frames 300 --dump frame.ppm
```

No window, no UI, no display required — it works over SSH and in CI. It builds
the real device, compiles every shader, runs the source, effect chain, overlay
compositor and PROGRAM gate
for 300 frames, prints the timings and writes the final frame as a binary PPM.

Every change must at least pass this before it is called done:

```bash
./build/bin/atem_fx --headless --frames 200
```

### Portable checks (CTest)

`BUILD_TESTING=ON` (the default) builds fourteen standalone test executables from
`tests/` and registers them in CTest:

| Test | Source | What it covers |
| --- | --- | --- |
| `parameter_automation` | `parameter_automation_test.cpp` | loop evaluation and parameter semantics |
| `framing` | `framing_test.cpp` | the framing controller (dead zone, smoothing, hold/return, offsets) |
| `source_mapping` | `source_mapping_test.cpp` | source pixels to canvas coordinates |
| `display_routing` | `display_routing_test.cpp` | stable display selection and route-loss policy |
| `source_health` | `source_health_test.cpp` | input-loss and reconnect policy |
| `program_output` | `program_output_test.cpp` | the PROGRAM state machine and the FX/Clean dissolve |
| `virtual_camera_status` | `virtual_camera_status_test.cpp` | the webcam tallies (Starting / Sending / Stopping / FAIL) |
| `program_recorder` | `program_recorder_test.cpp` | PROGRAM recorder state and bounded handoff policy |
| `scene_preset` | `scene_preset_test.cpp` | scene JSON, recall and v1→v2 migration |
| `overlay_playback` | `overlay_playback_test.cpp` | layer fades, loop and one-shot clocks |
| `overlay_compositor` | `overlay_compositor_test.cpp` | order, opacity, format and shader-failure fallback |
| `overlay_library` | `overlay_library_test.cpp` | managed import, variant replacement, cancellation and trash removal |
| `face_tracks` | `face_tracks_test.cpp` | face identities: IoU and distance association, expiry, capacity |
| `face_tiles` | `face_tiles_test.cpp` | Face Mosaic tiles: copies, budgets, fades, stable layout, placement area |

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
cmake --build build -j8
ctest --test-dir build --output-on-failure
```

For a Visual Studio build, build with `--config Release` and use
`ctest --test-dir build -C Release --output-on-failure`.
The tests need no display, no GPU and no Catch2 installation. They check
portable contracts with fake GPU/image seams and temporary managed-library
files; they do not replace the 200-frame headless gate.

Loop controls are configured in the effect UI. There are no automation CLI
flags; an explicit scene preset saves their configuration, while unsaved edits
last only for the current session.

### CLI

```text
  --headless          run with no window or UI
  --frames N          stop after N frames (headless default: 300)
  --dump PATH         write the final frame as a binary PPM
  --enable a,b,c      start with exactly these effects enabled
  --no-vsync          present without waiting for the display
  --source ID         start on this video input (see --list-sources)
  --pattern NAME      test pattern: bars, plasma, grid or led-mapping
  --output ID         send the processed frame to this display
  --webcam            send PROGRAM as OBS Virtual Camera (macOS)
  --program MODE      start PROGRAM in fx, clean, freeze or black
  --list-sources      list the available video inputs and exit
  --list-displays     list the available displays and exit
  --check-shaders     compile every shader and exit (opens no device)
  --list-decklink     list DeckLink devices and exit (Windows SDK build)
  --version           print the version and exit
  --help              show this message
```

`--enable` exists because the self-test has no UI to click. Type ids are the
registry ids, in default-chain order: `auto_frame`, `passthrough`, `rgb_split`,
`pixelate`, `fm_raster`, `subpixel`, `shutter`, `frame_delay`, `mirror`, `vhs`,
`crt`. It only enables and disables those nodes; it never creates extra ones.

```bash
./build/bin/atem_fx --headless --frames 60 --enable rgb_split,pixelate --dump chain.ppm
```

`--pattern` selects the initial internal pattern and cannot be combined with
a camera `--source`. `led-mapping` is a static calibration chart with both
the full 16:9 canvas and centred 9:16 output window. It bypasses all effects
without changing their settings; PROGRAM Freeze and Black still apply.

```bash
./build/bin/atem_fx --headless --pattern led-mapping --frames 200 --dump led-mapping.ppm
```

`--program` opens the show on a deliberate PROGRAM state — `black` is the
useful one before anything is live. The modes and the input-loss policy are in
[RUNTIME.md](RUNTIME.md#program-safety).

```bash
./build/bin/atem_fx --source camera:... --output 2 --program black
```

With a window, `--frames N` still works: the app closes after N frames.

Unknown flags print usage and exit with code 2. Init failure exits with 1.

---

## Video inputs

The internal test pattern plus every camera the operating system reports: the
built-in webcam, USB and Thunderbolt cameras, and on macOS 14+ an iPhone acting
as a Continuity Camera.

```bash
./build/bin/atem_fx --list-sources
```

```text
CATEGORY    NAME                              ID
Internal    Test Pattern                      test_pattern
Built-in    FaceTime HD Camera                camera:6C707041-05AC-0010-0001-000000000001
USB         Logitech BRIO                     camera:57696C7B-569A-49F3-A06C-3A3300000001
```

Enumeration never opens a device, so it is safe anywhere and never triggers a
permission prompt. Pass an id to start on that input, or pick it from the SOURCE
panel while running:

```bash
./build/bin/atem_fx --source camera:6C707041-05AC-0010-0001-000000000001
```

A camera that will not open does not take the application down: the message
appears in the SOURCE panel and the current input keeps running.

### Display output

Where the processed frame goes. To whatever is on the other end of the cable —
an LED processor, a projector, a switcher input — it is a video signal: a
borderless full-screen window with no title bar, no cursor and no interface.

```bash
./build/bin/atem_fx --list-displays
```

```text
ID         NAME                           RESOLUTION   REFRESH
1          Built-in Retina Display        3024x1964    120.00 Hz  (primary)
2          LG ULTRAGEAR                   1920x1080    144.00 Hz
```

Enumeration opens no window and changes no display configuration.

```bash
./build/bin/atem_fx --output 2
```

Or pick the display in the OUTPUT panel while running. **Stop output**, the
**No output** entry and the **Escape** key all end it. Escape matters when the
output lands on the display holding the interface: the window covers the stop
button too.

Processing stays 1920×1080 and the picture is fitted with black bars on a
display of another shape, never stretched.

While an output is live it paces the engine and the preview window stops
waiting for its own display; the vsync checkbox has no effect until the output
closes. `--output` needs a window and is ignored under `--headless`.

An unknown display id warns and starts with no output rather than refusing to
start: losing the wall is bad, having nothing at all is worse.

### PROGRAM as a webcam

```bash
./build/bin/atem_fx --webcam
```

macOS only, and it is a *client* of an already installed camera extension
(OBS's) rather than one this build installs: call applications therefore list
the device as **OBS Virtual Camera**. The OUTPUT panel has the same switch. A
wall and a call are two consumers of the same PROGRAM picture and are normally
used together. Setup, limits and the Windows gap are in
[VIRTUAL_CAMERA.md](VIRTUAL_CAMERA.md).

### Camera permission

**macOS.** The first time a camera is selected the system asks for permission,
and the answer can arrive long after the request — until then the panel reads
`waiting for camera permission`. If it was denied earlier, grant it in
**System Settings › Privacy & Security › Camera**.

This is why the macOS build produces `atem_fx.app` rather than a bare
executable: macOS denies camera access to a binary with no `Info.plist`
carrying `NSCameraUsageDescription`. `bin/atem_fx` is a symlink into the bundle,
so every command in this document works unchanged.

**Windows.** There is no prompt; the device either opens or fails. If it fails
with access denied, check **Settings › Privacy & security › Camera**.

### Shader check

```bash
./build/bin/atem_fx --check-shaders
```

Compiles every shader in the backend's directory — not only the ones the
current chain uses, because an effect nobody has enabled yet is exactly the one
whose syntax error goes unnoticed. Opens no device and needs no display, so it
belongs in CI next to the self-test.

---

## Dear ImGui

The only required external dependency. By default CMake fetches it from GitHub, pinned
to the tag in `ATEMFX_IMGUI_TAG` (currently `v1.91.9`). To build without
network access, point CMake at a local checkout:

```bash
cmake -S . -B build -DATEMFX_IMGUI_DIR=/path/to/imgui
```

---

## Shaders

Shaders are compiled at runtime, from `shaders/hlsl` or `shaders/metal`
depending on the backend. They are located, in order, from:

1. `ATEMFX_SHADER_DIR` if set;
2. a `shaders` directory beside the executable, or up to five levels above it;
3. the source tree, baked in at configure time (`ATEMFX_SHADER_SOURCE_DIR`).

The build copies `shaders/` next to the executable on every build, and that
copy wins. To hot-reload the real sources while working on effects, point the
environment variable at the repository:

```bash
ATEMFX_SHADER_DIR=$PWD/shaders ./build/bin/atem_fx
```

Then use **Reload shaders** in the stats panel. A shader that fails to compile
keeps its previous version and reports the error in the panel, so a typo never
blacks out the output.

D3D11 compiles `fullscreen.hlsl` as the shared vertex shader; each effect file
is the pixel shader. Metal prepends `common.metal` (which includes the vertex
stage) onto every fragment file at compile time.

---

## Fonts

The UI uses two faces: a sans for anything read as a word and a mono for
anything read as a measurement — panel headers, the stats strip, the header's
technical line. Neither is committed. Each is located, in order, from:

1. `ATEMFX_FONT_UI` / `ATEMFX_FONT_MONO` if set, as a path to a `.ttf`/`.ttc`;
2. `assets/fonts` beside the executable, in the bundle's `Resources`, or up to
   five levels above the executable — where the brand faces go once they are
   licensed and committed (`BigShouldersDisplay-Regular.ttf`,
   `GeistMono-Regular.ttf`);
3. the platform's own fonts — SF and SF Mono on macOS, Segoe UI and Consolas
   on Windows;
4. ImGui's built-in bitmap font, so a machine with none of the above still
   renders.

```bash
ATEMFX_FONT_UI=/path/to/Display.ttf ./build/bin/atem_fx
```

The atlas is rasterised at the density of the display the window is on, not at
ImGui's coordinate unit, and rebuilt when the window moves to a display of a
different density. That is what keeps text sharp on a Retina panel: an atlas
built one-to-one with ImGui units would be drawn at twice its size.

---

## Debugging

On macOS, run with Metal's validation layers when touching the backend:

```bash
MTL_DEBUG_LAYER=1 MTL_SHADER_VALIDATION=1 ./build/bin/atem_fx --frames 300
```

On Windows, a Debug build enables the D3D11 debug layer automatically when it
is installed, and falls back cleanly when it is not.

---

## Continuous integration

Protection gate only — no package upload. Workflow:
[`.github/workflows/ci.yml`](../.github/workflows/ci.yml).

Triggers: every pull request to `main`, and every push to `main`. The job
`macos` must pass before a PR can merge (branch protection).

### What it runs

On a **self-hosted macOS runner with a Metal GPU**:

```bash
cmake -S . -B build-ci -DCMAKE_BUILD_TYPE=Release
cmake --build build-ci -j "$(sysctl -n hw.ncpu)"
ctest --test-dir build-ci --output-on-failure
./build-ci/bin/atem_fx --check-shaders
./build-ci/bin/atem_fx --headless --frames 200
```

A machine without Metal cannot run the headless step. GitHub-hosted macOS
runners are not used for this workflow for that reason.

### Windows package workflow

[`.github/workflows/windows.yml`](../.github/workflows/windows.yml) runs on a
GitHub-hosted `windows-2022` runner (free: the repository is public). It is
not a required check; `macos` stays the merge gate.

Triggers: pull requests to `main`, pushes to `main`, tags `v*`, and manual
runs (**Actions › windows › Run workflow**). Steps: Release build with Visual
Studio 2022, CTest, `--check-shaders`, then `scripts/package_windows.ps1`,
whose headless 200-frame smoke runs from the staged folder. The runner has no
GPU; Direct3D 11 still creates a feature level 11_1 device on the Microsoft
Basic Render Driver, which is enough for the headless gate and proves nothing
about a real display, camera or frame rate.

Every run uploads the unpacked `CamVJ/` folder as the artifact
`CamVJ-<version>-<sha7>-windows-x64` (kept 90 days; downloading needs a
GitHub login). A tag `vX.Y.Z` also attaches the ZIP to that tag's GitHub
release, creating the release when it does not exist. The tag must equal the
version in `CMakeLists.txt` or the job fails before publishing. Two copies go
up, the versioned ZIP and `CamVJ-windows-x64.zip`, whose name never changes,
so this link always serves the newest release:

```text
https://github.com/antonioreal97/CamVJ/releases/latest/download/CamVJ-windows-x64.zip
```

The macOS DMG is not built by any workflow; it is still made with
`scripts/package_macos.sh` and attached by hand.

### Self-hosted runner setup

1. On the Mac that will run CI: install Xcode (full app, not only CLT), accept
   the license (`sudo xcodebuild -license accept`), and put CMake 3.21+ on
   `PATH` (Homebrew `cmake` is fine).
2. In the GitHub repo: **Settings → Actions → Runners → New self-hosted
   runner**. Follow the macOS ARM64 instructions.
3. When configuring the runner, add labels exactly:
   `self-hosted`, `macOS`, `ARM64` (the first two are defaults; add `ARM64`
   if the installer did not).
4. Install the runner as a service so it survives logout
   (`./svc.sh install && ./svc.sh start` from the runner directory).
5. Confirm the runner shows **Idle** in the GitHub UI, then open a PR — the
   `ci / macos` check should appear.

The workflow uses a dedicated `build-ci/` tree and deletes it at the end of
every run (including failures) so the next job starts clean. Do not point the
runner’s working directory at your interactive `build/` checkout.

Until a runner with those labels is online, jobs stay queued. Branch
protection that requires `ci / macos` only works after that check has run at
least once.

---

## Versioning

One source of truth: `project(AtemFx VERSION x.y.z)` on line 3 of
`CMakeLists.txt`. CMake stamps it on the binary as `ATEMFX_VERSION`, which
`src/core/Version.h` exposes as `atemfx::kVersion`; everything that reports a
version reads that. Nothing repeats the number by hand.

```bash
./build/bin/atem_fx --version      # CamVJ 1.1.0 (Metal)
```

Four places show it, all from the same constant:

| Where | Looks like |
| --- | --- |
| `--version` and the `--help` banner | `CamVJ 1.1.0 (Metal)` |
| the startup log, and the headless timing banner | `CamVJ 1.1.0 ready: Metal backend, processing 1920x1080` |
| the UI header, in the grey strip beside the wordmark | `v1.1.0    1920x1080    Metal` |
| the macOS bundle and the package file name | `CamVJ-1.1.0-macos-arm64.dmg` |

`--version` is answered before anything else is parsed, like `--help`: it opens
no device and is never refused for the company it keeps on the command line.
A build made outside this CMake (an IDE indexer, a hand compile) has no
`ATEMFX_VERSION` and reports `0.0.0-dev` rather than claiming a release.

Current version: **1.1.0**, the first with a Windows package. `v1.0.0` is the
earlier macOS-only release.

To release a new version:

1. bump `project(AtemFx VERSION ...)` in `CMakeLists.txt`;
2. reconfigure and build Release, then run the headless gate and CTest;
3. package (below) and check that `--version` and the file name both carry the
   new number;
4. tag `vX.Y.Z` on the commit that carries the bump and push the tag: the
   `windows` workflow publishes the Windows ZIP to that release by itself;
   attach the DMG from step 3 by hand.

Do not pass `-v` / `-Version` to produce a release package: an override that
disagrees with `CMakeLists.txt` puts a version in the file name that nothing in
the bundle repeats. The flag is for one-off builds.

The binary (`atem_fx`) and the bundle id (`fx.atem.engine`) are not versioned
and do not change — a new bundle id would invalidate the macOS camera grant.

---

## Distribution packages

Unsigned packages for handing builds to other machines. There is no Apple
Developer ID / notarization and no Windows Authenticode yet — recipients will
see Gatekeeper or SmartScreen warnings. Code signing is a later step, not part
of these scripts.

DeckLink stays **off** in the default package (no SDK bundled). Brand fonts are
optional and fall back to system faces.

### macOS — DMG

Requirements for recipients: macOS 11+, Metal GPU.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j8
./scripts/package_macos.sh
```

Produces `dist/CamVJ-<version>-macos-<arch>.dmg` with `CamVJ.app`, an
Applications symlink (drag-to-install), and `READ_ME_FIRST.txt` (Gatekeeper,
camera permission, LED wall path, OBS Virtual Camera). On the current release
host this is `dist/CamVJ-1.1.0-macos-arm64.dmg`; Intel Macs can build a local
`macos-x64` package, but no universal binary is produced by the script. Inside
the bundle the executable remains `atem_fx` and the bundle id remains
`fx.atem.engine` so an existing camera TCC grant is not invalidated. Shaders
live in `Contents/Resources/shaders`.

First open on another Mac: right-click the app → **Open** (Gatekeeper). Grant
camera access when prompted, or later under **System Settings › Privacy &
Security › Camera**.

Options: `-B BUILD_DIR`, `-v VERSION`, `--skip-smoke`. Without `-v` the version
comes from `CMakeLists.txt` — see [Versioning](#versioning).

### Windows — ZIP

Requirements for recipients: Windows 10 1703+, Direct3D 11 feature level 11_0.
Build and package **on Windows** (Visual Studio 2022 x64); the ZIP cannot be
produced from a macOS host.

```bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
powershell -ExecutionPolicy Bypass -File .\scripts\package_windows.ps1
```

Produces `dist/CamVJ-<version>-windows-x64.zip` containing `CamVJ/` with
`CamVJ.exe` (renamed from `atem_fx.exe`) and `shaders/` beside it. Unzip
anywhere and run `CamVJ.exe`. SmartScreen may warn on first launch — choose
**More info** → **Run anyway** when you trust the build.

Options: `-BuildDir`, `-Version`, `-SkipSmoke`. Without `-Version` the version
comes from `CMakeLists.txt` — see [Versioning](#versioning).

The MSVC runtime is linked statically (`CMAKE_MSVC_RUNTIME_LIBRARY`), so the
ZIP runs without the Visual C++ Redistributable. CI builds the same ZIP on
every run — see [Windows package workflow](#windows-package-workflow).

---

## Linux

Not supported. It would need implementations of `src/gpu/Rhi.h` and
`src/platform/Window.h` — Vulkan and a window backend — and nothing else would
have to change. CMake fails at configure time on anything that is not Windows
or Apple.
