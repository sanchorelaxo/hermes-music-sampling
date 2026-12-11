# SpottyTube bridge and playback speed

The `spottytube-ext` browser widget + local HTTP bridge runtime, and the
playback-speed (heard rate → stored file) retime semantics that turn a viewer's
speed choice into a correctly-timed WAV.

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
