# Hypno 2 / Mezzz — Firmware Internals (reverse-engineered)

Reverse engineering of the Mezzz controller firmware image
`hypno2-binary-Latest.bin` (3,134,448 bytes, sha256
`bf7f116b549eab54a37ecd487146ba5166d6cf0fd738a06713fb5e962bd3594d`).
Project work lives in `~/Documents/git/hypno2-firmware-re/`
(`INTERFACE.md`, `UML-diagrams.html`).
For the Mezzz's *user-facing* controls (knobs, center/L/R buttons, trigger
pages, Hypno Emulation UI), see [mezzz-controller.md](mezzz-controller.md) —
this file covers its internal MCU firmware.

> **Confirmation (read-only, live unit):** the file was **byte-identical** to
> `Latest.bin` shipped at `/opt/vidos/VIDOS-release/os/h2ctl/Latest.bin` on the
> Hypno 2 (hostname `hypno2` @ 192.168.1.54, Raspberry Pi 5 / vidOS). The Mezzz
> enumerates on the Pi as `usb-Sleepy_Circuits_Mezzz_10:20:ba:0e:f8:a0` →
> `/dev/ttyACM0`, and vidOS `main.out` talks to it over that USB ACM serial port.
>
> **Caution (2026-12-29, live unit):** size is not a version check. Every Mezzz
> release since 2.0 is the same 3,134,448 bytes; hash it. The image bundled in a
> vidOS release is also not necessarily the newest controller build (see
> "Official Mezzz firmware update" below).

## What the firmware is

- **Device:** Sleepy Circuits **Mezzz** handheld wireless controller for the
  Hypno 2. In the Sleepy/teafella repos it is called **"H2ctl"** (Hypno 2
  controller). Project name string `Mezzz` at image offset 0x11568.
- **SoC/board:** **ESP32-S3**, **8 MB embedded flash (GD)** on the production
  Mezzz (QIO 80 MHz, Xtensa LX7) — `flash-id` on a live 2026 unit says 8 MB. The
  Adafruit Feather ESP32-S3 TFT revA is the **4 MB** board, and every vendor image
  declares that 4 MB config (`e9 03 02 2f`) regardless of the unit. That mismatch
  is harmless: 2.0, 2.9 and the factory build all run fine on the 8 MB part. The
  only build known to fail there is 2.8.0.
- **Build:** Arduino-ESP32 (`loopTask`) on **ESP-IDF v4.4.5**
  (`ac5d805d0e`), xtensa-esp32s3-elf toolchain, **NimBLE** host stack.
- **USB identity:** Arduino CDC serial / WebUSB; Windows
  `DeviceInterfaceGUIDs {975F44D9-0D08-43FD-8B3E-127CA8AFFF9D}`.
- **Not** the Pi-5 vidOS firmware — that runs on ARM64 (vidOS). This is the
  controller MCU. The two talk over USB serial.

## Flash layout (merged full-flash image)

| Offset    | Partition  | Size     | Note |
|-----------|-----------|----------|------|
| 0x00000   | bootloader |          | entry 0x403b6328 |
| 0x08000   | partition table |   | 32-byte entries |
| 0x09000   | `nvs`     | 20 KB    | calibration / presets |
| 0x0e000   | `otadata` | 8 KB     | OTA slot selector |
| 0x10000   | `ota_0`   | 1.375 MB | active app, entry 0x40377a0c, rodata 0x42000020 |
| 0x170000  | `ota_1`   | 1.375 MB | OTA standby app |
| 0x2d0000  | `uf2`     | 256 KB   | UF2 dropdown bootloader area |
| 0x310000  | `ffat`    | 960 KB   | FAT filesystem, as shipped |

## Updating vidOS + Mezzz (verified 2026-12-29)

**Release source.** `/opt/.factory/Updater.sh` uses `REPO=teafella/sleepy-docs`
(the old `teafella/VIDOS-release` name now HTTP-301s to repo id `999226408`;
`curl -L` / the GitHub API follow that, so old documentation links still work).
Assets are `VIDOS-linux-arm64.zip` — ~49 MB since 2.5.0 (it was ~205 MB at 2.1.0,
and `release/main.out` shrank from 508 MB to 43 MB, so the media/engine payload
moved out of the zip). Installed version lives in `/opt/VIDOS/version.txt`.

**One command does both updates:**

```sh
ssh pi@192.168.1.54 'sudo /opt/.factory/Updater.sh --force'
```

Flow: check `/releases/latest` → check ≥2 GB free → kill `main.out` → download →
`backup-YYYYMMDD-HHMMSS` in `/opt/VIDOS/backup/` (keeps 3) → extract + verify file
counts → reinstall `vidos.service` and the `vidos-watchdog.timer` → `check_firmware_update`
→ `os/UpdateFirmware.sh` (`esptool.py --no-stub flash_id`, then `write_flash 0x0000
os/h2ctl/Latest.bin`) → restart `vidos`. Log: `/var/log/VIDOS-updater.log` (also
`/tmp/upd*.log` if you redirect). A full run took ~2.5 minutes. `--force` forces
both the OS install *and* the controller flash. Without it, the flash only runs when
the release's `Latest.bin` is newer than the newest bin in the backups.

**Pitfall — the controller flash reports false success.** `UpdateFirmware.sh` only
retries when esptool's output contains the literal string `Could not connect`. If
the port is missing entirely (esptool says "could not open port"), that grep fails,
so the script prints `Flashing Failed! Trying one more time.` followed by
`Flashing Success!` while nothing was written. Confirm the controller separately:
plug it in, then check `log.txt` for `Serial: Opened Serial Port: /dev/ttyACM0`.

**Reflash the Mezzz from a workstation over USB** (Mezzz in ROM download mode,
`/dev/ttyACM0`):

```sh
esptool --port /dev/ttyACM0 --before no-reset --after no-reset flash-id          # sanity
esptool --port /dev/ttyACM0 --before no-reset --after no-reset \
        read-flash 0x0 0x800000 mezzz_full_backup.bin                           # ~30 s, keep it
esptool --port /dev/ttyACM0 --before no-reset --after watchdog-reset \
        write-flash 0x0 MezzzFirmwareV2.0.bin                                   # merged image at 0x0
esptool --port /dev/ttyACM0 --before no-reset --after no-reset \
        read-flash 0x0 0x2FD570 readback.bin                                    # compare sha256 with the file
```

- **`--after hard-reset` does nothing on this chip.** esptool prints
  `Hard resetting via RTS pin...` and the unit stays in the ROM bootloader: no
  USB re-enumeration, no app. `--after watchdog-reset` is the reset that actually
  boots it (verified 2026-12-29).
- `Failed to connect ... No serial data received` on the ACM port means the app
  is running and holding the CDC, not that the board is dead. Boot it into
  Programming Mode (center button held at power-on) or use `watchdog-reset`.
- **Flash the official Mezzz image, not `os/h2ctl/`.** The full dump above is
  your rollback; the vendor image from the login-gated Firmware page is the
  current build (2.9 as of 2026-12-25). Do not use a file from `os/h2ctl/`
  unless you have checked its hash against the vendor page: the copy in a vidOS
  package is behind, and the 2.8.0 one kills the panel on 8 MB units.

- Always `--before no-reset`: in download mode the ROM is already listening, and a
  reset can drop you back into the app (or reboot-loop) mid-handshake.
- The write is hash-verified by esptool itself; the read-back compare is the real proof.
- **`0x0` replaces the whole map including `nvs` (0x9000)** — the merged image
  carries a blank NVS, so the user's saved CC maps / calibration are wiped. The
  vendor's own flow does the same; say so before flashing.
- Live production unit reports **8 MB embedded flash (GD)** via `flash-id`, not the
  4 MB the Feather ESP32-S3 TFT devboard carries. Do not assume 4 MB.
- In ROM download mode it enumerates as `303a:1001 Espressif USB JTAG/serial debug
  unit` (USB MAC `24:ec:4a:22:75:9c` on the 2026-12-29 unit), **not** the
  `239a:811d Adafruit Mezzz` identity the app presents. Same physical unit — the
  descriptor just changes with what is running.
- A 2026-12-29 unit carried a pre-flash app region (`0x10000..0x170000`) with
  sha256 `833da9f2dfd29b3c...`. It matches **none** of `H2CTLV1.5`–`H2CTLV2.8` —
  because it is not an `h2ctl` build at all: it is byte-identical to the app
  region of Sleepy's standalone **`MezzzFirmwareV2.0.bin`**. The unit was on the
  newest official Mezzz firmware, and the vidOS `h2ctl` set is a different
  product/flash-config build. Identify by hash, and check the official image
  before assuming an update is missing.

## Official Mezzz firmware update (docs, verified 2026-12-29)

Docs: <https://docs.sleepycircuits.com/sleepy-docs/mezzz-firmware-and-vidos-patch-notes>
(The old `sleepycircuits.gitbook.io` page is a stale mirror: it stops at 2.0.)

**Releases are login-gated now.** Sign in at <https://shadygram.com> (or the docs
site, same app), open the user pill in the top right, then **Firmware**. Two ways
to install:

- **Flash Firmware** — browser WebSerial flasher (Chrome, Edge, Brave, Arc on
  desktop). Writes the image at **0x0**. After flashing, power-cycle the Mezzz:
  the window reports the running version and offers an optional **IMU
  calibration**.
- **Download .bin** — then flash it at **0x0** with a desktop tool (the command
  block above). No IMU calibration offer this way.

Programming mode is the same either way: hold the **center button** while turning
the unit off and then on. No LEDs light up; the port appears as `303a:1001`.

**Patch ladder:** 2.0.0 (2026-05-14) → 2.6.0 (2026-05-23, IMU per-encoder CC) →
2.7.0 (2026-05-23) → 2.8.0 (2026-06-03, lock on tap) → **2.9 (2026-12-25, Hypno 2
fw 2.5 sync fixes; center-button random off when connected to a Hypno 2)**.

**The public `os/h2ctl/` payload is not the current firmware.** vidOS v2.5.2 (the
newest release on `code.sleepycircuits.com`, 2026-12-25) ships exactly one
controller image, `H2CTLV2.8.bin` == `Latest.bin`, sha256
`2c01bc6882d8e671134ae55ca3837227ce4b6c2cc647c5b6d48e4253b17ed7fc`. That is
2.8.0, and its bootloader block is built for a **4 MB** part (`e9 03 02 2f ...`).
2.9 exists only behind the login. So "latest vidOS" does not imply "latest Mezzz".

**Result of writing 2.8.0 to the 8 MB unit (2026-12-29):** bootloader, partition
table, calibration NVS and otadata untouched; app at `0x10000` hash-verified. It
boots, enumerates as `239a:811d`, and streams `/cv`, `/aux`, `/i2s` — but the
panel is dead: no LEDs, no haptics, no encoder or L/R response (only center
button index 0 and aux channel 2 answer). Roll back with the factory app slice
and the unit is healthy again:

```sh
esptool --port /dev/ttyACM0 --before no-reset --after watchdog-reset \
        write-flash 0x10000 app_factory_ota0_slice.bin
```

**NVS was ruled out:** an app-slot-only write with factory bootloader, partition
table and calibration data reproduced the dead panel exactly, so the failure was
the 2.8.0 build itself, not a wiped NVS.

## v2.9 on the 8 MB production unit (verified working, 2026-12-29)

The 4 MB flash-config theory is **dead**. v2.9 has the same bootloader header as
2.8.0 (`e9 03 02 2f`, flash size code 2) and runs perfectly on the 8 MB unit:
LEDs, haptics, all eight encoders, L and R, center, off the battery. The problem
was 2.8.0 alone.

Facts about the vendor image `Mezzz-v2.9.bin`:

| Field | Value |
|---|---|
| Size | 3,134,448 bytes |
| sha256 | `190b527c…` (downloaded copy) |
| Bootloader header | `e9 03 02 2f` (same as 2.8.0, 4 MB config) |
| Partition table, otadata | identical to the factory dump |
| **NVS 0x9000..0xe000** | **all 0xFF, blank** |
| App 0x10000..0x170000 | sha256 `29ed6298…` |
| Serial at idle | silent (2.8.0 streamed, 2.9 does not) |

**The image blanks calibration if written whole.** `write-flash 0x0` erases
`cal_data`, `cal_mac` (the BLE MAC, also the USB serial string) and
`cal_version`. The vendor's web flasher does exactly that and then offers an IMU
calibration on first boot. If you would rather keep the factory calibration,
splice the NVS block from your own dump:

```sh
python3 - <<'PY'
img = bytearray(open('Mezzz-v2.9.bin','rb').read())
fac = open('mezzz_full_backup_<date>.bin','rb').read()
img[0x9000:0xe000] = fac[0x9000:0xe000]     # keep cal_data, cal_mac, cal_version
open('mezzz_v29_keep_nvs.bin','wb').write(bytes(img))
PY
esptool --port /dev/ttyACM0 --before no-reset --after watchdog-reset \
        write-flash 0x0 mezzz_v29_keep_nvs.bin
```

Then prove the MAC survived: `lsusb -v -d 239a:811d | grep iSerial` should show
the original MAC. If it does, NVS came through intact.

Rollback is always the factory app slice at `0x10000`, or the full 4 MB restore
image (`mezzz_factory_restore_4mb.bin`) at `0x0`.

**Note on what a vidOS package ships:** v2.5.2 carries one controller image,
`H2CTLV2.8.bin` == `Latest.bin`, 3,134,448 bytes, sha256 `2c01bc68…`, which is one
release behind and broken on 8 MB units. Always take 2.9 from the login-gated
firmware page instead.

**Post-update health check:** `cat /opt/VIDOS/version.txt`, `systemctl is-active
vidos`, `pgrep -c main.out`, then `tail /opt/VIDOS/release/log.txt` for
`Display 0: 60.x flips/sec`. `Resources/.system/crash_logs/` gains a
`crash_log_*.txt` auto-save **every 60 s** during normal running — size growth
there is not a crash; look for `Crash log saved to:` in `log.txt` instead.

## BLE interface

- Advertises **`Mezzz`** normally, **`Sleepy Hypno2`** in Hypno Emulation mode.
- **Fully custom 128-bit GATT UUIDs** — no standard BLE-MIDI service, no
  Bluetooth base-UUID tail. UUIDs are stored as binary bytes in the NimBLE
  registration tables; extract by disassembling `ble_gatts_count_cfg` /
  `ble_gatts_add_svcs` and reading the `ble_uuid128_t` arrays.

## MIDI CC map (confirmed from firmware strings)

- **Main/Master → MIDI ch 16**, **Track A → ch 1**, **Track B → ch 2**.
- Boot/probe strings: `APPLYING HYPNO MIDI MAP to channel`,
  `Probing for Hypno`, `Sending Mod Reset For CC:`, `On Hypno Channel`,
  `Hypno mode reset combo`.
- Encoders drive CC 0–61 per channel; mod CC 66–127; IMU gestures map onto mod.

## Presets / modes / combos

- **Presets:** `LOADING MAGENTA USER PRESET` (user 1) / `LOADING TEAL USER
  PRESET` (user 2); center button latches/unlatches a preset page
  (`Unlatched Preset via Center`).
- **Center button:** channel select (Main / A / B) + preset latch.
- **Combos:** `A→B`, `B→A`, `A→Master`, `B→Master`, and Hypno-mode reset.
- **IMU:** LSM6DS (accel+gyro) + LIS3MDL (magnetometer).

## Hardware I/O (drivers)

- **Display:** ST7789V 240×135 TFT (SPI).
- **Input:** 8× haptic encoders (`Initialized Encoder`), center button.
- **Haptics:** haptic motor.
- **DMX:** DMX-512 output driver (`dmx_write_slot`, `dmx_write_offset`).
- **Sensors/peripherals:** ADC1/ADC2, I2C, SPI (flash + TFT), RMT, USB CDC.

## Host integration (vidOS on the Pi 5)

| vidOS layer | Role vs. Mezzz |
|-------------|----------------|
| `main.out`  | Host app; opens `/dev/ttyACM0`, drives the Mezzz over USB serial (replaces upstream `mpv`). |
| `os/esptool/` | Flashes the ESP32-S3 Mezzz over `/dev/ttyACM0`. |
| `os/h2ctl/` | Ships controller firmware: `Latest.bin` plus one `H2CTLV<major>.<minor>.bin` per release (v2.1.0 shipped 1.5–2.8; v2.5.2 ships 2.8 only). |
| `os/UpdateFirmware.sh` | Flashes `os/h2ctl/Latest.bin` with `esptool.py write_flash 0x0000`. Called by `Updater.sh`, not by hand. |
| `/opt/.factory/Updater.sh` | The real updater: GitHub release → download → backup → install → flash controller. See "Updating" below. |
| ~~`CheckForFirmwareUpdates.sh`~~ | **Dead.** `cd ../os/sleepy_binaries` no longer exists; superseded by `Updater.sh`. Legacy `/opt/vidos/` tree only. |
| NDI | `main.out` also emits NDI (`_ndi._tcp`, `hypno2-32f0`). |

vidOS itself is the Sleepy Circuits fork of sen-h/VidOS
(<https://codeberg.org/sen-h/VidOS>) — a buildroot minimal Linux; the Hypno 2
fork replaces the upstream `mpv --playlist` core with `main.out`.
Boot files: `config.txt` (`kernel=Image`, `initramfs rootfs.cpio.lz4`,
`arm_64bit=1`, `gpu_mem=256`, `vc4-kms-v3d`); playback via
`mpv --hwdec=v4l2m2m --drm-* --vo=gpu`.

## Open items (disassembly needed)

1. Custom 128-bit GATT service/characteristic UUIDs (NimBLE registration).
2. USB CDC serial command grammar (is there an Rx parser/command table?).
3. Numeric MIDI CC↔parameter tables.
4. DMX universe / start-address / encoder mapping.
5. IMU gesture → CC mapping.
