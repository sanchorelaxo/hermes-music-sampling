# Hypno 2 - MIDI CC & Note Reference (vidOS 2.5.x)

Source: Sleepy Circuits manual V2.5, https://docs.sleepycircuits.com/sleepy-docs/hypno-2-manual
Verified against a unit on vidOS v2.5.2, 2026-12-29.

Every CC below is a **default**. Any parameter can be remapped to any CC (0-127) from its
modulation page: tap the parameter name, select the MIDI CC badge, turn the right encoder to
set **cc#**. Mappings save with presets.

## Channel routing

| MIDI channel | Controls |
|---|---|
| 1 | Channel 1 - Texture tab |
| 2 | Channel 1 - Model tab |
| 3 | Channel 1 - Transform tab |
| 4 | Channel 1 - sound (audio files) |
| 5 | Channel 2 - Texture tab |
| 6 | Channel 2 - Model tab |
| 7 | Channel 2 - Transform tab |
| 8 | Channel 2 - sound (audio files) |
| 14 | Sky tab |
| 15 | Scene tab (camera) |
| 16 | Main tab (mixer, FX, colour) |

A clip's loop and framerate stay on its Texture channel (1 or 5). Modulation is
**base CC + 66**, so base CC 0 has modulation on 66, base 12 on 78, up to 127.

## Channel 1 / 2: Texture tab, clips and stills (MIDI 1 / 5)

| CCs | Left | Center | Right |
|---|---|---|---|
| 0-2 | x offset | frequency (zoom) | y offset |
| 3-5 | x crop min | rotation | x crop max |
| 6-8 | y crop min | polarization | y crop max |
| 9-11 | crop shape (rect, ellipse, circle) | crop softness | --- |
| 12-14 | mirror amt | mirror rot | --- |
| 15-17 | x stretch | --- | y stretch |
| 57-59 (clips only) | loop in | framerate | loop out |
| 60-62 | --- | cross mod (other channel) | fb mod amt |

**framerate** is the speed slider: 0 is normal, -1 stops, below -1 reverses. It reads
**pitch** when the clock source is not OFF and the clip has sound. **loop out** 0 = end of clip.
CC 57-59 are also the loop in, speed and loop out handles you can drag on the seek bar.

## Channel 1 / 2: Texture tab, generators (MIDI 1 / 5)

| CCs | Left | Center | Right |
|---|---|---|---|
| 0-2 | x offset | frequency (animation) | y offset |
| 3-5 | fold axis | rotation | fold shape |
| 6-8 | x stretch | polarization | y stretch |
| 12-14 | mirror amt | mirror rot | --- |
| 60-62 | --- | cross mod | fb mod amt |

Shape swaps: **poly** CC 3 x size, CC 5 y size, CC 10 num sides. **circle** CC 3 x crop,
CC 5 y crop. **fbm** CC 3 x stretch, CC 5 y stretch, CC 10 octaves.

## Materials (PBR) worn on a channel

Adds to the Texture tab above: CC 18-20 bumps, roughness, occlusion; CC 21 metallic.

## Channel 1 / 2: Model tab (MIDI 2 / 6)

| CCs | Left | Center | Right |
|---|---|---|---|
| 0-2 | repeat x | repeat y | repeat z |
| 3-5 | repeat gap | repeat rot | repeat scl |
| 9-11 | rpt offset | round | glitch |
| 12-14 | mirror x | mirror y | mirror z |
| 15-17 | mir rot x | mir rot y | mir rot z |
| 18-20 | twist | bend | taper |
| 21-23 | wave amt | wave freq | wave speed |
| 24-26 | wave stag | inflate | quantize |
| 27-29 | depth tpr (3D Text) | back scale (3D Text) | rim glow |
| 42-44 | polar y | polar x | polar z |
| 60-62 | --- | cross mod | fb mod amt |

3D Text adds: CC 6-8 plate, plate pad, plate round; CC 45 plate colour; CC 49 align.

## Channel 1 / 2: Transform tab (MIDI 3 / 7)

| CCs | Left | Center | Right |
|---|---|---|---|
| 0-2 | move x | move z | move y |
| 3-5 | turn x | turn z | turn y |
| 6-8 | scale x | scale z | scale y |
| 12-14 | slant x | slant z | slant y |
| 15-17 | x crop mn | z crop mn | y crop mn |
| 18-20 | x crop mx | z crop mx | y crop mx |

x across, y up, z depth. The padlock above the scale knobs is on by default and ties the
three axes together.

## Terrain on the Model tab (MIDI 2 / 6)

| CCs | Left | Center | Right |
|---|---|---|---|
| 0-2 | Height | Scale | Ridge |
| 3-5 | Roughness | Warp | Erosion |
| 6-8 | Sea level | Season | Fog |
| 9-11 | Snow line | Moisture | --- |
| 12-14 | Billow | Terrace | Valleys |
| 15-17 | Seed | World | Loop length |
| 19-21 | Water tint | Wireframe | Waves |

## Main tab (MIDI 16)

| Page | CCs | Left | Center | Right |
|---|---|---|---|---|
| 1 Mixer | 0-2 | ch1 gain | feedback | ch2 gain |
| 2 Feedback position | 3-5 | fb x | fb zoom | fb y |
| 3 Feedback rotate/key | 6-8 | fb rotate | fb key | --- |
| 4 DJ Key | 9-11 | dj key 1 | --- | dj key 2 |
| Last, Colour | 59-61 | color1 hue/chroma/lightness | --- | color2 (63-65) |

Gains run -1 to 1: 1 full, 0 out of the mix, negative subtracts that channel from the other.
**dj key 1/2** are brightness keys per channel, **fb key** keys the picture feeding back.
Colour offsets are hue/chroma/lightness on top of the channel's own colours; H, C and L
modulation badges have their own CCs above 66.

## Scene tab (MIDI 15)

| CCs | Left | Center | Right |
|---|---|---|---|
| 0-2 | fly x | fly y | fly z |
| 3-5 | cam rot x | cam rot y | cam rot z |
| 6 | cam lens | --- | --- |

## Sky tab (MIDI 14)

| CCs | Left | Center | Right |
|---|---|---|---|
| 0-4 | sky mix | sun time | sun color |
| 5-7 | sun gain | sun rot | clouds |
| 8-9 | cloud spd | haze | --- |
| 10-12 | stars | sky hue | sky bright |

## Audio files on a channel (MIDI 4 / 8)

Loop in, speed and loop out on CC 57-59, same as a clip: the sound follows its channel.

## ISF shaders

Knobs are built from the shader's own INPUTS and take CCs **in declaration order, starting at
CC 1** (CC 0 stays blank), three knobs per page, up to CC 62 on a channel. A colour takes 4
CCs, a point 2. So page 1 reads: ---, input 1, input 2.

## Notes: chromatic video playback (MIDI channels 2 and 6)

Turns a keyboard into a video instrument. Note-on retriggers from the loop in point.

- Middle C (60) = 1.0x
- Each semitone = 2^(1/12) = 1.05946x
- 72 = double speed, 48 = half speed, usable about 4 octaves either way
- Holding a key does not retrigger; each new key press does

## Notes: preset recall and save (any channel 1-16 by group)

| MIDI channels | Preset set |
|---|---|
| 9-16 | Main presets |
| 1, 3, 4 | Channel presets, into Channel 1 |
| 5, 7, 8 | Channel presets, into Channel 2 |

Note number = preset slot 0-127. Short press loads, hold 3 s saves. While a channel runs an
audio shader, notes on its first MIDI channel (1 or 5) go to the shader instead.

## Transport, clock, timecode

- Start / stop / continue follow the transport; the record button can be set to quantize to the bar.
- Clock source (tap BPM, or CC on the Clock page): **OFF, INT, EXT (MIDI clock), CLK (analog jack), LNK (System Link)**.
- MTC: follow or send, with frame rate 24, 25, 29.97 DF or 30, and a start time. MIDI Clock with Song Position also works; the timecode label shows "Clock" or "MTC" plus "stopped" when the other device stops.
- BLE MIDI works as central or peripheral; per-device In/Out and sync toggles live in Settings > MIDI.

## Common pitfalls

- **Wrong MIDI channel is the usual cause of "nothing responds."** Texture, Model and Transform are three different channels (1/2/3 and 5/6/7), not one.
- CC 9-11 on Main is **DJ Key**, not a third mixer page. Crop shape moved to CC 9-11 on a channel.
- Colour modulation is hue/chroma/lightness now, not red/green/blue. Old presets that moved RGB move H/C/L.
- Modulation at base+66 collides if a shader takes many inputs: remap before assuming.
- A video must be **loaded** before CC 57-59 do anything, and CC 57-59 are absent on generators.
