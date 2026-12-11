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

Cross-cutting ideas the manual calls out as their own facet:

- **Visual catch-up (knob hijacking)** — a red LED-ring segment shows when a knob's physical position differs from the stored value; the parameter won't move until you turn to where the red disappears. See Deck Controls.
- **Alt — secondary functions** — holding `alt` puts a second role on a knob/pad (quantized pitch, grain size, Slice mono/poly, overdub feedback, arm, resample, effect latch).
- **Key Beat & launch quantization** — the quarter note where quantized actions actually trigger. See Clock, Tempo, Metronome.
- **Polyphony in Slice mode** — 3 voices with voice stealing; `alt+size` toggles mono/poly.
- **Overdubbing** — `alt+play` layers over a playing loop; `alt+mix` sets decay feedback. See Recording.
- **Deck-to-deck recording (resampling)** — `alt+reverse` records the other deck's output. See Recording.
- **Generative stereo panning** — automatic panning in Generative Stereo mode. See Mixing and routing.
- **External clock source** — `alt+tap` cycles internal / TRS (4PPQN) / MIDI (24PPQN). See External clock.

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

**Slice loop length rounds down.** In Slice mode loop size is a whole count of 1/16th notes at the tempo set when the sample was recorded/loaded, and rounds *down* (to avoid trailing silence) — so a loop's tail can be cut off when switching from Reel to Slice. To play the full loop in tempo sync, set the length with `tap + size` (see Setting the tempo above).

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

USB beats the card reader: no unmount dance, no "insert before power-on", and
the card stays in the unit. Prefer USB when the unit is connected, fall back to
a mounted card, and report *which* one is in use — a UI that cannot say why a
send will fail is worse than no UI.

**Two USB modes, one VID/PID.** The Spotykach enumerates as USB MIDI by default
(`amidi -l` shows `Spotykach MIDI 1`; no serial node) and only enters CDC ACM
transfer mode (a `/dev/ttyACM*` node appears) after the SysEx
`enter_transfer_mode` handshake. VID/PID `0483:5740` is present in both modes.
Detect presence by scanning the USB device tree for `0483:5740`, never by gating
on a ttyACM or `/dev/serial/by-id/` entry — both are transfer-mode-only, so a
serial-only probe falsely reports a MIDI-mode unit as absent. A MIDI-mode unit
is present and ready (a write auto-switches it to transfer mode), not absent.

```bash
# what can take a sample right now: present/absent usb + card, and the choice
python3 tools/sample_tool.py --status --json
```

Check availability **before** downloading or cutting — a missing unit or card
should cost nothing. Full handshake, frame format, command table, throughput and
failure signatures: [references/usb-transfer.md](mdc:references/usb-transfer.md).

The three things that cost time:

- **Transfer mode is transient** — it times out in well under a minute and takes
  `/dev/ttyACM*` with it. Re‑enter per operation; never cache the node path.
- **Open the link last.** Do the download, the cut and the retime first, then enter
  transfer mode and write in one uninterrupted stretch. A port opened before the fetch
  sits idle for tens of seconds and is dead before the first byte arrives
  (`OSError: [Errno 5] Input/output error`); a `HELLO` that succeeded only proves the
  port was alive at that moment. The up-front check stays a *presence* test
  (`--status`, `/dev/serial/by-id/`, an existing `SK/`) that never switches mode.
- **A drop is retried once, and only if no byte reached the tape.** Track a `wrote`
  flag set before the first upload frame: re-running an install that already bumped
  slots cascades down the chain a second time, silently reordering the user's
  layout. Map `EIO`/`ENXIO`/`ENODEV`/`EBADF` from the tty to a named error the UI can
  phrase as advice instead of a traceback.
- **The tty node is briefly `0600`** before udev runs. Poll for an openable node
  rather than trusting the first glob.
- **A udev rule must be `MODE="0666"`** scoped to `0483:5740`; `TAG+="uaccess"`
  grants no ACL outside an active seat, so the usual rule silently does nothing.

## Installing a sample onto a tape

Storage is one chain, not six independent tapes: B G P R T Y in device order,
six slots each, files always named `1.WAV` .. `6.WAV`, so the whole device is
36 slots end to end. Placement has exactly two modes and the user picks one;
never invent a third and never relocate an occupied slot on your own:

- **bump** (default): the new sample takes slot 1 of the target tape and every
  occupied slot behind it moves one place down the chain (`1.WAV` bumps into
  `2.WAV`, `B/6.WAV` bumps into `G/1.WAV`), each file renamed to its new slot.
  A file can only fall off the chain when the last slot, `Y/6`, is full; the
  fallen file is renamed with a timestamp and saved to the card ROOT, never
  deleted. If the target slot is already free, nothing else moves.
- **append**: the new sample takes the first free slot on the chain and nothing
  moves; a full chain is an error, not a silent bump.

Moves run from the far end backwards and every write is read back and compared
before the next move, so an interruption leaves a duplicate rather than
silence.

Deck choice is not a storage location: decks cannot auto-load from tapes, so a
GUI must not offer deck A/B selection. The simple A->B/1, B->B/2 deck mapping
in `scripts/yt_sample.py` is a legacy shortcut, not the placement model; the
chain model lives in the spottytube-ext repo (`tools/sk_install.py`).

Report placement to the user as the on-unit path, tape directory and slot like
`G/2.WAV`, never the generated segment file's path on the host: a host cache
path says nothing about where the sample lives on the instrument.

Detail and the on-wire slot semantics: [references/usb-transfer.md](mdc:references/usb-transfer.md).

## Firmware

Latest stable: **v1.4.0** (`spotykach_1.4.0.bin`, adds USB file transfer). A Daisy device doesn't expose its installed version over USB, so confirming "latest" means flashing it and verifying the unit boots into normal (MIDI) mode. The bootloader is fail-safe — a bad flash just leaves it in DFU mode.

Flash on Linux with `dfu-util` (QSPI address `0x90040000`; a udev rule grants userspace access). Full procedure, bootloader entry, and verification: [references/firmware.md](mdc:references/firmware.md)

If the unit never appears as a DFU target — blank list in the Daisy web programmer, empty `dfu-util -l` / no `0483:df11` in `lsusb`, or Reset doing nothing — it is almost never a brick: the bootloader is a separate image and survives a failed app flash. Work the ordered device-not-detected triage (cable → port/host → bootloader entry with Reset held while powering → independent enumeration check) in [references/firmware.md](mdc:references/firmware.md#device-not-detected-no-dfu-target) before reflashing or suspecting the binary.

## Alternative firmware — sk-engines

[sk-engines](https://github.com/shakfu/sk-engines) is a community firmware that replaces the stock looper with a pick-and-choose engine system: 18 release engines (delays, reverbs, granular clouds, tape/softcut, radio, Bard, and QSPI language runtimes for ChucK/Csound/Mosc) plus build-only engines (including the original `granular` looper). Its lifecycle — **install → run → de-install** — is automated headlessly by `scripts/sk_engines.py` (same pattern as `wav_builder.py`, covered by tests):

```bash
# install: download + checksum-verify + flash one engine
python3 scripts/sk_engines.py install delay

# run: engine boots on-device; confirm success as "DFU mode: no"
python3 scripts/sk_engines.py status

# de-install: re-flash the original Synthux firmware
python3 scripts/sk_engines.py restore
```

- **install** resolves the pinned release URL (`sk-<engine>-0.6.1-1-g4faeddd.bin`, tag `0.6.1`), verifies its SHA-256 against the bundled `SHA256SUMS`, then flashes it to QSPI `0x90040000` via `dfu-util`.
- **run** is the engine executing on the unit: after flash the device resets out of the bootloader and boots the app. The success signal is **`DFU mode: no`** (the bootloader's `0483:df11` interface left the bus), *not* USB MIDI — SRAM engines ship `USB_MIDI=0`, so a running engine presents no MIDI at all (it's audio-only). A binary's identity is read back from its embedded `spotykach <ver> engine=<name>` string.
- **de-install / restore** downloads the stock firmware pinned in `scripts/sk_engines.py`
  (`spotykach_1.3.1.bin`; the stable line has since moved to v1.4.0, so bump `ORIGINAL_TAG`
  deliberately rather than assuming the pin is newest) and re-flashes it — the same DFU path,
  so a bad flash just leaves the device in DFU mode rather than bricked. After `restore`, the
  stock firmware *does* re-enumerate as `Spotykach MIDI 1`.

`granular`, `passthrough`, `chorus` and `gigaverb` have no release binary — build from source with `make -j8 ENGINE=<name>` after `make -j8 libs`. **Every** engine requires the sk-engines (spotykach) bootloader (`bootloader-spotykach-v2.bin`, in-tree, `APP_TYPE = BOOT_SRAM`) to actually run — flashed alone over a stock unit, an engine only partially boots. Installing that bootloader is a one-time, riskier device-level change (moves DFU to the rear USB-C port) done deliberately, not during routine engine swaps. The `:leave` reset can print a harmless `Error 74`/`get_status` regardless of build type. Full detail and the bootloader caveat: [references/firmware.md](mdc:references/firmware.md).

Preview the exact flash command without touching hardware with `install <engine> --dry-run` / `restore --dry-run`.

**What the device becomes per engine** (all 22 — release + build-only — with type, build kind, SD-card need, and the non-obvious control remappings that turn the shared knob/pad/switch surface into each different instrument): [references/engines.md](mdc:references/engines.md).

> To **write a whole new engine** for sk-engines (the `IEngine` contract, the three authoring methods — native C++, Faust/cyfaust, gen~/gen-dsp — build-time registration, and the SDRAM-arena memory model), see the sibling skill **`spotykach-engine-authoring`**.

## Sourcing a clip from the web (YouTube, Bandcamp, etc.)

**Trigger word: "spottytube".** When the user says they want to spottytube ("spottytube
this", "let's spottytube", "i want to spottytube"), they mean: run `scripts/yt_sample.py`
with a URL plus start/end times. Do not hand-run yt-dlp/ffmpeg, and do not reach for the
manual recipe further down.

**Always check the card is ready first.** A missing card is the most common failure and it
must not cost a download:

```bash
python3 skills/instruments/spotykach/scripts/yt_sample.py --check-card
# card: /media/<user>/1A43-4FD2
#   SK/ folder: yes
#   tapes:      B G P R T Y
#   writable:   yes
#   free:       29,777.8 MB
#   slot B/1.WAV: 11,520,044 bytes (30.0s)
#   slot B/2.WAV: empty
# state: ready
```

**How discovery and the structure check work.** Two questions, answered in order:

1. *Which volume is the card?* `find_card()` walks mounted vfat/exfat volumes and takes the
   first one that has an `SK/` folder. If nothing mounted qualifies, `autodetect_card()` asks
   `udisksctl` to mount any unmounted vfat block device, then looks again — so a card that was
   inserted but not auto-mounted is still found. A caller can pin the answer with `--card`, and
   tests pass `search_roots`, which skips real hardware entirely.
2. *Is that card laid out the way the firmware expects?* `card_status()` reads the root and
   reports: `SK/` present, which of the six tape folders (`B G P R T Y`) exist, whether the mount
   is writable, free bytes, and the size of both deck slots. `structure_problems()` turns that
   into findings; `--check-card` prints them and exits non-zero if any exist.

Track files are *not* part of the structure check. An empty track is a legitimate empty slot,
so only folders count. Missing tape folders are reported but do **not** block a build: `_install`
creates them as part of writing the slot, and the run prints `note: no folder for tape G yet;`
it will be created before the slot is written`. A missing `SK/` or a read-only mount does block —
neither is something a write can fix.

The check is read-only. It never creates, moves, or repairs anything on the card; the only thing
that touches the filesystem is the actual install, and it does so after the check has passed.

The tool resolves the card *before* it downloads or cuts anything, and the normal run prints
`card: <mount>  (ready)` as its first line, so a run that starts means the card was found,
has an `SK/` folder, and is writable. If it exits non-zero, the error names the actual
problem: no card, a volume with no `SK/`, or a read-only mount. Insert the card before
powering the unit on, because the Spotykach only reads it at boot.

```bash
# deck A <- 6:40..7:10  (installs as SK/B/1.WAV)
~/.local/bin/yt_sample.py --url 'https://youtu.be/Rnltl0euaSw' --start 6:40 --end 7:10 --deck a

# deck B -> SK/B/2.WAV
~/.local/bin/yt_sample.py --url 'https://youtu.be/Rnltl0euaSw' --start 12:45 --end 13:15 --deck b

# a local file skips the download; same pipeline, offline
~/.local/bin/yt_sample.py --url /path/track.flac --start 12:45 --end 13:15 --deck b

# build against a scratch card root: --card alone does NOT stop a USB write,
# add --transport card (and only while no unit is plugged in), or use
# build_sample(..., install=False) to cut into the cache and touch nothing
~/.local/bin/yt_sample.py --url '<url>' --start 6:40 --end 7:10 --deck a \
    --card /home/<user>/.hermes/cache/scratch/FAKECARD --transport card
```

When driving it through a shell that inspects scripts (and refuses to run large binaries such
as `yt-dlp`), invoke it in-process instead:

```bash
python3 -c "import sys; sys.path.insert(0, 'skills/instruments/spotykach/scripts'); \
import yt_sample as y; sys.exit(y.main(['--check-card']))"
```

`scripts/yt_sample.py` is the tool for this: URL plus a time range in, native WAV in
the right deck slot out. Repeated use is the point, so the download is cached by video
id and the second run of the same video costs nothing.

```bash
# deck A <- 6:40..7:10  (installs as SK/B/1.WAV)
python3 scripts/yt_sample.py --url 'https://youtu.be/VIDEOID' --start 6:40 --end 7:10 --deck a

# deck B -> SK/B/2.WAV
python3 scripts/yt_sample.py --url 'https://youtu.be/VIDEOID' --start 12:45 --end 13:15 --deck b

# a local file skips the download; same pipeline, offline
python3 scripts/yt_sample.py --url track.wav --start 0:10 --end 0:40 --deck a

# build against a scratch card root (--transport card, see the warning below)
python3 scripts/yt_sample.py --url ... --start 0:10 --end 0:40 --deck a --card /tmp/fakecard --transport card
```

Times accept `SS`, `MM:SS`, `HH:MM:SS`, or bare seconds. Deck mapping is
**A -> `SK/B/1.WAV`**, **B -> `SK/B/2.WAV`** — storage is shared between decks; a tape is a
folder, not a deck. Library call: `build_sample(url, start, end, is_deck_a) -> SampleResult`.

What it handles so the next run does not rediscover it:

- picks the **newest** yt-dlp by version, not by PATH order, and passes a JS runtime
  (`node:`) explicitly
- downloads once to `~/.hermes/cache/spotykach/<videoid>.*` and reuses it
- refuses `end <= start`, refuses segments over the 42 s deck ceiling, and refuses a
  range that runs past the end of the source
- rewrites the header as plain IEEE float, then re-checks by sha256 after the copy
- backs up a differing existing slot file to `<cache>/backup/` before overwriting
- finds the card itself, including mounting an inserted-but-unmounted one via `udisksctl`

**A range past the end of the source is the silent failure to know about:** ffmpeg still
writes a valid 44-byte header with no samples, and that loads on the deck as silence. The
tool rejects it; if you cut by hand, check the output is bigger than 44 bytes.

### `--card` does not mean "no hardware"

`--card` supplies a card *root*, it does not pin the transport. `open_transport("auto",
card_root=...)` still tries USB first and returns the unit whenever one is plugged in and in
transfer mode — so a "safe" fake-card run installs on the real tape, shifts its slots and
archives slot 6. Two ways to stay off the hardware, in order of preference:

1. `build_sample(..., install=False)` — cuts into the cache and stops. Use this for any
experiment whose point is the audio, not the delivery.
2. `--transport card` with a scratch root that has an `SK/` folder, and check
   `python3 tools/sample_tool.py --status` says `card: yes` first.

Never run an installing path against a connected unit unless the user asked for a write to
that unit. A test that writes is not a test, and tape contents are not recoverable by
re-running the job.

**The bridge harness is the same trap.** A test bridge launched with `--tool <wrapper>`,
where the wrapper only pins `--card`, still lets `open_transport("auto")` pick USB and write
the real tape. For an end-to-end HTTP test: pin `--transport card` *inside* the wrapper (or
the job payload), and prefer a job with `install=False` when the point is the audio. Read
`/status` before the first `POST /sample` and state the target transport out loud, so a
wrapper typo shows up as a red status instead of a shifted tape. If a test does reach the
unit, disclose it in the same reply, name the slot and duration written, and write nothing
else to the instrument without being asked.

Harness for exercising the whole download → cut → install chain with real ffmpeg but no
hardware: [references/sample-tool-testing.md](mdc:references/sample-tool-testing.md).

Manual fallback when the tool does not fit (non-YouTube media, custom slot):

Pull the audio with yt-dlp and cut it with ffmpeg — never screen-record the browser. That
gives an exact timecode cut and a clean file:

```bash
# full audio, then cut locally (a ranged request is unreliable — see below)
yt-dlp --js-runtimes node -f bestaudio -o full.%(ext)s "$URL"
ffmpeg -ss 400 -t 30 -i full.webm -c:a pcm_f32le -ar 48000 -ac 2 slice.wav   # 6:40 + 30 s
python3 scripts/wav_builder.py convert slice.wav out.WAV
```

- **403 Forbidden on the media fetch while `--list-formats` still lists formats** means the
  yt-dlp build is stale, not that the site blocks downloads. `yt-dlp -U` cannot write
  `/usr/local/bin`; install the current release binary into `~/.local/bin` and pass a JS
  runtime with `--js-runtimes node` (deno is the default and usually absent; node lives
  under `~/.hermes/node/bin`). Extract and download succeeding are separate failures.
- **Do not cut with `--download-sections`**: the ranged googlevideo request 403s even when
  the full stream downloads fine. Download whole, cut with `-ss/-t` locally.
- **`--cookies-from-browser brave` extracts 0 cookies from a flatpak Brave** (the keyring
  does not decrypt them). Fix the binary and runtime instead of hunting for a cookie file.
- Prefer downloading over capturing the desktop audio sink: sink capture inherits whatever
  the machine is routed to (a Bluetooth headset, for instance) and has no timecode accuracy.

## WAV.builder Automation

Getting sounds onto the card is deterministic and can be automated headlessly. The script `scripts/wav_builder.py` (in this skill's directory) reproduces the file pipeline of the [WAV.builder webapp](https://jonwaterschoot.github.io/spotykach_WAV_builder/) — conversion to the native format, the `SK/` folder layout, and `config.txt` — so it runs from the CLI and is covered by tests. It uses ffmpeg/ffprobe, no mocks.

```bash
# convert any file to 32-bit float / 48 kHz / stereo WAV
python3 scripts/wav_builder.py convert input.wav output.WAV

# place a file into a tape/track slot (builds the SK/ tree under the mount)
python3 scripts/wav_builder.py build-card --file input.wav --tape B --track 1 -o /media/$USER/SD

# write SK/config.txt (omitted keys keep device defaults)
python3 scripts/wav_builder.py write-config --mid-ch-b 5 --pre-load 0 -o /media/$USER/SD

# report whether a file already matches the native format
python3 scripts/wav_builder.py validate file.WAV
```

**Check the slot before you write it.** `build-card` overwrites `SK/<tape>/<track>.WAV`
silently. List the target folder first and copy any existing file to the host scratch dir
before overwriting. Do not move the occupant to a free slot on your own initiative — the
slot number is what the deck UI selects by, so relocating it changes the user's layout.

`yt_sample.py` does this backup for you (to `<cache>/backup/`); the warning applies when you
reach for `build-card` directly.

Tape letters map to colors (B blue, G green, P pink, R red, T turquoise, Y yellow); tracks are 1–6. `write-config` validates keys and ranges (MIDI channels 1–16, flags 0/1) and rejects unknown settings.

**When to use the browser app instead:** the webapp is still the right tool for the *interactive* waveform editor (trim/fade/EQ/pitch/slice), the curated sample packs, and the beta USB transfer. This script covers the deterministic file-layout half; the app covers hands-on editing.

**Tests:** both scripts run real ffmpeg/ffprobe against local files, no mocks and no network —
`tests/test_spotykach_wav_builder.py` covers the format, tape/track tree and `config.txt`;
`tests/test_spotykach_yt_sample.py` covers time parsing, deck mapping, the truncation guard,
backup-before-overwrite, card discovery and the CLI:

```bash
pytest tests/test_spotykach_wav_builder.py tests/test_spotykach_yt_sample.py
```

## SpottyTube bridge (browser-widget path)

The spottytube-ext repo (`~/Documents/git/spottytube-ext`) is the product half of
this workflow: an MV3 widget on YouTube pages plus a local HTTP bridge that runs
`tools/sample_tool.py`. It is an independent front end to the same tool chain —
the "spottytube" trigger above still means the CLI path, not the bridge.
`./install.sh` links `~/.local/bin/spottytube-bridge` and installs the systemd
**user** service `spottytube-bridge` on 127.0.0.1:8765.

```bash
systemctl --user status spottytube-bridge   # is the widget path alive
curl -s 127.0.0.1:8765/health               # tool present, card, pending_jobs
curl -s 127.0.0.1:8765/status               # which transport can take a sample
```

API: `POST /sample {url,start,end[,mode,speed,source,transport,tape]}` → 202
`{job_id}`, then poll `GET /jobs/<id>` (`queued|running|done|error`).
`/status`, `/card`, `/health` are presence probes: they never open the device
and never switch transfer mode, so they are safe to call mid-transfer.
Overrides: `SPOTTYTUBE_PORT` / `SPOTTYTUBE_TOOL` / `SPOTTYTUBE_TOKEN` (token
requires an `X-Spottytube-Token` header); a different port also needs edits to
`manifest.json` host_permissions and `background.js` BASE.

**Concurrency is a queue, not a race.** One worker thread runs one
`sample_tool.py` at a time; N tabs submitting at once get N queued jobs, FIFO,
so the USB/SD write is a singleton by construction. The browser never touches
WebSerial/WebUSB (no "InvalidStateError" class of failure); the Python side owns
`/dev/ttyACM*`. Even a rogue second writer is refused by the firmware (busy
status 1/3 → a named `DeviceError`), not corrupted.

Two things the queue does NOT protect:

- **Manual CLI runs bypass it.** Nothing on the host locks the port (`sk_usb.py`
  opens with no TIOCEXCL/lockfile). Before writing to hardware by hand
  (`yt_sample.py`, `sample_tool.py`), check `GET /health` shows
  `pending_jobs: 0`.
- **Order is semantic.** Several bump-mode jobs to the same tape run in
  submission order and each shifts the chain, so the final layout depends on who
  clicked first. Use append, or send one at a time, when order matters.

Testing the bridge without hardware: `tests/test_bridge.py` (real HTTP against
`tests/stub_tool.py`); harness recipe in
[references/sample-tool-testing.md](mdc:references/sample-tool-testing.md).

Running the spottytube-ext suite: `node --test tests/*.mjs` for JS (pass the glob, not the
`tests/` directory — the directory form fails on this node build) and
`python3 -m unittest discover -s tests` for Python. `tests/test_widget_wiring.mjs` is a
source-grep suite: it asserts regexes against `content.js` text, so any call-shape change
(e.g. `pair.click`'s signature) fails tests in files you never touched — update those
regexes in the same change and run the whole `.mjs` suite, not just the file you edited.
Cap/speed semantics live in the README and module docstrings too; keep them in sync — the
user reads them as the spec.

**Settings/config surface:** tunables are spread across extension JS constants,
bridge env and tool defaults — the map, apply scopes, hardware-fixed values and
the settings-redesign shape live in
[references/bridge-settings.md](mdc:references/bridge-settings.md). Speed limits
are duplicated in `speed.js` and `sample_tool.py`; move both together. For a
settings/feature-flag redesign the user wants a grouped candidate list with
stable IDs (current value, location, apply scope, recommended lean set) to
filter by ID BEFORE any implementation — propose, wait for the picks, then
build.

## Playback speed (heard rate → stored file)

The deck knows nothing about speed: it loads an ordinary 48 kHz float32 WAV and plays it at
1x. The rate the listener heard shapes the **file**, never the request made of the
instrument, and it is applied as a **second pass over the already-sliced segment**:

1. `extract_segment(src, dst, start, seconds)` — plain `-ss/-t` cut, no audio filter. The
   cut is an intermediate, so its envelope is `RAW_CUT_CEILING = 42 × MAX_SPEED` (84 s):
   the longest range any player speed can still bring back onto the deck.
2. `retime_segment(src, dst, speed)` — one more ffmpeg run over that file, and the last
   gate: refuses `seconds/speed > 42` at every speed, 1x included (the check runs before
   the 1x byte-copy shortcut). At 1x it is a byte copy: no filter, no generation loss.
3. Install the re-timed file. Nothing downstream (transport, slot shift, firmware) sees a
   speed, so the sample can never arrive needing interpretation.

- Length is `seconds / speed`: 4 s at 0.5x → 8 s, 6 s at 2x → 3 s. `atempo` is the audio
  twin of `setpts` — `atempo=s` and `setpts=PTS/s` stretch a clip identically.
- **`setpts` scales timestamps, so its factor is `1/speed`.** `setpts=0.5*PTS` makes a clip
  play *twice as fast*; half speed is `setpts=2*PTS`. Writing the naive `speed*PTS` yields a
  "slow" sample that sounds sped up — check the direction by duration, not by the formula.
- `atempo` accepts one 0.5x–2x stage per instance: chain stages below 0.5x (0.25x = two
  halves). At exactly 1x add no filter at all.
- **The 42 s cap is on STORED seconds, not on the picked range:** stored = range ÷ the
  speed it was heard at. A 63 s source range heard at 1.5x is a valid 42 s sample — a 42 s
  auto-end at 1.5x ends the pair at a 63 s source range and must not error (the user's
  canonical case; ffmpeg takes the 63 s at normal speed and atempo 1.5x squeezes it to
  42 s stored). Slowing down still never buys a longer selection: at 0.5x only 21 s of
  source fits in 42 s of tape.
- **The auto out-point is clamped, the manual out-point is flagged.** The AUTO-END
  countdown is wall-clock while the cap is on stored seconds, so at rates below 1x the
  player position at elapse can edge a hair past the cap (32 s of source at 0.75x stores
  as 42.7 s) purely from tick latency and whole-second flooring. Machine-chosen ends go
  through `clampOutPoint(start, seconds, speed)` in `selection.js` — trimmed to
  `start + floor(42 × speed)`, never extended — and the status says the end was trimmed.
  A hand-clicked SET END is never silently moved: over the cap it still returns
  `end-too-long`. Clamp auto picks, reject manual ones; do not unify the two paths.
- Enforce stored seconds at every layer — widget (each `pair.click` carries the heard
  speed; the over-deck verdict and the send gate compute `outputSeconds(duration, speed)`
  live), bridge `_validate`, `build_sample`, and `retime_segment`. A raw-range check at any
  layer rejects valid fast picks; a missing check at any layer ships an over-length tape.
- Keep 1x off the wire: omit the flag/field when the rate is 1 so existing callers and
  filenames are unchanged, and tag the output name only when it differs (`…_0-4_0.5x.WAV`).
- Measure the result from the WAV data chunk (`(size - 44) / (4 * channels * rate)`), not
  ffprobe, and expect a few ms of atempo latency (4 s at 0.5x measures 7.977 s).
- Detect the player's rate from the page's `<video>` element `playbackRate` — poll it, there
  is no reliable event — and treat "snap" as "the slider follows the player", not as the
  player following the slider.

## Resources

| Document | Source |
|----------|--------|
| Manual (interactive) | https://bleeptools.github.io/spotykach-manual/ |
| Manual (Notion source) | https://tsemah.notion.site/Spotykach-Manual-22c6331933b880c59108c0de25102bb5 |
| Firmware | https://tsemah.notion.site/p/Spotykach-Firmware-2396331933b880d89f04f61ecf0f58e6 |
| Firmware releases | https://github.com/Synthux-Academy/Spotykach/releases |
| WAV.builder (sample manager) | https://jonwaterschoot.github.io/spotykach_WAV_builder/ |
