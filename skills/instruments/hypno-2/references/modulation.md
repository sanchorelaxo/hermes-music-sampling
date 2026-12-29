# Hypno 2 - Modulation Sources (vidOS 2.5.x)

Tap a parameter's name label to open its modulation page. Every page has the same layout: the
knobs of the parameter at the top, then source badges down the left, then the touch gestures.
Several sources can drive the same parameter at once; each has its own gain.

Source badges, in order: internal LFO, audio input (the ear), CV 1-4, MIDI CC, clock/BPM,
audio track per channel (Ch 1, Ch 2), then the six gesture badges. Tap a badge to pick it,
then turn the left encoder for **gain** and the center for **smooth**.

## Internal LFO

| Knob | Encoder | Description |
|------|---------|-------------|
| gain | Left | Depth, bipolar; 0 is off, negative reverses |
| func | Center | Waveform |
| freq | Right | Speed |

15 waveforms: **Inf, Ramp, Tri, Sin, Cos, Tan, Rnd, Pulse, Exp, Log, StpRnd, Bounce, Chaos,
Heart, Pend.**

## Audio Input (the ear)

| Page | Controls |
|------|----------|
| Page 1 | gain (-1 to +1), smooth (0 to 1), src (auto, mic, aux) |
| Page 2 | LOW, MID, HIGH band gains |

Auto means the aux jack when a cable is in, the built-in mic when it is not.

## Audio Track (Ch 1 / Ch 2 badge)

Uses the audio of whatever that channel has loaded. Page 1 gain and smooth, page 2 LOW/MID/HIGH.
Two channel badges, each labelled with that channel's BPM, so visuals can follow the soundtrack
of the clip that is playing.

## CV Input (4 jacks)

| Control | Description |
|---------|-------------|
| gain | Modulation depth from the selected CV jack |
| smooth | Input smoothing (noise/jitter) |
| CV 1-4 | Select by tapping the badge; 0-5 V unipolar Eurorack |

## MIDI CC

| Control | Description |
|---------|-------------|
| gain | Modulation depth (bipolar) |
| smooth | Input smoothing (0-1) |
| cc# | Remap to any CC 0-127, independent of the default; saved with presets |

## Clock / BPM Sync

| Control | Description |
|---------|-------------|
| source | OFF, INT, EXT (MIDI clock), CLK (analog trigger), LNK (System Link) |
| division | 1/32, 1/16, 1/8, 1/4, 1/2, 1/1, 2x, 4x, 8x, 16x |
| re-trig | ON/OFF, resets LFO phase on each pulse |

The global source is set on the Clock page (tap the BPM readout in the top right). **LNK** is
System Link, where several Hypno units share one tempo. Per channel, SYNC matches the master
tempo at 1x, half or double, and MODE picks VARISPEED (pitch follows speed) or STRETCH (pitch held).

## Gesture badges (new in 2.5)

Touch the picture and it moves parameters. Six gestures, each with gain and smooth, to the right
of the audio track badges:

| Badge | Gesture | Badge | Gesture |
|---|---|---|---|
| Drag | drag across the picture | Pan | sweep across the picture |
| Drag up/down | drag vertically | Pan up/down | sweep vertically |
| Pinch | two-finger pinch | Rotate | two-finger twist |

Each badge shows how far its gesture has moved the parameter, and gain can be negative to
reverse it. Gestures act on whatever is on screen.

**Defaults per source (manual):**
- Channel / Model view: drag turns y then x, pinch moves z, pan moves x/y, rotate turns z
- Scene / Fly: drag looks around, pinch flies forward and back, pan slides, rotate rolls
- Effect shaders on Main have **no** default gestures; assign them yourself

Press the left encoder on a parameter to clear its gesture. Gestures can also be assigned from
Settings > System > Assignment Popup.

**In practice:** gestures are the fastest way to make a patch feel alive without MIDI, but two
fingers on a small screen are imprecise. Set the gain, then use smooth to hide the jitter. On a
busy patch, prefer one gesture per parameter instead of stacking all six.

## Reset and automation

| Action | How |
|--------|-----|
| Reset one parameter | Tap its encoder |
| Reset a single modulation source | Select the badge, press the left encoder |
| Reset the whole tab | INIT, bottom right, then confirm |
| Undo | Undo arrow on Main, 100 actions deep |
| Record moves | Record on Main captures modulation, gesture and MIDI moves into the .vperf |
