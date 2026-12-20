# CamVJ — Roadmap

**59.94 fps is the engineering target everywhere.** Older notes said "60 fps"
for M0 acceptance; the budget in code and in `App::reportTimings()` is
16.68 ms (59.94). The engine does not lock the frame rate.

M1 is the real test of the project. It is worth more than half the application.
M1's DeckLink and ATEM SDK work remains Windows-only, but the active sequence is
now macOS-first: finish operator confidence on macOS — camera, Vision tracking,
Auto Frame, display output and packaging — before returning to Windows hardware
validation.

---

## Milestones

| Milestone | Result                                         | Status |
| --------- | ---------------------------------------------- | ------ |
| M0        | GPU engine running with a test source          | **done** |
| M1        | DeckLink IN → GPU → DeckLink OUT               | paused until macOS validation is complete |
| M2        | Effect *graph* (DAG) and a feedback effect     |        |
| M3        | Presets (JSON) on top of the existing UI       | **opened early** — FX-009 minimum shipped for macOS show path |
| M4        | ATEM integration                               |        |
| M5        | MIDI + audio reactive                          |        |
| M6        | Fill/Key and advanced features                 | **opened early** — FX-026 operator overlays shipped |

### What M0 actually delivered

- Application skeleton, window, frame loop, headless self-test.
- Dual GPU backends behind `src/gpu/Rhi.h`: **Metal (macOS)** and
  **Direct3D 11 (Windows)**.
- GPU test pattern source at 1920×1080 (not MP4).
- Linear `EffectChain` + `EffectRegistry` + generic `ParameterSet` UI.
- Effects: Passthrough, RGB Split, Pixelate, Mirror — each with HLSL and MSL.
  (`fm_raster`, `subpixel`, `shutter`, `frame_delay`, `vhs`, `crt` and
  `auto_frame` were added afterwards, on the same abstraction, then
  `face_mosaic`: twelve today.)
- ImGui panels: Source, Effects (add/remove/reorder), Preview, Stats.
- CPU and GPU timing. Measured on macOS, Apple M4, 1920×1080: 3000 frames at
  134 fps with vsync, 0.7 ms of GPU processing against a 16.68 ms budget.

M0 acceptance in one sentence: the application renders a test source
continuously at 1920×1080 and applies RGB Split and Pixelate in real time on
the GPU, with FPS and frame-time measurement visible (or printed in
`--headless`).

### Active priority: macOS production/demo path

As of 2026-09-09, development is explicitly **macOS-first**. The next work is
not `decklink_capture_win.cpp`; it is validating the show path already available
on macOS:

1. manual UI inspection of the CamVJ layout/theme and parameter-loop controls;
2. live camera validation, especially the Sony FX30 UVC path;
3. Auto Frame validation with a moving presenter and visible SOURCE crop
   preview;
4. display output to the intended external display or LED processor input;
5. unsigned macOS package verification.

The executable plan is
[`docs/plans/2026-09-09-macos-first-development.md`](plans/2026-09-09-macos-first-development.md).

### M1 progress and next Windows validation

FX-010 adds standalone `--list-decklink` discovery with an optional Windows
DeckLink SDK build and an unavailable stub elsewhere. It reports device
names, capture/playback capabilities and supported video connections, then
exits before rendering initialization. It does not detect a live signal or
start capture, playback or hotplug monitoring.

The implementation is **pending Windows build and hardware validation**;
FX-010 is not done. That validation is intentionally deferred until the active
macOS path above is complete. When Windows work resumes, verify the SDK build,
driver failure diagnostics, zero devices and the metadata reported by a real
device. The macOS headless gate continues to protect the M0 rendering path; it
cannot validate DeckLink.

The remaining M1 work is FX-011 capture, FX-012 playback, FX-013 frame queues
and FX-014 video timing, including separation of processing from the UI. The
portable FX-011 seam now exists (`decklink_capture.h` plus `DeckLinkSource`),
but the Windows SDK capture implementation and hardware validation are still
open.

### Extension to the current effect system

Requested on 2026-09-08: optional looping automation for each parameter of
each existing effect node. The extension adds Sine, Triangle, Ramp Up,
Ramp Down and Square, value bounds, cycle duration, phase, pause and restart
through the generic parameter UI. Each node owns its loops independently;
they continue through effect bypass and reordering. Settings last for the
session only.

Build, CTest and the macOS headless gate passed on 2026-09-09; manual UI
inspection is still pending. This bounded extension does not open the M2 graph,
M3 presets or M5 MIDI/audio work, and does not change the M1 DeckLink validation
requirements. Scalar automation has a standalone C++ test registered through
CTest; the macOS headless gate remains required.

### Subject tracking and auto framing

Requested on 2026-09-08, after parameter loops: keep a person or object framed
while they move, so a camera on a stage can feed a LED wall without an
operator riding the shot. Design and behaviour in [TRACKING.md](TRACKING.md).

Delivered as three parts, only one of which is an effect: a `Tracker`
interface with a Vision implementation on macOS, a portable `FramingController`
with its own CTest, and an `auto_frame` effect that crops on the GPU. Tracking
reads the frames capture already produced in system memory, on its own thread,
so it adds no GPU work and no readback and cannot cost a video frame.

**Windows has no detector** (FX-022). The effect and the controller are
portable and run there on manual controls; the sensor is missing and choosing
its replacement is a dependency decision, not an implementation task. It is
deferred, not blocking: the show this was requested for runs on macOS, so
Vision is the production detector here.

Live camera validation is the open item, and it is the important one — it
needs camera permission, which the headless gate cannot grant.

The output half of that gap is now closed for a display: see **Display output**
below. Returning a clean signal to an ATEM input is not, and is still M1.

Like parameter loops, this is a bounded extension of the existing linear chain.
It does not open the M2 graph, M3 presets or M5 modulation work, and it does
not change what M1 owes.

### Display output

Requested on 2026-09-08, after subject tracking: send the processed frame to a
display, so the engine can feed a LED processor the way a Resolume machine
does — one signal out, mapped on the other side.

Delivered as three pieces along the existing platform/RHI seam:
`enumerateDisplays()` and `OutputWindow` in `src/platform/`, `OutputSurface`
created by the graphics device. An OUTPUT panel under SOURCE, plus
`--list-displays` and `--output ID`. Behaviour and measurements in
[VIDEO_PIPELINE.md](VIDEO_PIPELINE.md).

Validated on macOS against a 1920×1080 144 Hz panel: 112–116 fps at 8.6–8.9 ms
per CPU frame, under 1 ms of it GPU work. The Windows pieces are written
against the same contract and have not been compiled — the same state FX-010
is in.

This is a display output. It is not genlocked, the operating system paces it,
and it does not make M1 smaller: SDI in, SDI out and the frame queues are
untouched, and a clean return to an ATEM input still needs DeckLink playback.

### PROGRAM safety and the webcam output

Requested on 2026-09-09, after display output: what is on the wall right now,
and how it comes off in one move. PROGRAM became four operator states in one
control — FX, Clean, Freeze, Black — with FX and Clean as the ends of a
0.35 s dissolve through the `crossfade` shader. `Clean` removes the look and
keeps the framing. Freeze and Black keep capture, tracking, the chain and the
output surface running, so the wall never sees a dead signal. Input loss
latches Freeze, never picks an input, and never overrides an operator Black.
Behaviour in [RUNTIME.md](RUNTIME.md#program-safety); `program_output` and
`source_health` have their own CTests.

The same PROGRAM picture also goes out as a webcam on macOS (`--webcam`), as a
client of an installed camera extension rather than one this build installs —
so calls list it under OBS's name. Design and limits in
[VIRTUAL_CAMERA.md](VIRTUAL_CAMERA.md). Windows is not implemented.

Operator reliability follow-up: automatic display-change handling invalidates
lost or reconfigured routes without selecting another screen or reopening a
returning one. Stable IDs preserve active/pending selections across list
changes. Webcam-only PROGRAM continues with an unavailable preview; output
lifecycle runs before preview acquisition and the hidden windowed loop has a
bounded software cadence. Portable route/lifecycle checks and a macOS
notification check cover these paths; cable pulls against the intended LED
processor and Windows validation remain separate acceptance work.

Like the extensions before it, this is bounded work on the linear chain. It
does not open M2, M3 or M5, and it does not reduce what M1 owes.

### Face Mosaic (crowd faces)

Requested on 2026-09-19: a live-camera VJ effect that copies every face in the
audience across the frame. Plan, decisions and measurements in
[plans/2026-09-19-face-mosaic.md](plans/2026-09-19-face-mosaic.md).

Phase 1 is in: a Vision face sensor with persistent ids, the `face_mosaic`
effect, and `SpritePass`, the one RHI addition, decided with the user rather
than added in passing. Verified headless (CTest, shaders, a synthetic-face
probe, 64 tiles at 0.54 ms GPU); **not yet with a live crowd**, and the D3D11
half is not compiled.

Like the tracking extension this is bounded. Its feedback phase is FX-008 and
waits for M2; its presets wait for M3. It opens neither.

### What M2 is *not*

M0 already has a linear chain, a registry, generic parameters, and
`TargetPool::persistent()`. M2 is the **graph** (branching / DAG, FX-007) and
a real **feedback effect** (FX-008). Do not start M2 work because the
infrastructure looks ready.

### What M3 is *not*

The UI already rendered any effect from `ParameterSet`. M3 is **presets**
(save/load JSON, recall buttons). FX-009.

**FX-009 minimum (event path):** scene presets serialize the linear chain
(order, enable, parameters, parameter loops), the bounded overlay stack,
FX/Clean PROGRAM mode, and Auto Frame state including portrait. Schema v2 adds
overlays; v1 remains readable with an empty stack. Factory looks ship in-process; operator looks
live under Application Support. Venue boot (`boot.json`) remembers the last
source id, output display id and portrait flag — separate from looks, so a
recall cannot silently re-route the wall. Freeze/Black are not stored in a
look. Hand-rolled JSON, no third-party parser. This does not open M2 or M5.

### Bounded operator overlays (FX-026)

M6 is opened early only for operator-authored RGBA graphics. The OVERLAYS
sidebar imports exact 1920×1080 or 1080×1920 PNGs — static files or 2–300 frame
PNG sequences — into a managed library and drives a maximum four-layer GPU
stack after `EffectChain` and before `ProgramOutput`. Import is asynchronous
and never takes a graphic live by itself. Clean dissolves overlays with the
visual look, Freeze/Black keep playback running behind PROGRAM, and scene
preset v2 stores the stack. Details are in [OVERLAYS.md](OVERLAYS.md).

This does **not** deliver Fill/Key outputs, blend modes, video-file playback,
generated text, arbitrary layer transforms or a layer DAG. Those remain M6/M2
work. macOS build, portable tests, shader compilation and the 200-frame gate
are validated; the Windows picker/WIC/runtime path is written but still needs
a Windows build and native validation.

### Recording PROGRAM (FX-027)

Requested as a bounded exception to "no recording in V1": one video track of
PROGRAM to Apple ProRes 422 HQ, 10-bit 4:2:2, 1920×1080, from the same seam
as the webcam. No audio, no codec choice, no streaming, no ISO of source or
preview. Details and the validation still owed are in
[RECORDING.md](RECORDING.md).

---

## Backlog

| Issue  | Function              | Milestone | Status |
| ------ | --------------------- | --------- | ------ |
| FX-001 | App skeleton          | M0        | done   |
| FX-002 | GPU backends (D3D11 + Metal) | M0 | done   |
| FX-003 | Video texture         | M0        | done   |
| FX-004 | Effect interface      | M0        | done   |
| FX-005 | RGB Split             | M0        | done   |
| FX-006 | Pixelate              | M0        | done   |
| FX-007 | Effect Graph          | M2        |        |
| FX-008 | Feedback buffer / effect | M2     |        |
| FX-009 | Presets               | M3        | minimum shipped (scene recall + venue boot + factory looks); JSON schema may grow |
| FX-010 | DeckLink discovery    | M1        | implemented; Windows build/device validation pending |
| FX-011 | DeckLink capture      | M1        | portable source seam implemented; Windows SDK capture pending |
| FX-012 | DeckLink playback     | M1        |        |
| FX-013 | Frame queues          | M1        |        |
| FX-014 | Video timing          | M1        |        |
| FX-015 | ATEM discovery        | M4        |        |
| FX-016 | Program/Preview state | M4        |        |
| FX-017 | AUX control           | M4        |        |
| FX-018 | FX Bus                | M4        |        |
| FX-019 | MIDI                  | M5        |        |
| FX-020 | Audio analysis        | M5        |        |
| FX-021 | Camera inputs         | M0        | done   |
| FX-022 | Subject tracking      | —         | macOS implemented, pending live camera validation; Windows detector deferred (show runs on macOS) |
| FX-023 | Display output        | —         | macOS implemented and measured; Windows pieces pending a build |
| FX-024 | PROGRAM safety (FX / Clean / Freeze / Black, input loss) | — | implemented, with `program_output` and `source_health` CTests |
| FX-025 | PROGRAM as a webcam   | —         | macOS implemented (client of an installed extension); Windows not implemented |
| FX-026 | Operator overlays (PNG / PNG sequence) | M6 | implemented; macOS verified, Windows runtime validation pending |
| FX-027 | Record PROGRAM (ProRes 422 HQ) | — | macOS written, pending build and show-machine validation; Windows not implemented |

FX-006's sibling Mirror shipped in M0 as well; it was never given its own
issue number. Neither did the effects added after it — `fm_raster`,
`subpixel`, `shutter`, `frame_delay`, `vhs` and `crt` — because a new effect
costs two shaders, one `.cpp` and one registration line and never touches the
pipeline (`AGENTS.md` §4).

---

## Open gaps that are not issues yet

- Catch2 — not wired. Parameter automation and the framing controller have
  standalone C++ tests through CTest; headless remains the required rendering
  check.
- Windows subject detection — no equivalent of Vision, and every candidate is
  a third-party dependency or a shipped model file. Options and their costs
  are in `docs/TRACKING.md`.
- spdlog — call shape in `Log.h` matches; implementation is `printf`.
- General application config remains absent. Scene presets, venue boot and
  overlay manifests use deliberately scoped hand-written JSON schemas.
- CI — macOS self-hosted gate exists (`.github/workflows/ci.yml`: build,
  CTest, `--check-shaders`, headless 200). Windows is built, tested and
  packaged on a GitHub-hosted runner (`.github/workflows/windows.yml`), and a
  `v*` tag publishes the ZIP to the release; the D3D11 path is compiled but
  still unvalidated on real Windows hardware. Setup notes are in
  [BUILD.md](BUILD.md#continuous-integration).
- Packages are unsigned: no Apple Developer ID / notarization, no Windows
  Authenticode. Versioning and the release steps are in
  [BUILD.md](BUILD.md#versioning).
