---
name: "spotykach"
description: "Use when working with the Synthux Spotykach — a screenless dual-deck looper/sampler with Reel (tape), Slice (clocked sampler) and Drift (granular) modes, per-deck trigger sequencer, grit/flux effects, Eurorack-compatible CV/Gate I/O, MIDI, and SD-card tape storage."
version: 1.5.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: ["instrument", "looper", "sampler", "granular", "synthux", "eurorack", "cv", "midi", "sd-card", "firmware", "dfu", "sk-engines"]
    related_skills: ["spotykach-engine-authoring"]
---

# Synthux Spotykach — Looping Playground

**Manufacturer:** [Synthux](https://synthux.academy) (Roey Tsemah & Vlad Litvinenko)  \
**Manual:** https://bleeptools.github.io/spotykach-manual/ (interactive — browse by control, by mode, or by concept)

Spotykach is a screenless, dual-deck looper built for hands-on sound exploration. Two recording decks (A and B), each with its own transport, effects, and trigger sequencer. The word "spotykach" is Ukrainian for "something that makes one stumble."

## Hardware

| Spec | Value |
|------|-------|
| Decks | 2 (A and B), independent loopers |
| Deck modes | Reel (tape), Slice (clocked sampler), Drift (granular) |
| Max loop | 42 seconds per deck |
| Audio in | 2× mono (up to ~10Vpp / −5V to +5V), shunt-protected |
| Audio out | 2× mono + stereo headphones (TRS only) |
| CV/Gate in | Eurorack-compatible (tolerates full Eurorack range) |
| CV/Gate out | 0 to +5V |
| MIDI | TRS Type A In/Out + USB |
| Power | USB-C (5V 1A) and/or 15V 1A center-positive barrel (5.5mm/2.5mm) |
| Storage | microSD (up to 32GB FAT32 tested) |

**Power notes:**
- USB-C **and** 15V barrel can be powered at the same time (safe).
- Powering via a *computer's* USB port can cause a high-pitched ground-loop whine — use a standalone USB adapter instead.
- There is **no on/off switch** (a hardware switch would require a PCB redesign).

**Reset button (back):** short press = reboot · long press = firmware-update mode.

**⚠️ Headphones out is stereo TRS only — do not use a TS mono cable.**

**Audio inputs are two mono (TS) jacks**, not stereo TRS. The marketing phrase "2 recording decks (both stereo)" refers to the *pair* of inputs together, not to TRS jacks — no TRS cable is required.

**Not yet implemented (planned for future firmware):** the two Gate **Out** jacks and the Spotykach logo pad. There is also no dedicated "clear buffer" function — powering off and on clears the buffers.

## When to Use

- Recording and looping audio with hands-on, no-menu interaction
- Tape-style speed/pitch manipulation (Reel), clocked time-stretch (Slice), or granular textures (Drift)
- Resampling one deck into the other for layered builds
- Step-triggering deck playback with the per-deck trigger sequencer
- Using Spotykach as a real-time distortion / delay / stutter effect (effects process live input too)
- Integrating with Eurorack via CV/Gate, or as a 4PPQN↔24PPQN clock converter

## When NOT to Use

- **Writing or debugging sk-engines firmware** (the `IEngine` contract, C++/Faust/gen~ builds,
  SDRAM arena): use the sibling skill **`spotykach-engine-authoring`**.
- **A unit that never appears on USB**: work the ordered device-not-detected triage in
  [references/firmware.md](mdc:references/firmware.md#device-not-detected-no-dfu-target) before
  reflashing or suspecting a binary. It is almost never a brick.
- **Loops longer than 42 s per deck, or USB audio**: neither exists on this hardware. USB is
  MIDI and power (plus file transfer on v1.4.0+), not an audio interface. Longer material has
  to be split across slots or the two decks.

## Deck Modes

Each deck can be in one of three modes (color shown on the deck's LED ring):

| Mode | Color | Character |
|------|-------|-----------|
| **Reel** | Yellow/Amber | Monophonic tape — speed and pitch are linked |
| **Slice** | Blue | Clocked sampler/looper — pitch independent of speed (time-stretch/pitch-shift). Polyphonic by default (3 voices/deck); mono/poly via **alt+size** |
| **Drift** | Purple | Granular generator — multiple grains stretch micro-movements into texture |

## Mixing and routing

Routing depends on the **routing switch** (set physically, never auto-detected from the cable) and on which inputs are connected. Three positions:

- **Left** — two independent mono decks. Each deck outputs to its same-named jack; the a/b fader is only an output volume control (no mixing happens).
- **Center** — stereo / a single source feeding both decks. Input **a** is the left channel, **b** the right. Both decks' outputs are mixed — left to out a, right to out b — balanced by the a/b fader (and its dedicated CV input).
- **Right** — **Generative Stereo** mode: same as Center, plus automatic per-deck panning (below).

**Input mirroring:** input **a** is wired so that if a cable is plugged into *only* a, its signal is mirrored to input **b** internally — both decks get the same signal. Plug separate sources into a and b to give each deck its own input.

**Output trim pots:** a trim pot under each output jack attenuates or amplifies that output. Feed line level and use the trim pots to bring it up to Eurorack level.

### Generative stereo panning

With the routing switch all the way right, each deck's output is auto-panned, shaped differently per mode. Pan speed is set with `tap + cycle b`, amount with `tap + glow b`:

- **Reel** — glides continuously left ↔ right.
- **Slice** — jumps left / right at a varying interval and amount.
- **Drift** — every grain gets an independent random pan, widening the texture.

## Concepts

Cross-cutting ideas the manual presents as their own facet; each is covered inline where it applies:

| Concept | Where |
|---------|-------|
| Visual catch-up (knob hijacking) | Deck Controls |
| Alt secondary functions | Deck Controls |
| Key Beat & launch quantization | Clock, Tempo, Metronome |
| Polyphony & voice stealing (Slice) | Deck Modes, Playback |
| Overdubbing & feedback | Recording |
| Deck-to-deck resampling | Recording |
| Generative stereo panning | Mixing and routing |
| External clock | External clock |

## Playback & Triggering

- Tap **play** or **reverse** to toggle loop playback in that direction. Tapping the active pad stops; tapping the opposite pad switches direction.
- Un-selecting **reverse** does not fall back to play — it stops playback (a live-performance UX question the creator is still considering).
- **trig** pad = one-shot pass. Behavior by mode:
  - **Reel:** re-triggers playback from the start.
  - **Slice mono** (alt+size full CCW): re-triggers. **Slice poly** (alt+size full CW): triggers up to 3 voices (voice stealing).
  - **Drift:** if **envelope** is full CCW (suspended), trig is ignored — start/stop only via play/reverse. If envelope is above CCW, trig re-triggers the envelope.

## Recording

- **Arm:** tap **alt + play** (play LED blinks red).
- **Reel / Drift:** recording starts automatically when input crosses −40dB; tap **play** to stop and immediately begin loop playback. Ensure input levels are high enough for the detector.
- **Slice:** recording is quantized — starts on the next Key Beat after arming, stops on the next Key Beat after tapping play/reverse.
- **Overdub:** while a deck is playing, tap **alt + play**; control feedback (loop decay) with **alt + mix**. During overdub the record head stays on a fixed loop (unaffected by pos/size/speed knobs); the playhead stays interactive and changes are non-destructive.
- **Looper-pedal setup:** pitch/speed to 1× (center), pos + envelope to zero, size to maximum.
- **Deck-to-deck resampling:** tap **alt + reverse** (records the other deck's output). A↔B simultaneously is possible.

## Deck Controls

Most knobs are multifunction; a **visual catch-up** system prevents jumps — a red LED-ring segment shows when the physical knob position differs from the stored value. Turn until the red segment disappears to take control.

| Knob | Reel | Slice | Drift | Alt function |
|------|------|-------|-------|--------------|
| **Pitch/Speed** | Speed+pitch (CW=faster) | Pitch only (pitch shift) | Like Reel (subtler) | Quantized pitch: −2oct, −1oct, −5th, 0, +5th, +1oct, +2oct |
| **Position** | Loop start | Loop start (quantized to 1/8 of record-time tempo) | Middle of the grain cloud (grains weighted to center) | — |
| **Size** | Loop length (exponential) | Loop length (rounded to 16ths, linear) | Grain spread (linear) | Grain size |
| **Envelope** | off→fade-out→fade-in/out→fade-in | off→fade-out→fade-in/out→fade-in | 0 = suspended (trig ignored) | Envelope length |
| **Mix** | Input↔buffer balance | Input↔buffer balance | Input↔buffer balance | Overdub feedback |

**Position/size CV switch:** Up = CV controls position · Down = CV controls size · Center = CV controls both.

## Modulation Sources

Two internal sources (A and B), patchable via output jacks. Each has two LFO waveforms + an envelope follower.

| Source | LFO waveforms |
|--------|---------------|
| A | Sample & Hold, Square |
| B | Sine, Sawtooth |

- **cycle** knob = LFO frequency; **alt + cycle** = clock-synced (1/32, 1/16, 1/8, 1/4, 1/2, 1, 2, 3, 4 bars).
- **glow** knob = attenuator.
- **Envelope follower:** listens to the same-named deck's output *after* the mix knob. **cycle** controls attack/release, **glow** compensates quiet sources.
- **Follower↔LFO switch can jump:** the follower's output tracks input volume, so toggling between follower and LFO can cause a sudden jump in modulation amount.

**CV inputs:** position/size · gate in (like trig) · mix · v·oct (pitch/speed) · a/b fader.

## Effects

Effects sit on the **grit** and **flux** pads and process **both** live input and recorded audio (usable as real-time FX without recording).

- **Hold** an effect pad = effect active while held. **alt + effect** = latch toggle. **Hold pad + tap "tap" button** = switch effect type (ring color changes).
- While holding, the deck ring glows in the effect color; adjust params with **pitch / mix / pos** knobs.

| Pad | Effects |
|-----|---------|
| **Grit** (texture) | Distortion (yellow, analog saturation), Bit crusher (orange, digital) |
| **Flux** (time) | Tape delay (pink) |

- Grit: **pitch** = intensity (L soft → R harsh), **mix** = effect mix.
- Flux (tape delay): **pitch** = tape speed, **mix** = delay mix, **pos** = feedback.

## Trigger Sequencer

Each deck has a 1/16th-resolution trigger sequencer (works in all three modes; sequence shared across modes). When a sequence is recorded, playback starts on the next Key Beat in all modes.

- **Record:** tap **alt + trig** (alt LED blinks white to the clock). Starts on the Key Beat (or on the first trig tap if pre-count is sub-quarter and the ring glows). Tap **trig** to the rhythm; tap **alt** or **play** to stop.
- **Delete:** hold **alt + sequence pad** for 2s (play LED blinks quickly).

## Clock, Tempo, Metronome

The clock (always running once powered) drives Slice-mode playback/recording and the sequencer.

- **Tempo** (internal clock only, 20–250 BPM): tap **tap** button · or hold **tap** + turn **cycle A** · or (Slice, sample loaded) hold **tap** + turn the deck's **size** knob — ring shows dots, one per quarter note (each 4th dot white); pick e.g. 8 dots for a 2-bar loop.
- **Key Beat / launch quantization:** hold **tap** + turn **mix A**. 1 white dot = every quarter (default); white + colored dots = longer interval (1 white + 3 color = every 4/4 bar); fully CCW = 1/16th subdivision (no Key Beat).
- **Metronome volume:** hold **tap** + turn **glow A**.

**Slice loop length rounds down.** In Slice mode loop size is a whole count of 1/16th notes at the tempo set when the sample was recorded/loaded, and rounds *down* (to avoid trailing silence) — so a loop's tail can be cut off when switching from Reel to Slice. To play the full loop in tempo sync, set the length with `tap + size` (Tempo, above).

### External clock

Expects **4PPQN** at the TS (clock) input, **24PPQN** on MIDI. Cycle sources with **tap + alt** repeatedly — clock LED color: green = internal · pink = TRS · turquoise = MIDI.

- **Reset clock:** hold **tap** + tap **trig A** (aligns internal/external beats).
- Spotykach can convert 4PPQN Eurorack clock ↔ 24PPQN MIDI clock.

## MIDI

Sends and receives MIDI over USB and TRS. Syncs to 24PPQN MIDI Clock and sends clock continuously. Deck A = channel 1, Deck B = channel 2 (configurable). Notes are relative to C4 (60) — tune samples to C for in-tune playback.

Full CC implementation chart: [references/midi-cc.md](mdc:references/midi-cc.md)

## SD Card

Tape-based storage (6 tapes × 6 tracks = 36 slots), 32-bit float 48kHz stereo WAV. Files live under the `SK` folder; tapes are B/G/P/R/T/Y (blue/green/pink/red/turquoise/yellow).

Storage is **shared between decks**: a tape is a folder, not a deck. Deck A and deck B load
from the same 36 slots, and each deck remembers its own tape+slot pair in `SK/MEM` for
pre-load at power-on.

Full navigation, import, pre-loading and config.txt reference: [references/sd-card.md](mdc:references/sd-card.md)

## USB file transfer (v1.4.0+)

USB beats the card reader: no unmount dance, no "insert before power-on" — the card stays in the unit. The unit enumerates as USB MIDI by default and only enters CDC ACM transfer mode (`/dev/ttyACM*`) after the `enter_transfer_mode` SysEx handshake; VID/PID `0483:5740` is present in both modes, so detect presence by scanning for that ID, never by gating on a serial node.

Check readiness before downloading or cutting: `python3 tools/sample_tool.py --status --json`.

The three things that cost time — transfer mode is transient (times out in under a minute), open the link last and write in one uninterrupted stretch, and a drop is retried once and only if no byte reached the tape — plus the frame format, command table, retry logic, udev rule and failure signatures: [references/usb-transfer.md](mdc:references/usb-transfer.md).

## Installing a sample onto a tape

Storage is one 36-slot chain (B G P R T Y, six slots each, files always `1.WAV`..`6.WAV`), not six independent tapes. Placement has exactly two modes, picked by the user — **bump** (default: new sample takes slot 1, everything behind shifts one place, a file only falls off the end when `Y/6` is full and it is archived, never deleted) and **append** (first free slot, nothing moves; a full chain is an error). Deck A/B is a reload shortcut, not a storage location — decks cannot auto-load from tapes. Full chain model, archive rules and the on-wire (0-based) slot semantics: [references/usb-transfer.md](mdc:references/usb-transfer.md).

## Firmware

Latest stable: **v1.4.0**. A Daisy device doesn't expose its installed version over USB, so "confirm latest" means flashing the target and verifying a normal (MIDI) boot; the bootloader is fail-safe, so a bad flash leaves the unit in DFU, not bricked. dfu-util procedure, bootloader entry from the rear USB-C port, the ordered device-not-detected triage (a unit that won't enumerate is almost never a brick) and post-flash verification: [references/firmware.md](mdc:references/firmware.md).

## Alternative firmware — sk-engines

[sk-engines](https://github.com/shakfu/sk-engines) replaces the stock looper with a pick-and-choose engine system (`scripts/sk_engines.py install|status|restore` automates it headlessly). Boot success is `DFU mode: no`, not USB MIDI (SRAM engines are audio-only). Notable caveat: the engines run under the **sk-engines bootloader** (a one-time, riskier device-level flash that moves DFU to the rear USB-C port) — full install/run/de-install and the bootloader procedure: [references/firmware.md](mdc:references/firmware.md). Per-engine device behavior: [references/engines.md](mdc:references/engines.md).

To **write a whole new engine** (the `IEngine` contract, native C++/Faust/gen~ authoring, build-time registration, SDRAM arena): see the sibling skill **`spotykach-engine-authoring`**.

## Getting a clip onto the card (scripts)

**Trigger word "spottytube"**: the user wants `scripts/yt_sample.py --url <url> --start <..> --end <..> --deck a|b` — run it, don't hand-run yt-dlp/ffmpeg. Always check the card first (`--check-card`). `scripts/wav_builder.py` does the CLI half of the WAV.builder webapp (convert → build the `SK/` tree → write `config.txt`). Full usage, the manual yt-dlp/ffmpeg fallback, and the pitfalls (stale yt-dlp "403", `--download-sections`, Brave-flatpak cookies, `--card` ≠ no-hardware): [references/sampling.md](mdc:references/sampling.md).

## SpottyTube bridge & playback speed

The `spottytube-ext` repo pairs an MV3 YouTube widget with a local HTTP bridge over `tools/sample_tool.py`. Playback speed ("heard rate → stored file") is applied as a retime pass over the already-cut segment, never sent to the instrument. Service setup, API, the concurrency queue and the speed semantics: [references/bridge.md](mdc:references/bridge.md).

## Resources

| Document | Source |
|----------|--------|
| Manual (interactive) | https://bleeptools.github.io/spotykach-manual/ |
| Manual (Notion source) | https://tsemah.notion.site/Spotykach-Manual-22c6331933b880c59108c0de25102bb5 |
| Firmware | https://tsemah.notion.site/p/Spotykach-Firmware-2396331933b880d89f04f61ecf0f58e6 |
| Firmware releases | https://github.com/Synthux-Academy/Spotykach/releases |
| WAV.builder (sample manager) | https://jonwaterschoot.github.io/spotykach_WAV_builder/ |
