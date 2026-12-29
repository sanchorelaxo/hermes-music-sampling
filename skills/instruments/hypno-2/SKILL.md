---
name: "hypno-2"
description: "Use when patching or scripting a Hypno 2 (vidOS 2.5.x)."
version: 1.1.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: ["instrument", "video", "synthesizer", "hypno2", "shader", "midi", "cv", "eurorack", "3d"]
    related_skills: ["hypno-2:shader-dev", "hypno2-content-sync"]
---

# Hypno 2

Sleepy Circuits Hypno 2 hardware video synthesizer and re-sampler. Raspberry Pi 5 running vidOS. Two channels of video, 3D models, terrains and 3D text, mixed through a feedback FX stage, with per-parameter modulation and offline rendering.

**Installed release:** vidOS **v2.5.2** (verified 2026-12-29), patch line **2.5**.
**Manufacturer:** [Sleepy Circuits](https://sleepycircuits.com/hypno-2)
**Docs:** <https://docs.sleepycircuits.com/sleepy-docs/home>
**Manual (V2.5 PDF):** linked from <https://docs.sleepycircuits.com/sleepy-docs/hypno-2-manual>
**Patch notes:** <https://docs.sleepycircuits.com/sleepy-docs/hypno-2-firmware>

Everything below describes **2.5.x**. The UI was reorganised in 2.5 (tabs, gear, preset
grid, speed slider); the pre-2.0 layout in older notes and the V0.100 PDF no longer matches.

## When to Use

- Video feedback resampling and fractal effects
- 3D scenes: models, terrains, 3D text, PBR materials, skies
- Real-time shader mixing and effects (GLSL and ISF)
- Audio-reactive visuals (mic, AUX, channel audio)
- Eurorack CV and touch-gesture control of video parameters
- MIDI-driven playback, preset recall, chromatic triggering
- Offline performance capture and high-quality export
- NDI network video routing, capture cards, cameras

## The 2.5 interface

Three tracks: **Channel 1** (left button), **Main** (center), **Channel 2** (right). Each track
has tabs across the top; the open tab is widened and named.

| Track | Tabs, left to right |
|---|---|
| Channel 1 / 2 | **Texture** (clip, still, shader, material), **Model** (3D model, terrain, 3D text), **Transform** (move, turn, scale, crop) |
| Main | **Main** (mixer and FX), **Scene** (camera), **Sky** (sky and sun) |

- **Top left:** settings gear, then the preset-grid button and four preset slots.
- **Top center:** the tabs of the open track, with arrows either side.
- **Top right:** BPM (tap for the Clock page; red when external), frame time and render scale
  underneath, and a shader-error warning icon when a shader on that channel fails.
- **Right side:** record, undo, redo on Main; the speed slider on Channel 1 and 2.
- **Bottom:** play/stop and playback mode bottom left, INIT bottom right, knobs bottom center,
  page dots above the center knob, level meter down the right edge.
- **Edges:** a breathing blue bar means background work (downloads, decoding), green means foreground.

## Quick Reference

| Operation | How |
|---|---|
| **New session / resume** | Startup popup: NEW, or RESTORE STATE |
| **Switch track** | Channel 1 / Main / Channel 2 buttons; press again for the first tab's first page, again for the next tab |
| **Switch tab** | Tap a closed tab; tap the open tab to browse what it holds |
| **Step through files** | Tab arrows (Texture and Transform step files or shaders, Model steps models, Sky steps skies) |
| **Open file browser** | Tap the open tab, or the content shortcut in the browser's top bar |
| **Load a clip, model, terrain, font** | File Browser → select → Load onto Channel 1 or 2 |
| **Load an effect shader** | Loads on Main (anything with an image input); generators load on a channel |
| **Play/stop a channel** | Bottom-left transport, per channel |
| **Playback mode** | Button above the transport, steps through Loop, 1-Shot, Bounce, Next, Previous, Random, Walk, Shuffle |
| **Speed** | Speed slider on the right of Channel 1/2; double tap returns to 1x, haptics on the notches |
| **Record** | Red button on Main; hold it to toggle quantized recording |
| **Export an offline take** | Stop recording → EXPORT NOW, or select the .vperf later → Export |
| **Save preset** | Hold a slot in the preset grid; empty slot saves new, full one overwrites |
| **Load preset** | Tap a slot; drag sideways to scroll, drag a slot onto another to move or swap |
| **Channel preset** | Open Channel 1 or 2 and use the same grid; both channels share the set |
| **Reset a parameter** | Tap the encoder; INIT (bottom right) resets the whole tab after confirmation |
| **Open modulation** | Tap any parameter name label |
| **Colour** | Main, last page: color1 / color2 offsets; tap the label for the H/C/L colour wheel |
| **Fullscreen** | Tap the picture; tap again to return (a short tap, not a drag) |
| **Undo/redo** | Arrows on Main (100 actions) |
| **Firmware update** | Settings gear → the version turns into an Update button when one is available. SSH alternative and pitfalls: [references/firmware.md](mdc:references/firmware.md) |
| **Desktop mode** | Settings → "Go to Desktop"; the VIDOS shortcut returns |

## What changed since the 2.1-era notes

The vendor's own 2.5 headline list: 3D model support, skybox with factory skies, terrain
generator with factory terrains, PBR materials, 3D titler with fonts, offline recording and
rendering, timecode/MTC, higher resolution output with render scaling and an auto optimizer,
polar repetitions for models, touchscreen gestures bound per channel through the mod pages,
colour wheels, combined DJ-style lumakeys, channel tabs, speed sliders and touch scrolling
everywhere.

Grouped by what you actually do with them:

**3D systems.** Model tab (repeat, polar repeat, mirror, twist, bend, taper, wave, inflate,
quantize, rim glow), terrains with water, seasons and fog, 3D text from any font, PBR materials,
and skies with a real star map, a moving sun and photo panoramas.

**Touch gestures.** The picture itself drives parameters: drag, drag up/down, pan, pinch, rotate.
Six gesture badges on every modulation page, each with gain and smoothing, bound per channel,
with sensible defaults per source (Model view turns the model, Scene flies the camera).

**Offline rendering.** Record a performance as a small `.vperf` file, then export at up to 1080p,
20/30/60 fps, three quality levels, SMOOTH or FAITHFUL timing, optional supersampling. Live
recording still writes a `.mov` straight into `VIDOS-Resources/Recordings`.

**Timecode.** Follow or send MTC, or MIDI clock with Song Position, with a frame-rate setting
(24, 25, 29.97 DF, 30) and a start time.

**Mixing.** Colour wheels with hue/chroma/lightness offsets per channel, DJ-style lumakeys
(CC 9-11), combined key on the feedback path, and a touch crossfader with live previews.

**Interface.** Tabs per track, preset grid with pictures, speed sliders, per-tab INIT, render
scale auto-optimizer, and touch scrolling in every list.

Two of those commonly get credited to 2.5 but landed in **2.0**: video files play directly with no
decode step (MP4, MOV, WebM, MKV, AVI), and shaders are classified in the background. Also from
2.0: better ISF (multi-pass, audio inputs, declared defaults), image inputs bound to a shader,
undo of shader swaps, Sleepy Cloud progress in the top bar, System Link shared shader time and
per-knob mod pages, Samba popup, BLE and OSC device support.

## MIDI summary

| MIDI channel | Controls |
|---|---|
| 1, 2, 3 | Channel 1: Texture, Model, Transform |
| 4 | Channel 1 sound (audio files) |
| 5, 6, 7 | Channel 2: Texture, Model, Transform |
| 8 | Channel 2 sound (audio files) |
| 14 | Sky |
| 15 | Scene |
| 16 | Main (mixer, FX, colour) |

Main: CC 0-2 mixer, 3-5 feedback position, 6-8 feedback rotate and key, 9-11 DJ keys,
59-61 color1 hue/chroma/lightness, 63-65 color2. Modulation is base CC + 66.
Any parameter can be remapped to any CC from its modulation page.

Chromatic video playback follows MIDI notes on **channel 2** (Channel 1) and **channel 6**
(Channel 2); middle C is normal speed, each semitone is 2^(1/12).

Preset notes: channels 9-16 recall main presets, channels 1/3/4 recall channel presets into
Channel 1 and 5/7/8 into Channel 2; short press loads, 3-second hold saves.

Full tables per tab: [references/midi-cc.md](mdc:references/midi-cc.md)

## Specs Summary

- **Processor:** Raspberry Pi 5 (active cooler), 250 GB M.2 SSD
- **Display:** 800x480 capacitive touchscreen, also the gesture surface
- **Video I/O:** 2x micro HDMI out (1080p, one active), USB UVC in, NDI
- **Audio I/O:** built-in mic, AUX 3.5 mm, HDMI, USB, NDI
- **CV:** 4x 0-5 V unipolar Eurorack inputs
- **Clock:** 2x trigger inputs (64 ppqn)
- **USB:** 3x USB-A (drives, MIDI, cameras, capture cards)
- **Networking:** Ethernet, Wi-Fi, Bluetooth (BLE MIDI central and peripheral)

Details, desktop mode key map, settings pages: [references/hardware.md](mdc:references/hardware.md)

## Mezzz Wireless Controller

Handheld BLE MIDI controller, 8 haptic encoders, IMU, USB serial to vidOS. Since firmware
**2.6.0** the IMU drives per-encoder CC on all three axes, and **2.9** fixes the Hypno 2 2.5
sync and disables the center-button random while connected to a Hypno 2. Units ship with
**2.0** and Sleepy's current build is **2.9**; the image bundled inside the vidOS package is
older (2.8.0) and misbehaves on 8 MB units. Combos, flashing and rollback:
[references/mezzz-controller.md](mdc:references/mezzz-controller.md) and
[references/firmware.md](mdc:references/firmware.md).

## Firmware Internals (reverse-engineered)

The Mezzz is an ESP32-S3 with an 8 MB GD flash on production units (the Feather ESP32-S3 TFT
revA has 4 MB), running Arduino-ESP32 on ESP-IDF v4.4.5 with NimBLE. Sleepy calls it "H2ctl".
It advertises as `Mezzz`, exposes a custom 128-bit GATT (no standard BLE-MIDI), and talks to
vidOS over USB serial (`/dev/ttyACM0`). Factory calibration lives in NVS (`cal_data`, `cal_mac`,
`cal_version`) and the vendor's 0x0 flash image blanks it, which wipes the BLE MAC unless the
block is spliced back.

## Modulation Sources

Per parameter: **internal LFO** (15 shapes including Chaos and Pend), **audio input** (mic or
AUX with gain, smoothing and three bands), **CV 1-4**, **MIDI CC** (remappable, saved with
presets), **clock/BPM** (source, division, re-trigger) and **audio track** (a channel's own
sound). Plus the six **touch gestures**. Detail: [references/modulation.md](mdc:references/modulation.md)

## Factory Content

**FX shaders (Main):** `fx_feedback.frag` (default) and the other feedback variants, all on CC 0-8.
**Generators (channels):** `sin`, `tan`, `poly`, `circle`, `noise`, `sampler`.
**3D:** stock terrains (Alpine, Desert Dunes, Mars, Moon, Red Canyon, Synthwave Grid, Tropical
Islands, Tundra, Volcanic, Winter Range, and more), drawn and photo skies, PBR material groups
(Rock, Sand, Snow), ten bundled fonts.
**Custom:** `.frag` GLSL with a live editor, and ISF `.fs`/`.isf` mapped onto knobs. Reference:
[references/shaders.md](mdc:references/shaders.md)

## Patch Recipes

Feedback, crossfade, audio-reactive, CV, chromatic, LFO, camera feedback, preset performance,
shader switching, NDI, clock sync, desktop shader dev, plus 2.5 offline render and 3D scene
recipes: [references/patch-recipes.md](mdc:references/patch-recipes.md)

## Resources

- Docs home: <https://docs.sleepycircuits.com/sleepy-docs/home>
- Manual: <https://docs.sleepycircuits.com/sleepy-docs/hypno-2-manual>
- FAQ and troubleshooting: `.../hypno-2-faq`, `.../hypno-2-troubleshooting`
- Releases (no login): <https://code.sleepycircuits.com/api/v1/repos/sleepycircuits/hypno2-releases/releases?limit=4>
- Forum: <https://forum.sleepycircuits.com/>
- Shader dev guides: [shader-dev/techniques/](shader-dev/techniques/)
- Shader templates: [shader-dev/templates/](shader-dev/templates/)
- Content sync over SSH: skill `hypno2-content-sync`
