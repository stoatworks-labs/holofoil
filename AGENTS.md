# AGENTS.md: Holofoil

Read this before you change the optics, the colour table, the lamp, a tolerance in the harness or a default.

## The idea

The clip is a printed card with holographic foil under the print. The foil is a reflection grating. Light of wavelength λ reaches the eye off it in order *m* when the in-plane part of (v + l) is *m*λ/*d* along the grating's direction *g*, and zero across it. That is the grating equation in direction cosines (Harvey and Vernold).

Everything the plugin draws is that equation, per pixel, in linear light, for an extended lamp:

1. **The lamp is a Gaussian in direction,** with covariance **S** (2×2, direction cosines in the card's plane). It is round (Lamp Size) or a strip (× Lamp Length), with the long axis level in the room. `LampSpread()` in `Card.cpp` builds S. It projects the lamp's two extents, carried into the card's frame, onto the surface.
2. **Each order is a Gaussian spectral line.** Light of wavelength λ left the lamp along *t g*, *t* = *m*λ/*d*, through s = (v + l)∥. The eye therefore sees the lamp's Gaussian along that line:
   - centre λ = *d* (gᵀS⁻¹s)/(gᵀS⁻¹g)/*m*
   - width *d* / (√(gᵀS⁻¹g) *m*)
   - overall weight exp(−½ (n·s)²/(nᵀSn)), with n across g.

   The derivation is in `sheenAt()` in `Shaders.cpp`.
3. **A table holds every such line's colour.** It is 2048 × 129 RGBA32F, the table pass in `Shaders.cpp`:
   - **Columns:** the centre, warped as u = ½ + ½c/(|c| + 600), so that negative orders and the far reaches both fit.
   - **Rows 0–127:** the width, geometric from 0.5 nm over a ratio of 4000, 64 rows for each of orders 1 and 2.
   - **Row 128:** the mirror's colour, the whole spectrum × J₀².

   Each entry is the line through the Wyman–Sloan–Shirley fit and the groove's Raman–Nath efficiency J_m²(2πh/λ), integrated with 96 taps over ±6σ. It is built on the GPU only when Groove Depth (or the NoEfficiency test hook) changes.
4. **Order 0 is the mirror:** the lamp's own Gaussian at s. It is white on bare foil and J₀²-tinted under a grating.
5. **Patterns set g, d and the surface's lean per region** (Toisoul et al.'s idea):
   - Rainbow is one grating.
   - Crosshatch is two line families at ±45° to Grating Angle, with bare mirror between.
   - Cosmos is discs, each with its own grating, on the plain grating.
   - Cracked Ice is Voronoi shards.
   - Sparkle is tiny square cells.

   A cell's grating comes from a PCG hash: direction uniform over half a turn, pitch 0.8–1.25×, lean uniform over the disc of slopes up to Facet Tilt.
6. **Roughness widens the lamp.** A normal spread σ widens the reflected cone by h_z σ, so S′ = S + (h_z σ)²I, and the light is dimmed by √(det S/det S′).
7. **Ink and area come last:**
   - foil = C (1 − Ink + Ink·Base) + sheen (1 − Ink + Ink·C)
   - lit = mix(C, foil, area × Mix), in linear light
   - The areas are the window's coverage, its complement, the ink's luminance (Rec. 709 on linear light, encoded back) against Threshold, or alpha.

## Looked at, nothing taken

ATTRIBUTIONS.md is generated from stoatworks-backend and has no section for these, so they are recorded here.

- **simeydotme/pokemon-cards-css** (GPL-3.0). It does screen-space CSS blending, with no wavelengths and no gratings. No code, asset, number or name came from it.
- **GPU Gems, chapter 8** (all rights reserved), **the OpenGL Shading Language §14.2** (licence not stated), and **Alan Zucconi's spectral fits** (credit required). Holofoil reads colour from the CIE fit (Wyman, Sloan and Shirley) instead.

## Decisions taken without asking

- **Name and id.** `SW Holofoil`, `HF01`, bundle `com.stoatworks.ffgl.holofoil`, harness `hftest`.
  - Not `foil`: `~/Projects/presentation/foil` exists.
  - HF01 was checked free against all 136 ids in `~/Projects/*/*/source` and `~/dev`.
  - Built in `~/dev/holofoil`, then moved to `~/Projects/resolume/holofoil` (slitscan's route) and made public at github.com/stoatworks-labs/holofoil the same day, on Allan's go-ahead.
- **Effect, not mixer; not lenticular.** Lenticular (LN01) is a mixer that picks one of two layers through a lens sheet. Holofoil is an effect on one clip and throws colour from a grating.
  - Shared with lenticular: the card stays put while the eye and lamp move round it, distances are in picture widths, and the eye is at (cos Ty sin Tx, sin Ty, cos Ty cos Tx).
  - The code is new.
- **No trademarks.** Plugin name, labels and option names are generic: Rainbow, Crosshatch, Cosmos, Cracked Ice, Sparkle, Art Window, Around Art.
  - The README's finish table uses collectors' generic terms (holo, reverse holo, cold foil, etched), never a game's name or a rarity's brand name.
  - The figure row for the horizontal-and-vertical crosshatch is called "square crosshatch".
- **Nothing from pokemon-cards-css** (GPL-3.0). Its approach is screen-space CSS blending, not optics, and nothing was needed from it.
- **The lamp is a strip by default.** A 1-D grating under a point or round lamp lights only the pixels where s runs along g: a streak (Toisoul §4.3).
  - The first version, under a round lamp overhead with the card rocking sideways, showed almost nothing.
  - A strip lamp running across the room is how foil is usually seen (a ceiling tube, a window).
  - The defaults are Lamp Length 8, so 2° × 16°. The long axis is capped at 0.866 (60° either side) so S stays a sensible Gaussian.
- **The default motion is Tip** (toward and away, about Tilt Y, 12°, 0.2 Hz). It sweeps the grating's colour along its direction (up the card, lines across) under that lamp. Swing (side to side) is there, but under the default lamp it mostly moves the streak.
- **Colour.**
  - **Matching functions:** the WSS multi-lobe fit (no tables to ship).
  - **sRGB conversion:** the IEC matrix, **white-balanced on the fit's own equal-energy white**, so a flat spectrum is white rather than the pink (1.20, 0.95, 0.91) the bare matrix gives.
  - **Out-of-gamut colour:** handled by **adding white** until the lowest channel is zero. That moves a colour straight toward white, so its dominant wavelength against the fit's white is kept, which is what the hue check measures.
  - **No clamping:** light above 1 is passed to the host as it is.
- **Orders 0, ±1, ±2 only.** Order 3 begins at *d*·s ≥ 1.2 µm: near grazing at the default 900 nm, in view at coarse pitches. The spec says so.
- **Efficiency: Raman–Nath (thin sinusoidal grating), not RCWA.** It gives the right shape (the shallow grooves are bluish in the first order, warm in the mirror, magenta near 210 nm). Its absolute level is the ideal one; real embossed foil does worse, and Lamp Brightness stands in for that.
- **Ink is a filter crossed twice:** foil × C. This follows the print literature ("the lighter areas are more reflective"; a process ink on metal tints it).
  - Base is how much of the paper's own white the foil replaces under the ink.
  - The defaults are Ink 0.6, Base 0.7, Brightness 1.5, chosen by eye on the harness card: the print stays readable and the foil shows.
- **The window and complement.**
  - The window is a rounded box whose coverage is a one-pixel ramp of the SDF, exact for straight edges.
  - Around Art is 1 − that coverage, so it is the complement to the float.
  - Default window: 0.84 × 0.42 at (0.5, 0.64), matching the harness card's art box.
- **Passthrough is bit-exact.** Where the area is 0 or Mix is 0, the shader returns `texelFetch` of the clip and skips linear light, the table and the encode.
- **No trig in the GLSL.** The grating's and the crosshatch's directions and tan(Facet Tilt) come from the CPU. A cell's random direction uses `cosSinTurns()`, a quarter-turn reduction plus a Taylor series good to 2e-9. `verify.sh` greps for trig.
- **PCG hash, not `fract(sin(...))`:** the same cells on every GPU.
- **The test hooks ship.** `uniform int Hooks` and its branches are in the shipped shader, so the harness measures the real one. Every branch is uniform, and the cost is in the bench (0.53 ms at 4K with them).
- **CI has no GL.** `.github/workflows/ci.yml` builds for macOS (arm64) and Windows (x64, vcpkg's GLEW). The macOS runner cannot make an accelerated GL context, so it runs `hftest --list`, `hftest --offline` and `tools/glslc.sh`; the pixel checks run in `tools/verify.sh`, on a Mac.
- **Six Arena-native presets, no Preset control** (v0.1.1). They answer the old open question with names from the finish table, no trademarks: Reverse Holo, Full Sparkle, Cracked Ice, Square Crosshatch, Cold Foil, Cosmos Orbit. `presets/arena.json` is written by hand; each preset sets every control outside its `keep` list, so switching never inherits half a look. `keep` is the hand pose (Tilt X/Y), Motion Sync, Viewer Distance, the art window, Threshold (it depends on the clip's print levels), Mix and Arena's Opacity.
- **The About block** is generated by the backend's `sync-about.py` from the website's projects.json: the text line and four buttons (User guide, Project page, Source on GitHub, Support the work), 36 parameters in all. It comes last, so a sync that adds a button moves no control. Never edit `StoatworksAbout.h` by hand.

## The traps actually hit

- **The streak.** Described above: sideways rocking under a round lamp overhead showed nothing. The physics was right; the defaults were wrong.
- **The dominant wavelength is a delicate measurement.** The hue check first disagreed by 10–110 nm, from four separate causes:
  1. The fit's white is not (⅓, ⅓). Dominant wavelength is now taken against the fit's own equal-energy white.
  2. The ends of the locus are ill-conditioned: a tiny chromaticity error is tens of nm. The check covers 470–600 nm only.
  3. The fit's locus curls back past ~650 nm. The search runs 400–650.
  4. A wide line's centroid is pulled toward where x̄+ȳ+z̄ is larger. The bound is 0.25 + 0.044 σ_λ² nm, where 0.044 is the steepest d ln(x̄+ȳ+z̄)/dλ over 470–600, computed separately.
- **The window's total area could not be bounded by π/12 of a pixel per corner.** Lattice sampling of a curved edge errs by up to 0.63 px². The check now integrates each pixel's exact coverage over 2048 strips and bounds per pixel:
  - straight edges 1e-4
  - corners 0.044 + √2³/(12 r): the ramp's worst on a 45° edge, plus curvature
- **Purity below a degree saturates.** At 0.2° and 0.5° the line is narrower than sRGB can show, and both clip to the same gamut edge. The lamp check uses 1–16°.
- **A mirror pose off the frame.** One `--mirror` pose put the highlight outside 320×180 and fitted noise. All poses are inside both rasters now.
- **The software renderer builds the table in seconds,** about 6 s at 96 taps (10 s at 256).
  - Each check used to create a plugin instance per case: 60 for passthrough, a table build each.
  - They now keep one instance per raster (`Rigs`) and set every control they use before each render.
  - The whole software pass takes about 5 minutes.
- **A ratio cannot see a common factor.** The recorded mutation is below.
- **Patterns are point-sampled.** At its natural scale (0.012 widths, 8.6 px at 720 wide) the crosshatch aliases on small rasters. The figures use Pattern Scale ×2. No anti-aliasing was added in 0.1.0.
- **A mostly-mirror foil shows nothing away from the lamp.**
  - Cold foil (Groove ~60 nm) under the default lamp, 35° up, is blank at Tilt Y 0–10°: the mirror angle is near −17°.
  - Real cold foil looks "icy" because it reflects the room. Holofoil has one lamp and no room.
  - The figures light cold foil and etched with a lamp level with the eye, 5° wide.
- **Apple's software renderer does not repeat a draw bit for bit.**
  - The first `verify.sh` failed `--complement` there: the bitwise "where one is the clip, the other is the whole card's" did not hold. The count of "part-covered" pixels changed from run to run (4570, 4800, 5051, 5218, 5281), although it is fixed on the GPU.
  - **Measured:** with nothing changed, the first draws after the program is linked differ from later ones by up to 5.7e-6 (84 float steps), in blocks of rows, by a different amount each run. That is consistent with the renderer swapping in a differently compiled shader part way through; that cause is inferred, not confirmed.
  - **The fix is in the harness, not the plugin.** Which side is the clip is read off the passed-through pixels, which are bit-exact on every renderer. A claim that two *draws* agree is bit for bit on the GPU and within 2e-5 on the software renderer (`drawsAgreeWithin()`). Each check prints which it held to, and the worst gap.
  - A first attempt that also classified "the whole card's" by tolerance misfiled pixels of coverage 0.99999 as whole. Do not classify by a tolerance.

### Resolume's habits, found for v0.1.1

The first three were real defects, and each has a check that fails on v0.1.0's code (the counts below are from runs against it). The fourth already held and is now checked.

- **The host's GL state was not given back.** Every `ffglex::Scoped*` helper resets to 0 on exit rather than restoring, so each draw left the host no program and no texture on units 0 and 1 (and none on the host's active unit, the frame the colour table was allocated), and InitGL's quad left no vertex array and no array buffer. Worse, with a host pixel unpack buffer bound, the colour table's `glTexImage2D` read from that buffer instead of a null pointer, failed, and every draw returned FF_FAIL. **`ScopedGLState` (`GLState.h`) is now the fleet's `HostGLState` in all but name** (program, blend equation, draw and read framebuffers, unpack buffer and alignment, the textures on units 0 and 1, on top of what it saved before) and wraps InitGL and DeInitGL as well as ProcessOpenGL. `hftest --glstate` (24 checks) dirties all of it, with and without an unpack buffer, and compares after InitGL, four draws (a table build and a rebuild among them) and DeInitGL: v0.1.0 changed 2–4 items a step and failed every draw with the unpack buffer bound.
- **Keyed clips lit up.** Resolume hands an effect premultiplied colour. The foil pass treated it as straight, so it added foil light where alpha was 0 and too much where alpha was partial. **The foil pass now un-premultiplies, does the optics and re-premultiplies by the clip's alpha.** `hftest --alpha` (8 checks): nothing lit where alpha is 0, a quarter- or half-alpha pixel exactly that share of the opaque one (bound 1e-6), opaque values and alpha unmoved. v0.1.0 lit all 139,356 transparent pixels with Whole Card at 630×882. An opaque clip is byte for byte v0.1.0's (`--film 30`, defaults and Whole Card Cosmos, `cmp` identical). Its negative control is the twelfth hook, `kHookStraightAlpha` (1 << 13): the premultiplied input read as straight colour and the result not premultiplied.
- **A shell for the log folder.** `Diag` ran `mkdir -p '<path>'` through `std::system()`; a quote in `$HOME` or `HOLOFOIL_LOG_DIR` ended the shell's quoting, so no folder and no log, and a fork inside the host on every load. **It is mkdir(2) per component now.** `hftest --construct` (2 checks, run once because it times the process's first constructor): 14 µs against a 1 ms budget with no log folder made, then InitGL under `it's a "log"/holofoil logs` makes the folder and writes the log. The constructor is not disk-free, though: inside Arena or Avenue the first instance runs `installBundled` (the presets), and its logger `presetLog` calls `diag::init` itself so the line is not lost.
- **Repeated draws.** Resolume draws each instant several times at one host time (preview, output, thumbnails). Holofoil already advanced its motion only by host time, so this held on v0.1.0 too; `hftest --redraw` (3 checks) and verify.sh's Pipe step (`--film 40` against `--film 40 --repeat 3`, byte for byte) now keep it that way.

**Traps hit while adding them:**

- **A harness option that takes a value swallows the next argument.** `--repeat N` takes a number, so a check of the same name is read as the option, and the argument after it as its value. The check is `--redraw` for that reason.
- **verify.sh can die without saying why.** It runs under `set -euo pipefail`. When a check fails with no `FAIL` line in its output (a usage error, as above), the check loop's `grep -E 'FAIL' | sed` exits 1, the pipeline fails and the script stops there, before its own `fail "hftest --<check>"` line. A run that ends with no verdict after a check is this.
- **The software renderer evaluates Cosmos ~1e-6 differently depending on neighbouring pixels**, old shader and new alike (v0.1.0's code moved 370 opaque values there). `--alpha`'s "opaque unchanged" comparison is within 1e-6, not bit for bit, for that reason.

## Verified, and assumed

**Verified** on this Mac (the numbers are in the README's Status and the spec):

- each pixel's light matches the grating equation wavelength by wavelength, and its hue is the grating's
- the mirror point
- J₀² in the mirror
- roughness ≡ a wider, dimmer lamp
- each pattern's statistics, and its light
- the complements, to the float (bit for bit on the GPU where one side is the clip; within 2e-5 on the software renderer, for the reason above)
- the window's coverage
- the luminance keying and the ink model
- bit-exact passthrough
- smooth tilt
- the clock's unit and origin
- GL state: given back by InitGL, every draw and DeInitGL, with or without a host unpack buffer (`--glstate`)
- a keyed clip stays premultiplied and transparent areas unlit (`--alpha`)
- each instant drawn three times is the take drawn once (`--redraw`, `--repeat`)
- the first constructor in microseconds; the log folder made under a path with a quote (`--construct`)
- every slider's range
- a stand-in host (oxbow) loads it, reads 36 parameters and renders 120 frames
- on macOS, Resolume Arena 7.29 loads v0.1.1 and, through its REST API, lists and recalls every Arena preset exactly; each was drawn there as a still on a test picture (never watched moving)
- the compiled-in preset XML matches `presets/arena.json` (verify.sh's "Arena presets" step)
- v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (1 skipped)
- on Windows, v0.1.0 in Resolume Arena 7.27.1 (win-lab, software rendering): it loads the release workflow's DLL, reads all 36 parameters as declared, renders with a clean log, and every control that can act on a still changes its picture (plugin-bench's `arena/expect/holofoil.json`, twice: 9 passed, 0 failed, 1 skipped)

**Assumed, not measured:**

- That this is what a real card looks like. No real foil card has been photographed and compared. The optics are textbook; the finish recipes (pitch, depth, pattern, cell size) come from generic hologram literature (dot-matrix pixels 65 µm, 1000–1300 lines/mm, 120–210 nm deep), not from trading cards.
- That Raman–Nath's shape is close enough, and that one lamp is enough.
- That Resolume on macOS calls it in a show as the harness and oxbow do. Arena 7.29 on a Mac has only driven it through its REST API, against stills.
- That Motion follows Arena's transport. The gate's carrier is a still, so Motion Depth, Motion Rate and Motion Sync are only checked offline.

## Would this hold on another rasteriser, at another raster?

- **Another rasteriser.** Every picture check also passes on Apple's software renderer at 320×180, a second GL implementation. Nothing checked depends on a filtered read except the table, which is read with `texture()` between texels on purpose and is checked against a reference that has no table at all.
- **Another raster.** Every check runs on a portrait card (630×882) and a landscape frame (320×180), so neither the window's fractions nor the optics' picture widths depend on the aspect.

## The negative controls and mutants

**Negative controls.** `hftest --negative` runs 18 wrong models. Fourteen are built into the real shader through `SetHooksForTest` (twelve distinct hooks, two used twice; the twelfth, `kHookStraightAlpha`, is v0.1.1's); two are switches in the plugin's C++ (absolute phase, snapped tilt); two are in the harness (the clock's unit, ramped cues). Every one must fail its check:

- the lamp subtracted (×2)
- the grating's direction ignored
- the lamp at infinity (×2)
- one grating angle everywhere
- the mirror keeping all its light
- roughness ignored
- an unsmoothed Around Art
- square corners
- luminance from code values
- the sheen added unfiltered
- a linear-light round trip
- an absolute motion phase
- a snapped tilt
- a millisecond clock taken as seconds
- ramped cues
- the premultiplied input read as straight colour (`--alpha`)

**Mutants.** `tools/mutate.sh` changes one character of the shipped code and runs the one check that should see it. It makes 29 mutants: 21 in the GLSL, 8 in the C++. `tools/mutate.sh TEXT` runs only those whose description contains TEXT.

### The recorded GLSL mutation

The first full run, 2026-11-02, caught 28 of 29. The survivor:

    source/Shaders.cpp
    float gain  = sqrt( ( LampSpread.x * LampSpread.z - LampSpread.y * LampSpread.y ) / det );
                                                                                       ^ / -> *
    == mutant: GLSL: the lamp's area in the wrong place, every pixel scaled by its determinant
       FAIL  --lamp still PASSES -- the check does not cover this code

**Why it survived.** `--lamp` compared a rough foil under a small lamp with a smooth foil under the equivalent wider lamp, scaled by the ratio of their areas. The mutant multiplies every render by a determinant (about 1e-7 for a degree-wide lamp). Both renders therefore went black together, and their ratio was still exactly right.

**The fix.** `--lamp` now also checks the rough render's absolute light against the spectrum's, wavelength by wavelength. On the rerun:

    == mutant: GLSL: the lamp's area in the wrong place, every pixel scaled by its determinant, / -> *
       ok    --lamp fails against the mutant (exit 1):
              FAIL  Roughness 1 degrees under a 1 degree lamp ... worst 1.7e-07 of 0.000 (bound 1e-5); against the spectrum's ...

`--grating` would have caught it too, since it checks absolute light. But the mutant names `--lamp`, and a check should catch what it claims to cover. The lesson stands for any ratio-only comparison: anchor one side to an absolute reference.

## The sweep's honest list

`tools/sweep.py` sweeps all 31 controls, each where it acts. Pattern Scale and Facet Tilt are swept on Cracked Ice, Threshold on Bright Ink; the rest use the defaults, which already tip the card and use Ink 0.6. All 31 are live.

`--bare` (no context) reports these as dead, and that run exits 1 on purpose:

- **Pattern Scale** and **Facet Tilt:** Rainbow has no cells.
- **Threshold:** the art window ignores the ink.

The weakest live controls are Motion Rate (0.15 mean 8-bit at 320×180), Corner (0.18, swept 0 to 1) and Softness (0.24). Every other control moves the picture by at least 0.59.

## Arena presets (v0.1.1)

- **Source:** `presets/arena.json`, by hand. After editing it, run `python3 arena_presets.py build <repo>` from `~/Projects/infrastructure/stoatworks-backend/resolume-presets`; that writes `presets/arena/Video Effects/SW Holofoil/*.xml`. Commit both.
- **Compiled in** by `cmake/ArenaPresets.cmake`; `source/ArenaPresets.{h,cpp}` is the fleet kit's installer, vendored, called from the constructor: once per process, only inside Arena or Avenue, into `Documents/Resolume Arena/Presets/Video Effects/SW Holofoil/`. It replaces only a preset it wrote and the user hasn't edited; `STOATWORKS_ARENA_PRESETS=off` stops it.
- **Checked** by verify.sh's "Arena presets" step (`arena_presets.py build . --check`; skips loudly without the backend checkout, or point `ARENA_PRESETS_KIT` at the script).
- **Schema:** `arena_presets.py harvest` re-reads the control list from a running Arena into `presets/arena-schema.json`.
- **Threshold is kept on purpose:** it depends on the clip's print levels. Cold Foil (Bright Ink) depends on it, so the docs tell users to set it per clip.

## The browser demo (2026-11-02)

`demo/` is <https://holofoil-demo.stoatworks-labs.com>, built to the fleet's `resolume-demo`
kit rules (`~/Projects/resolume/specs/DEMO-BRIEF.md`), from slitscan's. What a reader of it
must know:

- **The shaders are the plugin's**: kQuadVertex, kCommon and the table and foil fragments,
  plus kVersion, spliced by `demo/tools/check_shaders.py --write` into `demo/shaders.js` and
  compared character for character, with the JOIN on both sides (`Assemble( Pass )`, InitGL's
  vertex and two fragment stages, plugin.js's copy). Both programs compile and link in WebGL2
  as spliced: nothing needed `port()` beyond its version and precision lines. `tools/verify.sh`
  runs the check.
- **The CPU half is a port**: Controls.cpp and Card.cpp in full, and the colour matrix (between
  the PORT markers in `demo/plugin.js`), and the CPU half of Holofoil.cpp -- SetFloatParameter,
  ProcessOpenGL and ensureTable (between the FRAME markers). Change those and you change the
  port too. Not ported: the clock-unit vote (the page's clock is seconds) and the
  negative-control setters (Hooks stays 0). v0.1.1's un-premultiply and re-premultiply are in
  the spliced foil fragment, so the page has them too.
- **The same table**: 2048 × 129 RGBA32F, linear-filtered, rebuilt only when Groove Depth
  changes. Linear filtering of a float texture needs OES_texture_float_linear; without it the
  page builds the table RGBA16F and says so in its status line. The crosscheck measures that
  fallback too (below).
- **The card is the harness's.** `hftest`'s `buildCard` is ported to GLSL in plugin.js and
  pushed onto the kit's clip list as "Trading card", the default; the fleet's clips follow.
- **No host tempo**: Motion Sync's Beat and Bar run on the plugin's own 120 BPM.
- **The page's own `differences` list says all of this on the page.** Keep it true.

How it was verified, and how to again (it needs this Mac's GPU and Chrome, so verify.sh does
not run it):

- `demo/tools/crosscheck/crosscheck.py [--size 1280x720]` (after verify.sh, or
  `cmake --build build-verify --target hftest`): the harness's card, 60 frames at 60 fps,
  taken from the plugin at Mix 0 (`hftest --film 60 --set Mix=0`), fed to
  `hftest --pipe --bpm 0` and to the page through `window.holofoilDemo.renderCase` (a fresh
  instance on the same clock) in headless Chrome, the last frame compared. It first checks
  that the page's 31 controls are `hftest --list`'s, names, kinds and defaults, in order.
  Fourteen cases: the defaults; holo, reverse and cosmos held at Tilt Y +5°, and holo at
  +10°; full-card sparkle, cracked ice, the square crosshatch, cold foil and etched (the
  README's finishes); Lamp Orbit on the beat over the whole card; a near eye and lamp swinging
  on Dark Ink; the Circle motion through a moved, rounded, feathered window at Mix 0.6; and a
  crosshatch keyed on the clip's alpha at a 220 nm groove, where the mirror turns magenta. A case passes with 99.9% of pixels within one level of 255 and none more than
  four off.
- 2 November 2026, M4 Max, Chrome 156 through ANGLE on Metal, at 640 × 360, 1280 × 720 and
  720 × 1008: every case has every pixel within one level and at least 99.997% identical. The
  two negative controls are caught at every raster: the page one frame late (up to 108 levels
  off) and the card tipped 0.08° further (82% within one level). The RGBA16F table, on the
  defaults and full-card sparkle, is still every pixel within one level (99.79–99.96%
  identical). No other GPU or browser has been compared.
- Deployment: the Worker `holofoil-demo` serves `demo/` on a route in the stoatworks-labs.com
  zone (the zone is at its custom-domain limit), behind a proxied `AAAA 100::` record
  `holofoil-demo`. `cf-run npx wrangler deploy` from the repo root; no workflow deploys it.

## Not done

- **In Resolume on macOS, only through Arena's REST API** (Arena 7.29: loaded, presets listed, recalled and drawn as stills). On Windows, v0.1.0 on software rendering (win-lab); v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none (1 skipped).
- **Six Arena presets, not the whole finish table.** The browser demo's Presets menu is still the page's own, built from the README's finishes.
- **Not modelled:**
  - thin-film iridescence
  - polarisation
  - RCWA efficiency
  - aluminium's reflectance curve
  - orders past 2
  - a room (environment light)
  - emboss or raised foil from the clip's own luminance
  - anti-aliased pattern edges
  - glare and bloom
  - dot-matrix holograms with per-dot artwork
- **Open questions for Allan:**
  - Should a "room" term (a dim, large second lamp) be added, so mirror foils read as metal away from the highlight?
  - Should Pattern Scale default bigger, for 720p and below?
