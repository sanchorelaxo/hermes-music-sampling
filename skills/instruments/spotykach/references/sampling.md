# Spotykach sampling pipeline — sourcing clips and WAV conversion

The two CLI scripts that get audio onto the card (`scripts/yt_sample.py` and
`scripts/wav_builder.py`), how to source the audio in the first place, and the
pitfalls that cost a download or silently write the wrong tape.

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
