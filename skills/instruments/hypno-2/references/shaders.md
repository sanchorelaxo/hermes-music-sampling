# Hypno 2 - Factory Shader Library Reference (vidOS 2.5.x)

The Hypno 2 ships with a foundational factory library. The core shapes and the FX feedback
family from Hypno 1 are all present, plus 2.5 additions. Shaders are loaded from the file
browser, and **where they land is decided by what they declare**, not by the folder you opened:

- a shader that makes its own image loads on **Channel 1 or 2**
- an effect, one that takes a picture in, loads on **Main**, where it sees the mixed output of
  both channels

Touching an effect while a channel is selected still loads it on Main and says so. Main refuses
a shader that reads no image, since it would cover both channels.

## FX Shaders (Main Track / Mixer)

Loaded on the Main track. The default is `fx_feedback.frag`. All FX shaders share the same CC mapping (CC 0–8, see MIDI CC reference).

| Shader File | Name | Description |
|-------------|------|-------------|
| `fx_feedback.frag` | Basic Feedback | Classic camera-pointed-at-screen feedback. Supports zoom, X/Y offset, rotation, and luma keying. |
| `fx_hsv_feedback.frag` | HSV Feedback | Hue-shifts the feedback frame on each iteration. Same offset/zoom/rotate controls. |
| `fx_hyperdigital_feedback.frag` | Hyperdigital Feedback | Feedback path divides back into itself (fractal division). Very sensitive — can cause flashing at high gain. Use low feedback. |
| `fx_invert_feedback.frag` | Invert Feedback | Inverts the feedback frame, creating pastel-like color shifts. Same offset/zoom/rotate controls. |
| `fx_lumakey_feedback.frag` | Luma Key Feedback | Feeds back only the surviving foreground edges after keying. Good for cutout effects on complex sources. |

## Generative Shape Shaders (Track A / Track B)

Loaded on Channels 1 and 2. These are 2D oscillator shapes that generate video from mathematical functions. They follow the CC 0–61 parameter grid.

| Shader File | Name | Description |
|-------------|------|-------------|
| `sin.frag` | Sine Wave Oscillator | Classic sine wave shape with scroll, rotation, polarization, aspect controls |
| `tan.frag` | Tangent Oscillator | Tangent wave shape — sharper transitions |
| `poly.frag` | Polygon | N-sided polygon shape with fractal/self-modulation |
| `circle.frag` | Circle / Oval | Circular oscillator with aspect ratio stretch |
| `noise.frag` | Fractal Noise | Perlin/simplex noise field generator |
| `sampler.frag` | Sampler | Video/image sampler for loaded media. **CCs 0–2 reserved** for loop in, framerate, loop out. Shader params start at CC 3. |

## Custom Shaders (2.5)

- `.frag` files must be valid GLSL fragment shaders; the built-in editor has syntax highlighting,
  live compile and the error log inline
- Uniform names become parameter labels (underscores become spaces)
- Custom shaders respect the mod CC offset rule (mod CC = base CC + 66)
- Shaders are classified in the background, so a large folder does not stall the UI
- **ISF** (`.fs`, `.isf`) builds its knobs from the shader's own INPUTS and takes CCs in
  declaration order from CC 1 (CC 0 stays blank); a colour takes 4 CCs, a point 2. It does not
  inherit the factory x offset, crop or mirror set unless it declares them

## Failed shaders

A shader that does not compile gets a red warning icon in the file list and its name goes grey,
and that state is remembered between visits. The left/right arrows skip it. The channel title
turns red and a warning icon replaces the BPM readout at the top right; tap it to read the shader
log. You can still load it from the browser to try again; the warning clears itself once it
compiles or you edit it.

> **Shader development skill:** See [shader-dev/SKILL.md](shader-dev/SKILL.md) for GLSL
> techniques, Hypno 2 constraints and ready-to-run `.frag` templates. Covers noise generators,
> SDF shapes, domain warping, Voronoi, edge detection, blend modes, time animation and
> audio-reactive patterns, tuned for the Pi 5 GPU.