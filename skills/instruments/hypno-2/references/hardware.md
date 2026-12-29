# Hypno 2 — Hardware & Spec Reference

## Spec Table

| Spec | Value |
|------|-------|
| Year | 2024 |
| Model | Hypno 2 (2nd generation) |
| Dimensions | 4.5" × 4.5" × 2" (114.3 × 114.3 × 50.8 mm) |
| Processor | Raspberry Pi 5 (active cooler) |
| Display | 800×480 capacitive touchscreen (internal UI only) |
| Storage | 250 GB M.2 SSD (user-upgradeable to 1 TB+) |
| Power | USB-C (use official Pi5 PSU) |
| Video Out | 2× micro HDMI (only 1 active at a time, 1080p) |
| Video In | USB UVC (webcams, capture cards), NDI network video |
| Audio In | Built-in mic, AUX line-level (3.5 mm), USB audio devices |
| Audio Out | HDMI audio, USB audio interfaces, NDI |
| CV Inputs | 4× 0–5 V unipolar (Eurorack compatible) |
| Clock Inputs | 2× trigger inputs (64 ppqn BPM readout) |
| USB Host | 3× USB-A (drives, MIDI controllers, cameras, capture cards) |
| Networking | Ethernet, Wi-Fi, Bluetooth (BLE MIDI Central + Peripheral) |
| Price | $1,499 USD |

## Patchbay (Rear Panel)

| Jack | Type | Notes |
|------|------|-------|
| USB-C Power | Power in | Use official Pi5 adapter |
| micro HDMI 0/1 | Video out | Only 1 active at a time, 1080p |
| CV 1–4 | 3.5 mm TS | 0–5 V unipolar Eurorack input |
| Clock/Trig 1–2 | 3.5 mm TS | 64 ppqn BPM readout |
| AUX | 3.5 mm TRS | Line-level audio input |
| Ethernet | RJ45 | Network (updates, NDI, SMB) |
| USB-A × 3 | USB host | Drives, MIDI, cameras, capture cards |

## Desktop Mode

Settings → "Go to Desktop" switches to Raspberry Pi OS. Return via VIDOS desktop shortcut.

### Hardware Keyboard/Mouse Remapping

| Control | Action |
|---------|--------|
| Left encoder (turn) | Mouse X |
| Center encoder (turn) | Mouse scroll wheel |
| Right encoder (turn) | Mouse Y |
| Left encoder (tap) | Right click |
| Center encoder (tap) | Middle click |
| Right encoder (tap) | Left click |
| Left button | ESC |
| Center button | SPACE |
| Right button | ENTER |
| Left + Right buttons | F11 (fullscreen toggle) |

## Settings Pages

Gear icon, top left. Tabs run System, Video, Audio, Network, Bluetooth, MIDI, Storage, Cloud.

| Tab | Key Controls |
|-----|-------------|
| System | Firmware version (turns into an Update button when one is available; `v2.5.2` on a current unit), date/time, storage usage, Offline Record, Assignment Popup, Web Search, "Go to Desktop", "Expand Filesystem" |
| Video | HDMI resolution (detected from the display), render scale and the auto optimizer |
| Audio | Output device enable/disable per HDMI port and USB device, input selection |
| Network | Wi-Fi ON/OFF, scan, connect with on-screen keyboard |
| Bluetooth | ON/OFF, pair MIDI controllers |
| MIDI | Per-device In/Out toggles, sync, Bluetooth Peripheral, MTC follow/send and frame rate, MIDI Clock with Song Position |
| Storage | Samba ON/OFF (smb://hypno2.local), USB drive list |
| Cloud | Sleepy Cloud sign-in, download and upload of media, downloads show progress on the blue edge bar |

## Clock / BPM (Global)

Access by tapping BPM value in top-right corner.

| Encoder | Parameter | Values |
|---------|-----------|--------|
| Left | BPM | Internal tempo (shows "ext" when following an external clock) |
| Center | SRC (source) | OFF, INT, EXT (MIDI clock), CLK (analog jack), LNK (System Link) |
| Right | LEN (length) | Sequence length for clock-synced recording, default 4 |

When Channel 1 or 2 is selected: Left sets that channel's BPM, Center is **SYNC** (match the
master tempo, or half/double, whichever is nearest), Right is **MODE** (VARISPEED changes pitch
with speed, STRETCH keeps it).

## File Format Support

| Type | Formats | Notes |
|------|---------|-------|
| Image | JPEG (EXIF orientation), PNG (alpha), BMP, GIF, WebP, SVG | SVG cached at several scales |
| Video | MP4 (H.264/H.265), MOV, WebM, MKV, AVI | **Load plays straight away**; Decode is optional and gives the fastest scrubbing and reverse, tall video is scaled to 720 |
| Audio | WAV, MP3, OGG, FLAC | Extracted from a video automatically on first load |
| 3D model | OBJ, STL, GLB, glTF | Shown in the channel colour; file textures, materials and animation ignored; very dense models load reduced |
| Terrain | .terrain | Stock set plus your own; water, seasons, fog |
| Sky | JPG, PNG, WebP, HDR, EXR, .sky | 2:1 panorama or a 6-face cube as cross or strip; `.sky` is a small JSON naming a sky and its knob start values |
| Material | folder with `material.json` + `colour_1024.jpg` (and optional height, normal, rough, ao) | Worn by models, 3D text, particles, flat pictures |
| Font | TTF, OTF, TTC | Loading one starts a 3D Titler on the channel |
| Shader | .frag (GLSL), .fs / .isf (ISF) | GLSL has a live editor; ISF builds its knobs from INPUTS |
| Text | TXT, MD, JSON, LOG, code files | View with syntax highlighting; MD renders; PDF too |
| Preset | .json | Main presets in `Presets/`, channel presets in `Presets/channel/` |
| Recording | .mov (live), .vperf (offline), .mp4 (export) | `Recordings/`, `Recordings/Offline/`, `Recordings/Export/` |

## Storage layout (verified on a 2.5.2 unit)

`/home/pi/Documents/VIDOS-Resources/` holds `Videos`, `Shaders`, `Presets` (with `channel/`),
`Recordings` (with `Offline/`, `Export/`), `Screenshots`, `Timelines`, `Library`, `Downloads`.
Screenshots are saved with the right encoder. USB drives mount automatically but media on them
has to be moved onto the Hypno 2 before a channel will load it (shaders, presets, models and
skies load straight from a drive).

## Playback Modes

| Mode | Behavior |
|------|----------|
| Loop | Continuous repeat |
| One-Shot | Play once, stop on final frame |
| Bounce | Alternate forward/reverse |
| Random | Select next video randomly from directory |
| Next/Previous | Linear advance |
| Walk | Randomly pick next or previous |
| Shuffle | Randomize full directory order |

Each channel has independent playback mode. Change via mode button on home screen.