# nib

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The filtering is
> GPU-only and has no C++ mirror, so the central claim is measured rather than
> asserted: `nibtest --flow` renders concentric rings whose tangent direction
> is known in closed form, adds noise, and reports how far the plugin's own
> flow field is from the truth in degrees, probing the same shader code that
> ships. A control sweep fails if any parameter turns out to do nothing (see
> [Building and testing](#building-and-testing)).

Line drawing for Resolume Arena and Avenue, as an FFGL effect. It turns a clip
into ink: continuous, closed strokes on paper, rather than the glowing outline
most edge effects give you.

Most edge effects ask one question per pixel: *how fast is tone changing
here?* That gives a magnitude, which has no memory of direction, so it can't
tell a stroke from a speck, and its answer at one pixel has nothing to do with
its answer at the neighbour along the same line.

nib asks which way the drawing runs first, and then steers two filters by
that answer in opposite directions: a difference of Gaussians **across** the
flow, which is the only direction in which a band-pass is measuring an edge
at all, and a line integral convolution **along** it, which is what joins a
per-pixel response into a stroke. A pixel whose neighbours along the same
line agree survives; one that fired on its own doesn't.

Turn `Flow` down to zero and the second filter is skipped: what's left is
plain isotropic XDoG, which is what the effect would be without the idea in
it. That comparison ships as a preset, so you can check the claim in one
click rather than taking my word for it.

The [project page](https://stoatworks-labs.com/software/nib/) has the downloads and the video.

![Three test shapes as ink on paper: concentric rings, a hatched panel and a circle](docs/thumb.png)

<sub>Three test shapes as ink on paper (concentric rings, a hatched panel and a circle), rendered by the plugin's own offline harness (`nibtest`) rather than captured from Resolume.</sub>

[![nib: flow-guided line drawing for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=T0nKJW0gyGo)

*[Watch it](https://www.youtube.com/watch?v=T0nKJW0gyGo) (55 seconds): Flow taken away and given back, Scale from a hairline to a broad stroke and a heavier Weight, Threshold greying the paper and Falloff from a faint wash to a hard pen line, Coherence, Length and Passes on straight railings, Detect On moving from luma to saturation to red, Stability from fresh every frame to lingering, and the clip itself, dimmed, as paper before a brown ink on cream and Mix back to the clip. It's rendered by the plugin's own harness over Resolume's bundled demo clips rather than captured from Resolume.*

<!-- downloads:start -->

## Download

**[v0.1.5](https://github.com/stoatworks-labs/nib/releases/tag/v0.1.5)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`nib-0.1.5-macos-universal.dmg`](https://github.com/stoatworks-labs/nib/releases/download/v0.1.5/nib-0.1.5-macos-universal.dmg) | 206 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`nib-macos-universal.zip`](https://github.com/stoatworks-labs/nib/releases/latest/download/nib-macos-universal.zip) | 171 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`nib-0.1.5-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/nib/releases/download/v0.1.5/nib-0.1.5-windows-x86_64-setup.exe) | 216 KB |
| x64 · .zip archive | [`nib-windows-x86_64.zip`](https://github.com/stoatworks-labs/nib/releases/latest/download/nib-windows-x86_64.zip) | 110 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/nib/releases](https://github.com/stoatworks-labs/nib/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Controls

- **Detect On:** which channel carries the drawing. A red line on a blue
  field has enormous chroma contrast and almost no luminance contrast, so
  Saturation isn't an exotic setting. **Alpha** (new in v0.1.6) draws the
  outline of artwork delivered with transparency, whatever colour it is:
  Luma finds a light logo on nothing, but a dark one reads the same on both
  sides of its own edge and draws nothing at all.
- **Line:** Scale (how fine a drawing), Sharpness, Threshold, Falloff (wash
  to pen line), Weight (a heavier nib, dilated rather than blurred).
- **Flow:** Flow (off is plain XDoG), Coherence (how far apart two edges may
  be before they're allowed to disagree about direction), Length (how far
  along a stroke to reach for the rest of it), Passes (1–3; each iteration
  darkens what the last one believed and runs again, which is what closes
  gaps in a faint edge).
- **Time:** Stability. Asymmetric on purpose: ink appears at once and fades
  slowly, because a line that arrives late is drawn on the wrong frame.
- **Ink:** ink and paper colour, or the clip itself as paper, dimmed or not,
  or nothing at all for an alpha layer.

Eight factory instruments on the **Preset** control: Pen and Ink, Unguided
(XDoG), Charcoal, Technical Pen, Alpha Ink, Overlay, Cyanotype, Woodcut.

## Presets in Resolume's menu

From v0.1.6 the eight are also in **Resolume's own preset menu**, the
dropdown at the top of the effect's panel, with four more the Preset control
doesn't have:

- **Comic Line**: heavy black outlines over the clip itself, the one paper no
  factory instrument uses.
- **Chalkboard**: chalk-white strokes on a green-black board.
- **Sepia Sketch**: brown ink on cream.
- **Marker**: a broad, solid black line on white.

There's nothing to install. The first time Arena or Avenue loads Nib, it
writes them into `Documents/Resolume Arena/Presets/Video Effects/SW Nib/`
before Resolume reads that folder, so they're there on the first launch.
They're ordinary Resolume presets. They leave Detect On, Mix and Opacity
alone, because those belong to your material and your composition. Nib only
replaces a preset it wrote and you haven't changed: edit one and yours stays,
and delete one and it stays gone. Delete the whole folder to get them all
back. Set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.6, and still early days.** v0.1.6 is the first release loaded into
Resolume: Arena 7.29 on macOS, through its REST API, where all twelve presets
recall exactly and Alpha was measured on a black disc over transparency, and
Arena 7.27.1 on a Windows VM with software rendering. Before that, everything
was verified through the offline harness, which drives the real plugin class
headlessly. There's no OpenFX port. Since 2026-09-25 the
harness has had the fleet's frame-piping mode, `nibtest --pipe`/`--script`, with
no change to the plugin, and the video above was rendered with it over
Resolume's bundled demo clips. It's only been measured on macOS (Apple
Silicon): 0.66 ms/frame at 720p, 1.51 at 1080p, 6.60 at 4K. A Windows
installer ships from CI. The four point
releases since v0.1.1 are a Windows installer that no longer touches the
system PATH, dependency maintenance, the name `SW Nib` in Resolume's browser
(v0.1.4), and a log file that's actually written (v0.1.5): the logger was
never initialised, so every line went straight in the bin. v0.1.6 adds
Alpha to Detect On and the presets in Resolume's own menu.

## Browser demo

**<https://nib-demo.stoatworks-labs.com/>**: the plugin's own ten passes in WebGL2,
every control with its own name, group and default, and the eight presets. nib has
no CPU half, so nothing that draws on the page is a port: the shaders are spliced
unedited into `demo/shaders.js`, and `demo/tools/check_shaders.py` (run by
`tools/verify.sh`) fails on a changed character. Only the control mappings, the
presets and the order the passes run in are ported. Checked once against
`nibtest --pipe` fed the same frames, it came out within one level of 255 bar a
handful of pixels on hard ink edges. The page's clips are clean and synthetic, so
Flow shows less there than it does on footage; try your own. It needs WebGL2 with
`EXT_color_buffer_float`. It's a demo, not the plugin, and the page says what it
doesn't reproduce.

## Building and testing

C++17 + GLSL 4.10, CMake, FFGL 2.1 (SDK vendored as a submodule). macOS
builds are universal (arm64 + x86_64); Windows needs GLEW via vcpkg.

    git clone --recursive https://github.com/stoatworks-labs/nib
    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build
    cmake --install build          # into Resolume's Extra Effects

The offline harness renders the real plugin class headlessly:

    ./build/nibtest --out /tmp/frame.png       # the test card, drawn
    ./build/nibtest --flow                     # the measurement, in degrees
    ./build/nibtest --presets /tmp/p.png       # every preset, checked distinct
    ./build/nibtest --alpha                    # a dark logo on transparency
    ./build/nibtest --bench                    # 720p through 4K
    python3 tools/sweep.py                     # no control is silently dead
    tools/verify.sh                            # all of it

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT.

The method is from the published computer-graphics literature: Winnemöller's
extended difference-of-Gaussians (XDoG), and Kang, Lee and Chui's
flow-based DoG with an edge tangent flow. Both are described in papers, not
copied from anyone's source; the implementation here is this repo's own.
