# Mezzz Wireless Controller - Reference (firmware 2.9)

Handheld controller for the Hypno 2 and vidOS, from Sleepy Circuits. 8 haptic encoders around
a center button, an IMU, BLE MIDI, and a USB serial link that vidOS reads.

- **Current firmware: v2.9** (2026-12-25). Units ship with **v2.0.0** and are usually several
  releases behind.
- **Patch notes:** <https://docs.sleepycircuits.com/sleepy-docs/mezzz-firmware-and-vidos-patch-notes>
- **Manual:** <https://docs.sleepycircuits.com/sleepy-docs/mezzz-manual> (PDF is still 1.4 and
  predates the 2.6+ combos)
- **Releases are login-gated** on shadygram.com / docs.sleepycircuits.com: user pill top right,
  then Firmware, then "Flash Firmware" (WebSerial, Chrome class browser) or "Download .bin".

## Firmware timeline, and what each release changed for the user

| Version | Date | What changed |
|---|---|---|
| 2.0.0 | 2026-05-14 | Official controller firmware for legacy iOS vidOS; Hypno 2 sync echo on MIDI channel switch |
| 2.6.0 | 2026-05-23 | IMU drives per-encoder CC on all three axes (quaternion swing-twist, no gimbal lock). New combo set. Saved axis maps reset on upgrade |
| 2.7.0 | 2026-05-23 | IMU axis maps are **per MIDI channel**; LEFT+RIGHT+CENTER no longer toggles the IMU lock as a side effect; page nav sends raw off-by-one values so a host can wrap to its own page count; init-channel reset broadcasts CC 0 across 0..127 |
| 2.8.0 | 2026-06-03 | Lock on **tap** instead of lock on hold |
| 2.9 | 2026-12-25 | Hypno 2 fw 2.5 sync fixes; center-button random is switched off while connected to a Hypno 2 |

Do not judge a Mezzz by an old image bundled inside a vidOS release: the `os/h2ctl/Latest.bin`
in the Hypno 2 package can be a release or two behind, and on an 8 MB production unit the 2.8.0
build left the panel dark. 2.9 flashes and runs correctly. See
[firmware.md](mdc:references/firmware.md) for the verified procedure.

## Combos (2.6 and later)

| Gesture | Result |
|---|---|
| Encoder tap | Reset that CC to 63 (center) |
| LEFT short tap | Previous page |
| RIGHT short tap | Next page (raw off-by-one value; the host wraps) |
| LEFT long hold | Channel down |
| RIGHT long hold | Channel up |
| Quick tap LEFT + RIGHT, no encoder | Toggle IMU lock (older builds: red center LED when on) |
| Hold LEFT + RIGHT, tap an encoder | Cycle that encoder's IMU axis through X, Y, Z, off |
| Hold center + turn a knob | Settings menu (haptics, LED brightness, engine resolution scale) |
| Hold center + tap a side button | Program change up or down |
| Hold 2 neighbouring encoders, then tap encoders | Send the Hypno-style preset notes (48 of them) |
| Center tap | Map overlay on screen; when a Hypno 2 is connected the center random is disabled in 2.9 |

With IMU lock on, the inner LED ring shows live R/G/B fill bars per mapped axis. CC wraps past
full swing.

## The IMU, in practice

Per encoder, per MIDI channel, an axis is assigned (X, Y or Z) or off. Tilt the unit and that
encoder's CC moves. Because it is per channel and per axis, one tilt can drive up to eight
different parameters if you want, or just one.

Two things bite:

- Mappings are saved in NVS and **reset on some upgrades** (2.6 changed the struct). Re-arm after flashing.
- On the Hypno 2 the page/channel it lands on decides which parameter moves, so set the map with the Hypno 2 already on the track you want.

## What a Mezzz sends, in order of preference

1. **BLE MIDI** to the Hypno 2 (Settings > Bluetooth > pair), with Hypno mode mirroring the
   Hypno 2's LEDs and the Hypno's MIDI channel auto-detected by a note-off chirp and echo.
2. **USB serial to vidOS** on the Hypno 2 over `/dev/ttyACM0` at 115200 8N1. The wire carries a
   simple line protocol rather than MIDI: `/cv <ch> <val>`, `/aux <n> <val>`, `/bt <idx> <state>`,
   `/tr <idx> <val>`, `/enc <idx> <dir> <float>`, `/i2s <a> <b> <c> <d>`.
3. **Wired MIDI** through the USB port to other instruments, non-Sleepy gear included.

Serial output is not a reliable health signal: v2.0.0 and v2.9 are silent at idle, while the
2.8.0 build streamed `/cv` and `/i2s` continuously. Judge the unit by its panel, haptics and
response, not by whether the port prints.

## Hardware notes (production 8 MB units)

- ESP32-S3, 8 MB GD flash on production boards; the Feather ESP32-S3 TFT reference board in the
  same firmware family has 4 MB. Sleepy calls the firmware "H2ctl".
- Arduino-ESP32 on ESP-IDF v4.4.5, NimBLE.
- USB IDs: **303a:1001** in the ROM bootloader (programming mode), **239a:811d** when the app runs.
- The BLE MAC doubles as the USB serial string, `24:ec:4a:22:75:9c` on this unit. It lives in
  NVS as `cal_mac`, alongside `cal_data` and `cal_version`. A stock 0x0 flash of a vendor image
  blanks NVS and loses all three.
- Encoders are APA102 ring LEDs plus a DRV2605 haptic driver; a `HARDWARE ERROR: HAPTICS NOT
  INITIALIZED` string in a build means the haptic init failed, and the usual cause is a damaged
  or wrong-board build, not the hardware.

## Firmware update, short form

1. Sign in, choose v2.9, "Download .bin".
2. Splice the factory NVS back into the image (or accept a calibration and MAC reset and
   recalibrate after).
3. Programming mode: hold the center button while switching the unit off and then on. No LEDs,
   but the port appears as 303a:1001.
4. `esptool --port /dev/ttyACM0 --before no-reset --after watchdog-reset write-flash 0x0 <image>`
5. Confirm the MAC in `lsusb -v` is unchanged, then test panel, haptics, L/R and encoders.

Full procedure, verification, rollback and the exact image facts:
[firmware.md](mdc:references/firmware.md)

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| No serial port at all | Not in programming mode, or a charge-only cable. Hold center while powering on, use the included data cable |
| Port visible, no data | Normal in 2.0 and 2.9. Check the panel instead |
| Panel dark after a flash | Roll the app slot back to the factory build, then use a newer vendor image; the 2.8.0 build in the vidOS bundle does this on 8 MB units |
| Haptics dead, panel alive | IMU or haptic calibration lost. The web flasher offers IMU calibration on first boot after a flash; do it |
| Center button turns random off by itself | Fixed in 2.9 |
| Encoders jump two pages | Known 2.6 behaviour; 2.7 changed page nav to raw off-by-one |
| IMU does nothing after upgrading | NVS axis maps were reset by the upgrade. Re-arm axis per encoder |
