# Spotykach — SD Card & config.txt Reference

## Storage Model

Storage is shared between decks. The root of everything Spotykach is the **`SK`** folder on the card. Files are grouped into 6 folders called **tapes**, each holding up to 6 **tracks** (36 tracks total).

| Tape | Folder | Color |
|------|--------|-------|
| Blue | `B` | Blue |
| Green | `G` | Green |
| Pink | `P` | Pink |
| Red | `R` | Red |
| Turquoise | `T` | Turquoise |
| Yellow | `Y` | Yellow |

Audio files have numeric names: `1.WAV` … `6.WAV`. Format is **32-bit float, 48kHz, stereo WAV**.

**⚠️ Lower volumes after loading files.**

- Card must be inserted **before** powering up to be recognized.
- Tested up to 32GB FAT32; larger may work but is untested.

## Navigating

1. Hold **tap** + tap the **play** pad of the deck to enter SD-card mode. The ring shows 6 segments in the current tape's color (default blue).
2. Switch tapes with the **trig** pad (last tape remembered until power-off).
3. Select a file with the **pitch** knob — bright segment = existing file, dim = empty, white = selected.

## Save / Load / Cancel

| Action | Keys | Ring feedback |
|--------|------|---------------|
| Save audio | **alt + play** | Progress in white (overwrites occupied slots) |
| Load audio | **play** or **alt + reverse** | Progress in tape color |
| Exit / cancel | **tap + play** | — |

## Importing Audio

Place a correctly-named file (`1.WAV`–`6.WAV`) in a tape folder (`B`/`G`/`P`/`R`/`T`/`Y`) under `SK/`; Spotykach will load it. Create the folder structure manually if it doesn't exist yet (Spotykach creates it on first save).

The file must match Spotykach's internal format: **32-bit float, 48kHz, stereo WAV**.

> ⚠️ **Format tag matters.** The WAV `fmt` chunk's format tag must be plain
> **IEEE float (`0x0003`)**, not `WAVE_FORMAT_EXTENSIBLE` (`0xFFFE`). ffmpeg's
> default float output uses `0xFFFE` plus a `fact` chunk, which the Spotykach's
> loader does not read — the load fails silently (the deck ring shows its
> normal mode color instead of tape-color loading progress). Use the
> `wav_builder.py convert` command, which writes the correct plain-float header.

- Files shorter than 42s → file length becomes the max loop size.
- Files longer than 42s → only the first 42 seconds are loaded.

### Verify the write, then eject

Do not hand the card back on the strength of a successful `cp`/`build-card` message. Prove
what actually landed on the removable media:

```bash
md5sum "$MNT/SK/B/1.WAV" source.WAV          # same hash = same bytes, not a truncated write
ffprobe -v error -show_entries format=duration -show_entries stream=sample_fmt,sample_rate,channels \
  -of default=noprint_wrappers=1 "$MNT/SK/B/1.WAV"
xxd -s 20 -l 2 "$MNT/SK/B/1.WAV"             # expect 0300 (IEEE float), not feff
sync && udisksctl unmount -b /dev/mmcblk0p1  # unmount BEFORE the user pulls the card
```

Unmounting before the card is pulled matters on FAT32: a write still buffered when the card
leaves corrupts the FAT, and the symptom is a card that spuriously fails to be recognised
on next power-up.

## Pre-loading

Spotykach remembers the last tape+slot and pre-loads it on next power-on. Cancel a slow pre-load with **tap + deck play** (also discards pre-load info). Pre-load info is stored in the `MEM` file in the `SK` folder. Disable globally via `pre_load` in config.txt.

**Pre-load is remembered per deck, not globally.** `SK/MEM` is four bytes: two tape/slot pairs, one
per deck. `1100` was read after only deck A had ever loaded a slot (deck B still zeroed); after
deck B loaded blue slot 1 the file read `1111`. So the entry that decides deck B's pre-load is
written by the deck B load itself — load `SK/B/2.WAV` once on deck B and it sticks.

Consequences worth knowing:

- Writing a file to a slot from the host does **not** register it. Only the deck loading it does.
- Cancelling deck B's pre-load at power-up (tap + deck play) erases deck B's entry too.
- Both decks can point at the same slot, in which case they come up with identical audio.

## config.txt

Some behaviors are configured via a `config.txt` file in the root of the `SK` folder. Settings are plain text: setting name (alphanumeric + underscore) followed by its numeric value on the next line.

```
mid_ch_b
5

mid_ps_a
1
```

| Setting | Description | Values | Default |
|---------|-------------|--------|---------|
| `mid_ch_a` | Deck A MIDI channel | 1–16 | 1 |
| `mid_ch_b` | Deck B MIDI channel | 1–16 | 2 |
| `mid_ps_a` | Start/Stop Deck A from MIDI | 0 / 1 | 0 |
| `mid_ps_b` | Start/Stop Deck B from MIDI | 0 / 1 | 0 |
| `pre_load` | Enable/disable pre-loading | 0 / 1 | 1 |
| `slc_mn_a` | Disable polyphony in Slice mode (Deck A) | 0 / 1 | 0 |
| `slc_mn_b` | Disable polyphony in Slice mode (Deck B) | 0 / 1 | 0 |

## Recommended microSD cards

Support is still being hardened; this list tracks community reports. The card must be
inserted **before** power-on to be recognised. Tested and reliable up to **32GB FAT32** — a
32GB card holds roughly **21 hours** of Spotykach audio. Larger cards may work but are untested.

**Working:** SanDisk Ultra (32/64/128/256GB), SanDisk Extreme (32/64/128GB), SanDisk Edge
(8GB), Kingston SDC10 (32GB), Toshiba M203 (16GB), Samsung EVO Plus (128GB — initial errors,
then fine).

**Reported failing:** PNY Elite (32GB), Netac Pro (16GB), generic / off-brand (2/32GB). The
PNY cards were readable but froze the unit for ~15 s.

### Formatting a card larger than 32GB to FAT32

Windows refuses to format volumes over 32GB as FAT32 via the built-in dialog. Use
**guiformat** (ridgecrop.co.uk, community-tested) — no options, formats to FAT32 in seconds.

- **macOS:** Disk Utility → View → Show All Devices → select the *physical drive* (not a
  volume) → Erase → format **MS-DOS (FAT)**, scheme **Master Boot Record** (important for 32GB+).
- **Linux:** GNOME Disks → format as "Compatible with all systems and devices (FAT)"; KDE
  Partition Manager → partition → Format → fat32; or GParted (works across distros).

## WAV.builder Web App

A third-party web app (by Jon Waterschoot) for managing Spotykach samples — converts audio to the correct format, maintains folder structure, and offers a basic editor (trim, normalize, fades, automation, seamless looping). Still in heavy development; use with caution.

https://jonwaterschoot.github.io/spotykach_WAV_builder/
