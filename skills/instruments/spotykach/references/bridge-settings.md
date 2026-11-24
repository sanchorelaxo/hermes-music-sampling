# SpottyTube settings surface (bridge stack)

Where every tunable in `~/Documents/git/spottytube-ext` lives, what a settings
GUI may expose, and how a change is applied. Read this before adding, moving
or exposing any knob.

## Hardware-fixed — show read-only in any GUI, never editable

- 48 kHz / stereo / 32-bit float WAV (`wav_builder.SAMPLE_RATE`, `CHANNELS`,
  `PCM_FMT`) plus the plain IEEE-float header tag `0x0003` — firmware contract.
- 42 s max loop (`sample_tool.MAX_LOOP_SECONDS`, mirrored as `MAX_LOOP` in
  `extension/selection.js`).
- Tape chain B G P R T Y x 6 slots (`sk_install.TAPE_ORDER`, `SLOTS_PER_TAPE`).

## Tunables map

| Area | Where | Defaults | Apply scope |
|---|---|---|---|
| Countdown UI | `extension/selection.js` | `DANGER_SECONDS=5`, `FLASH_MS=500`; exported on `window.SpottySelection` | UI (content script) |
| Speed slider | `extension/speed.js` | `MIN_SPEED=0.25`, `MAX_SPEED=2`, `STEP=0.05`, `DEFAULT_SPEED=1` | UI + backend (duplicated!) |
| Backend speed guard | `tools/sample_tool.py` | `MIN_SPEED=0.25`, `MAX_SPEED=2.0` (`validate_speed`) | live |
| Widget gestures/polls | `extension/content.js` | `LONG_PRESS_MS=550`, `POLL_MS=1200`, `POLL_LIMIT_MS=16min`, `RATE_MS=500`, status refresh 20 s | UI |
| Bridge fetch | `extension/background.js` | `BASE=http://127.0.0.1:8765`, `TIMEOUT_MS=15000` | UI |
| Install defaults | `tools/sample_tool.py` | `DEFAULT_TAPE="B"`, `DEFAULT_CACHE=~/.hermes/cache/spotykach`; CLI already has `--mode/--deck/--tape/--transport/--speed/--card/--cache-dir/--archive-dir` | live |
| Download quality | `sample_tool.fetch_source()` | yt-dlp `-f bestaudio` hardcoded; cut is fixed pcm_f32le/48k/stereo | live |
| Bridge env | `spottytube_bridge.py` main | `SPOTTYTUBE_PORT`, `SPOTTYTUBE_TOOL`, `SPOTTYTUBE_TOKEN` — parsed into argparse defaults at startup only | restart (port) / live-able (tool, token via server attrs) |
| USB link | `tools/sk_usb.py` | `SPOTTY_USB_PORT` (read per call — live), `REQUEST_TIMEOUT=5.0`, `UPLOAD_DATA_TIMEOUT=4.0`, `MAX_UPLOAD_RETRIES=5` | live via child env |
| Install transport | `tools/sk_install.py` | `USB_TIMEOUT=20.0`; `open_transport(preferred, card_root, archive_dir)` already parameterised | live |
| Device config.txt | `tools/wav_builder.py` (repo copy) | `CONFIG_DEFAULTS`/`CONFIG_RANGES`/`write_config()` cover all 7 manual keys (`mid_ch_a/b` 1-16, `mid_ps_a/b`, `pre_load`, `slc_mn_a/b` 0/1) — verified against the Notion manual | device (write `SK/config.txt` when a card is mounted) |

Extension-side state persists under the `chrome.storage.local` key
`spottytube`: `{mode, collapsed, left, top, speed, snap, player}`.

## Pitfalls

- Speed limits exist twice (`speed.js` and `sample_tool.py`): move both or the
  slider offers rates the tool rejects.
- Bridge env vars become argparse defaults at startup: a settings save that
  only rewrites the environment does nothing to a running bridge. Apply to the
  server object (token), to the child-process env (tool path, USB port), or
  mark the value "applies on restart" (port).
- Bump/append lives in the main modal AND in `chrome.storage.local`
  (`ui.mode`): moving it to settings means migrating that stored key, not just
  adding a new one.
- config.txt is SD-card-only (no USB command for it): store values in host
  settings and write `SK/config.txt` when a card is mounted; the unit reads it
  only at boot (card inserted before power-on).

## Manual verification recipe

The Notion manual is one ~48k-char page. web_extract the BASE URL (the
`?pvs=`/`#anchor` fragments select nothing server-side), then grep the saved
full-text file (`~/.hermes/cache/web/tsemah.notion.site-*.md`) for the section
name, e.g. `config.txt`.

## Settings redesign shape (proposed; user filters candidates first)

- One source of truth on the bridge host: a `tools/settings.py` schema module
  (key, type, default, range, section, apply-scope) + JSON under
  `~/.config/spottytube/`.
- Bridge grows `GET /settings` (open, localhost-only) and `POST /settings`
  (token-protected like `/sample`); POST validates against the schema,
  persists, applies live values (server token, child env), and rewrites
  `SK/config.txt` when a card is mounted and device keys changed.
- Tool modules read settings instead of module constants; the constants become
  the schema defaults; CLI flags still override settings so tests and manual
  runs keep working.
- Extension renders the settings panel from the schema (adding a setting later
  is backend-only); gear button in the widget header; Save = POST, Cancel =
  discard edits; UI-scope values cached in `chrome.storage.local` so the
  widget still behaves with the bridge down.
