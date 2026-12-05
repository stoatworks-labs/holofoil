# holofoil

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code) (Anthropic), directed and reviewed by a human author. Its behaviour is measured rather than asserted. An offline harness drives the plugin's own class in a headless GL context and checks each claim against an independent model.
>
> - **Colour:** every pixel's light matches a wavelength-by-wavelength sum of the grating equation through the CIE colour matching functions, within 0.18 % of the brightest. Its dominant wavelength is the grating's, within 0.83 of a bound derived for it.
> - **Areas and passthrough:** a reverse holo is the exact complement of a holo. At zero Mix the clip comes through bit for bit.
> - **The checks can fail:** 18 negative controls and 29 one-character mutants show it.
>
> On macOS, **Resolume Arena 7.29** has loaded it and, through Arena's REST API, listed and recalled every preset in its own menu and drawn each as a still; nobody has watched it move there. On Windows v0.1.0 was loaded into **Resolume Arena 7.27.1**, and every control that can act on a still picture changed Arena's picture; v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (1 skipped). Full details are under [Status](#status).

Trading-card foil, as an FFGL effect for [Resolume](https://resolume.com) Arena and Avenue. Put the foil in the art window (a holo), around it (a reverse holo) or over the whole card. Emboss it plain, crosshatched, with discs, in shards or as glitter. Then tip the card under a lamp. The colour comes from a diffraction grating: each wavelength leaves the foil at its own angle, so the rainbow sweeps as the card moves.

The [project page](https://stoatworks-labs.com/software/holofoil/) has the downloads, the [user guide](https://stoatworks-labs.com/software/holofoil/guide/) and the video.

![The same trading-card clip in four rows: holo, reverse holo, full foil and sparkle, each at Tilt Y 0, +5 and +10 degrees. In the holo row a band of spectral colour, red below and blue above, climbs through the art window as the card tips. In reverse holo and full foil the frame and text box take the colour too. Sparkle is a fine glitter over the whole card.](docs/finishes.png)

<sub>Rendered by `hftest`, the offline harness, not captured from Resolume. The harness's own card, the art frozen, under the default strip lamp. `tools/figures.py` makes these.</sub>

![Six more finishes at the same three tilts: cosmos discs, cracked-ice shards, a diagonal crosshatch, a square crosshatch over the whole card, cold foil, and etched.](docs/textures.png)

[`docs/tip.mp4`](docs/tip.mp4) shows one cycle of the default motion: the card tipping toward and away, 12° each way, every 5 s. It plays holo, reverse holo, cracked ice and sparkle side by side.

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/holofoil/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`holofoil-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/holofoil/releases/download/v0.1.1/holofoil-0.1.1-macos-universal.dmg) | 271 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`holofoil-macos-universal.zip`](https://github.com/stoatworks-labs/holofoil/releases/latest/download/holofoil-macos-universal.zip) | 224 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`holofoil-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/holofoil/releases/download/v0.1.1/holofoil-0.1.1-windows-x86_64-setup.exe) | 272 KB |
| x64 · .zip archive | [`holofoil-windows-x86_64.zip`](https://github.com/stoatworks-labs/holofoil/releases/latest/download/holofoil-windows-x86_64.zip) | 146 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/holofoil/releases](https://github.com/stoatworks-labs/holofoil/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

[![Holofoil: holographic trading-card foil under any clip, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=Lustt96QYow)

## The one idea

**Holographic foil is a reflection grating: aluminium embossed with ridges about a micron apart.** Light of wavelength λ leaves it in order *m* only where the part of (v + l) in the surface is *m*λ/*d* along the grating's direction *g*:

    (v + l)∥ = (m λ / d) g          v: toward the eye, l: toward the lamp, d: the pitch

That is the grating equation. So a pixel's hue is λ = *d* (v + l)·g / *m*, and holofoil computes it per pixel in linear light. The lamp is not a point: it is a Gaussian in direction, round or a long strip. Each pixel therefore sees a spectral line with a centre and a width, read from a table of the colours of such lines through the CIE 1931 matching functions. Order 0 is the mirror, and the grooves take some of each wavelength from it (Raman–Nath: J₀²).

The pattern sets the grating region by region: its direction, its pitch and the lean of its surface. Everything else falls out:

- **Bands sweep as the card tips**, across the lines and in spectral order.
- **A big or rough lamp washes the colour toward silver.** Roughness is exactly a bigger, dimmer lamp.
- **The mirror is tinted by the groove depth.** The default 130 nm leaves it warm. At 210 nm it is magenta, with green gone.
- **A near lamp or eye spreads a rainbow across a still card.**
- **Ink is a filter.** Light print shows the foil and dark print kills it.
- **Cell patterns flash rather than sweep.** In cosmos, cracked ice and sparkle every cell has its own grating, so the cells light one at a time.
- **A plain grating under a round lamp is only a streak.** That is why the default lamp is a strip light and the default motion tips the card toward and away (Tip) rather than rocking it.

## Finishes

| finish | Foil Area | Pattern | and |
|---|---|---|---|
| holo | Art Window | Rainbow | (the default) |
| reverse holo | Around Art | Rainbow | |
| full foil | Whole Card | Rainbow | |
| shiny (sparkle) | Whole Card | Sparkle | Facet Tilt and Roughness up |
| cosmos | Art Window | Cosmos | |
| cracked ice | Art Window | Cracked Ice | Facet Tilt 6–10° |
| diagonal crosshatch | Art Window | Crosshatch | |
| square crosshatch | Whole Card | Crosshatch | Grating Angle 45° |
| cold foil | Bright Ink | Rainbow | Groove Depth ~60 nm: mostly mirror, registered to the print's light areas |
| etched | Bright Ink | Sparkle | Roughness 4°, Groove Depth ~100 nm |

Rainbow foil and cold foil differ mainly in Groove Depth. Around 130–160 nm most of the light goes into the colours; below about 80 nm most of it stays in the mirror.

## Presets in Resolume's preset menu

From v0.1.1 Resolume's own preset menu (the dropdown at the top of the effect's panel) has six. Holofoil has no Preset control of its own, so these are Arena-only:

- **Reverse Holo**: Around Art, Rainbow, tipping 12° every 5 s. The default foil and lamp, round the art window.
- **Full Sparkle**: Whole Card, Sparkle, Circle at 10° every 4 s, Facet Tilt 12°, Roughness 2° and Groove Depth 150 nm: glitter over the whole card.
- **Cracked Ice**: Art Window, Cracked Ice, Swing at 15° every 5 s, Facet Tilt 8°.
- **Square Crosshatch**: Whole Card, Crosshatch, Grating Angle 45°, tipping 12° every 5 s.
- **Cold Foil**: Bright Ink, Rainbow, Lamp Orbit at 20° every 6.7 s, Groove Depth 60 nm and Roughness 1°: mostly mirror, on the light parts of the print.
- **Cosmos Orbit**: Art Window, Cosmos, Lamp Orbit at 20° every 4 s, under a larger, brighter lamp (4° across, 4 times as long, Brightness 2) on a 1200 nm grating, Groove Depth 150 nm.

The rates are cycles a second with Motion Sync on Free; on Beat or Bar they count beats or bars. Every preset sets the whole look (the area, pattern, motion, lamp, foil and print), so switching from one to another never keeps half of the last. They leave alone the way you hold the card (Tilt X and Tilt Y), Motion Sync, Viewer Distance, the art window (Window X, Window Y, Window Width, Window Height, Corner and Softness), Threshold, Mix and Arena's own Opacity. Threshold depends on the clip's print levels, so set it per clip; it matters for Cold Foil, whose Bright Ink area keys on it.

There's nothing to install. The first time Arena or Avenue loads Holofoil, it writes them into `Documents/Resolume Arena/Presets/Video Effects/SW Holofoil/` (Avenue's own folder in Avenue) before Resolume reads that folder. Holofoil only replaces a preset it wrote and you haven't changed: edit one and yours stays, delete one and it stays gone. Delete the folder to get them all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Keyed clips

From v0.1.1 a keyed or transparent clip keeps its transparency through Holofoil. Before, the foil glowed across the transparent areas (with Whole Card, a rectangle of rainbow light over the layers below) and half-transparent edges came out too bright. A clip with no transparency renders exactly as before.

## Controls

- **Finish**
  - **Foil Area**: Art Window, Around Art, Whole Card, Bright Ink, Dark Ink or Clip Alpha.
  - **Pattern**: Rainbow, Crosshatch, Cosmos, Cracked Ice or Sparkle.
- **Card**
  - **Tilt X** and **Tilt Y**: ±40°.
  - **Motion**: Hold, Tip, Swing, Circle or Lamp Orbit.
  - **Motion Depth**: 0–40°.
  - **Motion Rate**: 0.02–4 a second, beat or bar.
  - **Motion Sync**: Free, Beat or Bar.
  - **Viewer Distance**: 0.6 picture widths to infinity.
- **Lamp**
  - **Lamp X** and **Lamp Y**: ±80°.
  - **Lamp Distance**: 0.4 widths to infinity.
  - **Lamp Size**: 0.2–20°.
  - **Lamp Length**: 1 (round) to 20 (a strip across the room).
  - **Lamp Brightness**.
- **Foil**
  - **Pitch**: 500–3000 nm.
  - **Grating Angle**.
  - **Groove Depth**: 0–400 nm.
  - **Pattern Scale**.
  - **Facet Tilt**: up to 20°.
  - **Roughness**: up to 10°.
- **Print**
  - **Ink**: how much the print filters the foil.
  - **Base**: how much of the paper's white the foil replaces under ink.
- **Area**
  - **Window X**, **Window Y**, **Window Width**, **Window Height**, **Corner** and **Softness**.
  - **Threshold**, for the ink areas.
- **Output**
  - **Mix**.

Every control is smooth to automate. An LFO on Tilt or Lamp X never steps; `--smooth` checks that. Lamp Orbit holds the card still and moves the lamp round it, so the colours follow the light.

The defaults:

- **Motion:** the card tipping gently toward and away (Tip, 12°, 0.2 Hz) at arm's length (2.5 widths).
- **Lamp:** a strip light 35° up, three widths off, 2° wide and 8 times as long.
- **Foil:** a 900 nm grating, 130 nm deep, with its lines running across the card.

## Status

**v0.1.1**, public at [github.com/stoatworks-labs/holofoil](https://github.com/stoatworks-labs/holofoil) since v0.1.0 (2026-11-02). CI builds it for macOS and Windows on every push.

v0.1.1 adds the six presets in Resolume's own menu and fixes three things:

- **Keyed clips keep their transparency** (above).
- **Resolume's OpenGL state is given back** when Holofoil loads, draws and unloads. Before, it could leave Resolume, or the next effect, without the program and textures it had bound, and if the host had a pixel upload buffer bound, Holofoil drew nothing at all.
- **The log is written even when the home folder's name contains a quote**, and loading no longer starts a shell to make the log folder. Inside Resolume the first instance also writes the bundled presets (above).

### Measured offline, on macOS

`tools/verify.sh` passes on this machine (Apple M4 Max, macOS 26) against a fresh universal Release build. It runs every picture check at **two rasters**, 630×882 (a card) and 320×180, and again on **Apple's software renderer** at 320×180.

The harness's reference never uses the plugin's table, its spectral lines or its along/across algebra. It computes the light wavelength by wavelength, in double, in a card frame built from rotation matrices.

| check | result |
| --- | --- |
| `--grating` | Five scenes: a far lamp overhead, a turned card, a near lamp, the second order alone, and the defaults' strip lamp with roughness. Each pixel's light against the per-wavelength sum is worst **1.8e-3** of the brightest (bound 1e-2). Its dominant wavelength against *d*·\|s·g\|/*m* over 470–600 nm is worst **0.83** of a bound that grows with the line's width. |
| `--mirror` | With no groove, the highlight is at the mirror point (L_z E + E_z L)/(E_z + L_z) for near and far eyes and lamps on a turned card: worst **0.001 px** (bound 0.01). |
| `--groove` | The mirror's colour against J₀² through the matching functions, at six depths from 0 to 400 nm: worst **5.7e-6**. It is white at 0 nm and magenta at 210 nm. |
| `--lamp` | Purity falls as the lamp grows from 1° to 16°. Roughness *r* matches a lamp √(1 + (h_z r)²)° wide, dimmer by the ratio of the areas, to **3.0e-7**. The absolute light matches the spectrum to **2.2e-3**. |
| `--patterns` | Each pattern, read out of the shipped shader, embosses what it says: the crosshatch splits 0.50 / 0.50 / 0.25, cosmos discs cover 17–19 %, and shard and glitter directions are uniform. Every pixel's light is the spectrum's for the grating there, to **3.3e-3**. |
| `--complement` | Art Window + Around Art, and Bright Ink + Dark Ink, sum in linear light to the clip plus the whole card's foil, to **3.7e-7**. Where one is the clip, the other is the whole foil, bit for bit on the GPU. Apple's software renderer does not repeat a draw bit for bit, so there the bound is 2e-5. |
| `--window` | Coverage against an exact per-pixel integral: straight edges **1.5e-5**, rounded corners within their derived bound. Whole pixels are bit-exact on the GPU; outside the window they are bit-exact everywhere. |
| `--luma` | The ink areas key on Rec. 709 luminance in *linear* light, encoded back: **1.1e-6**. |
| `--ink` | foil = C (1 − Ink + Ink·Base) + sheen (1 − Ink + Ink·C), in light, and Mix fades in light: **4.9e-7** over five prints. |
| `--passthrough` | Mix 0, and every pixel outside the area, gives back the clip **bit for bit**, for every area and pattern, and alpha never moves. |
| `--smooth` | Halving Tilt's step halves the largest frame-to-frame change (ratio **1.95**). |
| `--clock` | A host clock 499,217,238 ms in renders the same take as one starting at 0 s, in Free, Beat and Bar. |
| `--state` | The host's GL state comes back in all six areas, across a resize and a rebuild of the colour table. |
| `--glstate` | A host with its own program, vertex array, buffers, textures on units 0–3, blending, depth, cull, scissor and alignments, with and without a pixel unpack buffer bound, gets all of it back from InitGL, every draw (the colour table built and rebuilt among them) and DeInitGL: **24** of 24, 0 items changed. v0.1.0 changed up to 4 items a step, and with an unpack buffer bound every draw failed. |
| `--alpha` | A keyed, premultiplied clip in four areas and patterns: **0** transparent pixels lit, a part-transparent pixel exactly its alpha times the opaque one (bound 1e-6), opaque pixels and alpha unmoved. v0.1.0 lit every transparent pixel with Whole Card. An opaque clip renders byte for byte as v0.1.0 did. |
| `--redraw` | Each instant drawn three times at one host time, as Resolume draws preview, output and thumbnails, renders the take drawn once, **byte for byte**, in seconds and on a millisecond clock. |
| `--construct` | The first constructor takes microseconds (14 µs, bound 1 ms) and makes no log folder; InitGL makes it under a path with a quote and a space in it. |
| `--motion`, `--controls`, `--cues`, `--names` | No GL needed: the motion's phase and shapes, every slider's ends and middle against the numbers above, cue sheets, and 36 parameter names. |
| `--negative` | **18** deliberately wrong models, **18** caught. |
| `tools/mutate.sh` | **29** one-character mutants (21 in the GLSL), **29** caught. |
| `tools/sweep.py` | All **31** controls change the picture. |
| `--film 40 --repeat 3` | The moving card with every instant drawn three times is byte for byte the take drawn once. |
| shaders | All 3 compile through `glslc`, not only through Apple's driver. |
| Arena presets | `presets/arena/**.xml`, compiled into the plugin, agrees with `presets/arena.json`. |
| the bundle | Universal (`x86_64 arm64`), exports `plugMain` and ad-hoc signs. `oxbow`, a stand-in host, reads `SW Holofoil` / `HF01` / `effect` with 36 parameters and renders 120 frames through `plugMain`. |

### In Resolume, on macOS

**Resolume Arena 7.29** on this Mac has loaded v0.1.1. Through Arena's REST API, every preset in its own menu was listed and recalled exactly, and each was drawn there as a still on a test picture. That is all: nobody has watched it moving in Arena, timed it there or used it in a show.

### In Resolume, on Windows

v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (1 skipped).

For v0.1.0, the fleet's Arena gate ran the release workflow's own Windows build in **Resolume Arena 7.27.1** on win-lab, a test machine with no GPU (Mesa's software renderer), twice. Both runs: **9 passed, 0 failed, 1 skipped**.

- The DLL loads, registers as `HF01` (an effect) and appears in Arena's effect list.
- All 37 parameters Arena shows (its own Opacity and the plugin's 36) match their names, order, types, ranges and defaults. The two names at FFGL's 16-character limit arrive whole.
- It renders, Arena's log has no shader or error lines, and Arena stays up.
- Against a still picture, **all 28 controls that can act on one** changed Arena's picture. The skip is Motion Depth, Motion Rate and Motion Sync, which only set how the card moves over time: two grabs of a moving card differ at any setting. `hftest --motion` and `--clock` check them offline.

### Cost

GPU time per frame on an M4 Max at 4K:

- defaults: **0.53 ms**
- Cracked Ice over the whole card: 0.81 ms
- Cosmos: 1.12 ms
- Groove Depth automated, which rebuilds the colour table every frame: 1.04 ms

At 1080p every pattern is under 0.3 ms, and automating Groove Depth costs 0.57 ms.

### Not established

- **Resolume has only driven it through its REST API on macOS**, against stills. On Windows it has run only on software rendering, against a still picture. Nobody has watched Motion Sync follow Arena's transport, or timed it in Arena on either.
- Not yet **seen by eye** beside a real foil card. The measurements show the plugin does what the optics say; they do not show the optics are the right ones for a given card. Finish pitches and groove depths are typical values for embossed holograms, not measured from any trading card.
- **Patterns are point-sampled.** A crosshatch at its natural scale is about 8 px a period at 720 wide and aliases on smaller rasters. Raise Pattern Scale there.
- **Light comes from one lamp, with no room around it.** A mostly-mirror foil, such as cold foil, shows nothing away from the lamp's reflection.

## Browser demo

**<https://holofoil-demo.stoatworks-labs.com/>**: every finish and pattern, every control with
its own name, group and default, over the harness's trading card or the fleet's test clips. The
shaders are the plugin's own GLSL, spliced unedited (`demo/tools/check_shaders.py`, run by
`tools/verify.sh`); the CPU half (the controls, the card's frame, the lamp and the motion) is a
JavaScript port, and `demo/tools/crosscheck/` renders it and `hftest` over the same frames: in
fourteen cases covering every Foil Area, Pattern and Motion, at three rasters, every pixel is
within one level of the plugin's and at least 99.997% are identical. It is a demo, not the
plugin, and says what it leaves out.

## Build

macOS, universal (Apple Silicon and Intel):

```bash
git clone --recurse-submodules https://github.com/stoatworks-labs/holofoil
```

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
```

```bash
cmake --build build
```

```bash
cmake --install build
```

The last one copies `Holofoil.bundle` into `~/Documents/Resolume Arena/Extra Effects`. Restart Arena and it's under Effects as **SW Holofoil**.

Windows needs Visual Studio 2022 and vcpkg (for GLEW); see `.github/workflows/ci.yml`.

## Building and testing

```bash
tools/verify.sh
```

That runs everything:

- a fresh universal build
- every check at two rasters and on the software renderer, the host checks (GL state, keyed clips, repeated draws, the constructor) among them
- the negative controls and the mutants
- the sweep for dead controls
- the bundle's architecture and plist, and an ad-hoc signature
- a host's view of the bundle through `oxbow` (set `OXBOW=` to its binary)
- that the compiled-in Arena presets match `presets/arena.json`
- the render cost

`CLAUDE.md` lists the checks one by one.

Render a frame of your own:

```bash
./build/hftest --out /tmp/holofoil.png --set "Pattern=Cracked Ice" --set "Foil Area=Around Art"
```

## License

MIT. See [LICENSE](LICENSE) and [ATTRIBUTIONS.md](ATTRIBUTIONS.md).

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->
