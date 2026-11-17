# OP-1 — Custom Firmware (op1r) Install & Recovery

Verified end to end on a Linux host with an OP-1 original (R246), op1r 71.

## What op1r is

[pcppcp/op1r](https://github.com/pcppcp/op1r) patches **the original OP-1's stock R246 image**
(`op1_246.op1`) into a custom firmware: extra synth engines (supersaw, fmbell, granular, and many
plugin engines), custom FX with their own screens (tape echo, clouds, reverb, nostromo), quad/pond
LFO, euclid + dots sequencers, sample editors, tape markers, count-in, punch in/out, resource
monitor, 6-channel USB track outs, and a second tape machine (STEFAN).

It is a **firmware patch, not a bootloader change**. te-boot is never written, so the stock image
can always be flashed back. Source and plugin SDK: [pcppcp/op1r-src](https://github.com/pcppcp/op1r-src).
Licence GPL-3.0-or-later with an extra permission to combine with the TE firmware — distributing a
build means publishing its source.

## Two different USB volumes — this is the trap

| Mode | How | Volume | What installs |
|---|---|---|---|
| **Stock running firmware**, Disk mode (SHIFT+COM → T4) | normal boot, press T4 | ~4 GB, holds `album/ drum/ synth/ tape/` | user content only |
| **te-boot Firmware Upload** (press `1` in te-boot) | hold **COM** while powering on | ~15 MB FAT12 RAM disk, label `OP-1 Disk`, `lsblk` MODEL `OP-1 Disk`, UUID like `0021-0000`, no partition table, appears as bare `/dev/sda` | **every file ending in `.op1`** |

An update copied to the 4 GB disk mode is **silently ignored**. Firmware only installs from
te-boot's upload RAM disk.

The 15 MB upload disk is tight: the full-plugin op1r image is 13.9 MB (89 % used). A partial
`--plugins` selection leaves more room.

## Step 1 — get the stock image as the backup

```bash
mkdir -p ~/Documents/git/op1-firmware && cd ~/Documents/git/op1-firmware
curl -fLO https://teenage.engineering/_software/op-1/op1_246.op1
sha256sum op1_246.op1
# c5315218f825f143b415ca554516541898abee843d3a236df0b54c04e1fb13a9   <- must match
```

The patcher refuses any input whose SHA-256 is not exactly that, so the checksum is also the proof
that the download is a clean R246.

## Step 2 — build the patched image

```bash
cd ~/Documents/git && git clone https://github.com/pcppcp/op1r.git && cd op1r
python3 patch_op1.py --info        # what the patch contains + output checksums
python3 patch_op1.py ~/Documents/git/op1-firmware/op1_246.op1 \
        -o ~/Documents/git/op1-firmware/op1r-71.op1          # all plugins (default)
# python3 patch_op1.py ... --plugins supersaw,clouds         # subset
# python3 patch_op1.py ... --plugins none                    # firmware only
```

Takes about 8 s. The patcher checks the input SHA-256, unpacks (CRC-32 → LZMA → tar), verifies
every file it touches before and after, repacks deterministically, then checks the result against
the reference build:

```
input  c5315218f825f143b415ca554516541898abee843d3a236df0b54c04e1fb13a9
output 720a488697a55c3fc7dbda4a741c9214bf1149f9593c6dccf4986f61bb701e10   (all plugins, op1r 71)
```

* A clean `matches the reference build` means byte-identical to what upstream flash-tests. Stop and
  investigate if it says anything else.
* If **only the last checksum** differs while the archive content matched, the host's liblzma is a
  different version. The firmware content is still verified identical; `--accept-recompressed`
  writes it anyway. Do not use that flag to paper over a content mismatch.
* `-o` must not name the input file; the patcher now refuses that (older builds could overwrite the
  stock image).
* Never commit `*.op1`, `*.ldr` or unpacked trees — they are TE's firmware.

## Step 3 — flash through te-boot

TE's own procedure (guide 17.3), with what each step looks like on Linux:

1. **Enter te-boot**: OP-1 off, unplug USB, wait 3 s, **hold COM while switching on**.
   (Not HELP+CONNECT — that is a common wrong note in older docs.)
2. **Press `1`** = firmware update. `2` = function test, `7` = factory reset, `8` = format drive.
   **Never press 7 or 8 casually — they erase all user sounds and tape**, and `8` also requires
   reinstalling firmware.
3. Plug USB in. The upload disk appears; confirm it is the *small* one:
   ```bash
   lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL | grep -i op-1
   # sda  15M vfat  OP-1 Disk        <- update volume (4 GB = disk mode, wrong place)
   udisksctl mount -b /dev/sda       # if not auto-mounted
   ```
4. Copy the image. **Use an 8.3-safe name** — the volume is FAT12 and te-boot's FAT driver is not
   guaranteed to read long names, even though the host will happily write them:
   ```bash
   cp ~/Documents/git/op1-firmware/op1r-71.op1 /media/$USER/0021-0000/op1r71.op1
   sync
   sha256sum /media/$USER/0021-0000/op1r71.op1   # must equal the host file
   df -h /media/$USER/0021-0000                  # image must actually fit
   ```
   The name itself is otherwise free. (Community reverse engineering of te-boot's installer says a
   name containing `FRC` sets a force flag, `RBT` sets a reboot flag, the rest is ignored — handy
   when an install is refused, but plain names are the norm.)
5. **Eject**, then **press COM on the device**. Both are required: ejecting alone does not start it.
   ```bash
   udisksctl unmount -b /dev/sda
   ```
6. The OP-1 disappears from USB and flashes for roughly a minute, then boots. A successful boot
   re-enumerates as `2367:0004` with a MIDI port and a USB audio card.

## Step 4 — verify the custom firmware is actually running

Three independent checks, cheapest first:

```bash
lsusb | grep -i teenage     # 2367:0002 = te-boot/upload disk, 2367:0004 = firmware running
amidi -l                    # "OP-1 MIDI 1"
sed -n '/^Capture:/,$p' /proc/asound/card1/stream0
```

**The channel count is the fingerprint.** Stock R246 exposes a 2-channel capture stream. op1r
exposes **6 channels** (`S24_3LE, 44100, Channel map: FL FR FC LFE RL RR`) — main L/R plus tape
tracks 1–4, its USB track outs. 6 channels = op1r present; 2 channels = still stock.

Visually, the boot screen shows `op1r <version>` under the TE logo, and a crash screen adds the
op1r version plus code addresses on the crashed stack.

## Managing plugins later (op1r 34+)

No firmware file needed. Synth/FX/sequencer plugins are `plugins/<name>.op1p` on the device, loaded
at boot:

* web patcher → **Connect OP-1** lists, installs and removes them over USB MIDI (device asks first:
  T1 restart and apply, T2 cancel);
* command line: `op1push.py --port … --list | --files plugins/<name>.op1p | --delete plugins/<name>.op1p`
  from op1r-src.

A missing plugin is graceful: sounds using it play the stock iter/filter until it returns, then
re-find it by name. **Only install plugins from people you trust — a plugin is code with full
access to the OP-1.**

## Recovery

**Safe mode (op1r only)** — when op1r stops at boot: switch off, **hold help** while switching on
until the UI appears. Every page shows `SAFE MODE`; no plugins load, op1r settings are not read or
written, tape markers and MIDI-seq recordings are skipped. Nothing is deleted. Fix the cause
(remove the crashing plugin, free flash space), then power-cycle normally.
**Hold help + metronome** at power-on additionally resets op1r's settings permanently.

**Flashing back to stock R246.** Stock R246 asserts at boot on data it does not understand, so
clean up first while op1r still runs:
- every synth sound: stock engine, stock FX, stock LFO (no plugin engine/FX, no quad or pond LFO);
- drum sounds: stock FX; master: stock FX or none;
- every sound: a stock sequencer (not euclid, dots, chord, grids, oracle, peal, other plugins);
- at most 42 sampler presets; no drum kit saved by drum+ 2.6–2.7.1 in a slot.

Then enter te-boot and flash `op1_246.op1` exactly as above.

**Downgrading op1r**: do not go below op1r 54, and below 64 only with every quad LFO unmuted
(a muted quad LFO stops older firmware at boot with error 27). If a mismatched release already
blocks the boot, the device is not bricked: reflash the current op1r from te-boot, fix the data,
then flash the older image.

## Gotchas worth remembering

- Firmware update requires **eject + COM press**; copying the file alone does nothing.
- `7` (factory reset) and `8` (format) destroy all sounds and tape. Only ever on purpose.
- Verify the SHA-256 **after** writing to the OP-1 volume, not just on the host — a truncated copy
  on a nearly full 15 MB FAT12 disk is a real failure mode.
- Keep the stock `op1_246.op1` outside the repo; it is both the recovery image and the patch input.
