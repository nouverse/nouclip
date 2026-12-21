---
name: nouclip
description: CLI video clipping, hook-first multi-range timelines and skip windows (splice several ranges in any order, cut out bumpers, re-time subtitles without re-transcribing), universal aspect reframing (9:16, 1:1, 4:5), YouTube captions before Whisper transcription, timed transcripts for summarizing a video or YouTube link, kinetic subtitle burning, typography presets, silence trimming, BGM ducking, dependency checks, installation and update workflows using NouClip CLI.
---

# NouClip — Agentic Video Clipper & Shorts Engine Skill

Operational instructions and procedures for checking prerequisites, installing and updating nouclip, clipping videos, splicing hook-first timelines and skipping bumpers, reframing aspect ratios, reading YouTube captions or transcribing with Whisper, getting timed transcripts to summarize a video, applying typography presets, trimming silence, mixing ducked BGM, and burning kinetic subtitles using the `nouclip` CLI.

---

## 🛠️ Step 0: Verification & Self-Installation (For Agents)

Before running clipping commands, verify that required host binaries are present on the system.

### 1. Check if `nouclip` is Installed
```bash
nouclip --version
```

If `nouclip` is **not found** (`command not found` or `ENOENT`), install it using one of the following methods:

- **Option A (Package Managers — Recommended & Fastest):**
  Check if `bun`, `npm`, or `pnpm` is available on the machine:
  ```bash
  # Using Bun (Fastest)
  bun add -g nouclip

  # Using npm
  npm install -g nouclip

  # Using pnpm
  pnpm add -g nouclip
  ```

- **Option B (One-Line Standalone Script for Linux & macOS):**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/nouverse/nouclip/main/install.sh | bash
  ```

- **Option C (Direct GitHub Releases Binary Download):**
  ```bash
  # Linux (x86_64)
  curl -fsSL https://github.com/nouverse/nouclip/releases/latest/download/nouclip-linux-x64 -o /usr/local/bin/nouclip && chmod +x /usr/local/bin/nouclip

  # macOS Apple Silicon (arm64)
  curl -fsSL https://github.com/nouverse/nouclip/releases/latest/download/nouclip-darwin-arm64 -o /usr/local/bin/nouclip && chmod +x /usr/local/bin/nouclip

  # macOS Intel (x86_64)
  curl -fsSL https://github.com/nouverse/nouclip/releases/latest/download/nouclip-darwin-x64 -o /usr/local/bin/nouclip && chmod +x /usr/local/bin/nouclip

  # Windows (PowerShell)
  Invoke-WebRequest -Uri "https://github.com/nouverse/nouclip/releases/latest/download/nouclip-windows-x64.exe" -OutFile "$env:LOCALAPPDATA\Microsoft\WindowsApps\nouclip.exe"
  ```

### Updating `nouclip`

There is no self-update command: update the same way it was installed. Find out which from where it lives:

```bash
command -v nouclip        # ~/.bun/bin → bun · the npm global prefix → npm · /usr/local/bin → standalone
nouclip --version         # before and after, to confirm
```

```bash
bun add -g nouclip@latest          # installed with Bun
npm install -g nouclip@latest      # installed with npm
pnpm add -g nouclip@latest         # installed with pnpm
# Standalone binary: re-run the installer — it always fetches the latest release
curl -fsSL https://raw.githubusercontent.com/nouverse/nouclip/main/install.sh | bash
```

Update when a flag in this document is rejected as unknown (`error: unknown option`): the installed nouclip is older than these instructions — `--timeline` / `--skip`, the `stitch` command, `--captions`, and YouTube links on `transcript` and `highlight`, are recent.

### 2. Check & Install System Dependencies (`ffmpeg` & `yt-dlp`)
Check if installed:
```bash
ffmpeg -version
yt-dlp --version
```

If missing, install per host OS:
- **macOS:** `brew install ffmpeg yt-dlp`
- **Ubuntu/Debian:** `sudo apt update && sudo apt install -y ffmpeg && pip install yt-dlp`
- **Arch Linux:** `sudo pacman -S ffmpeg yt-dlp`
- **Windows:** `winget install Gyan.FFmpeg yt-dlp`

---

## 🔍 Introspection & Storage Discovery

NouClip is agent-friendly. Before re-downloading or re-processing, always inspect the workspace:

```bash
# Discover storage paths and existing assets in JSON
nouclip info --json

# List specific asset collections
nouclip list downloads --json
nouclip list transcripts --json
nouclip list segments --json
nouclip list output --json
```

Workspace resolution order: `NOUCLIP_WORKSPACE_DIR` → a `.nouclip/` directory in the current working directory → `~/.nouclip/`. Running from a project that has its own `.nouclip/` therefore keeps artifacts local, so always confirm the active paths with `nouclip info --json` before assuming `~/.nouclip/`.

Default workspace is `~/.nouclip/`:
- `~/.nouclip/downloads/` — Cached raw source/YouTube videos (never re-downloaded if present).
- `~/.nouclip/transcripts/` — Whisper JSONs (`*.whisper.json`) and ASS scripts (`*.ass`).
- `~/.nouclip/segments/` — Cut raw segments, trimmed videos, and reframed MP4s.
- `~/.nouclip/output/` — Final rendered videos with burned subtitles & mixed BGM.

---

## 💬 YouTube Captions First (`--captions`)

For a YouTube link, `auto`, `transcript` and `highlight` read the video's own captions **before** sending any audio to Whisper. Captions cost nothing, need no STT endpoint, and cover the whole video without downloading it.

Which track is used, in order:
1. **Uploaded captions** in `--lang` — written by a person; timed per line, so word timing is estimated.
2. **YouTube's speech recognition** in `--lang` (the `<lang>-orig` track) — timed per word.
3. Otherwise **Whisper**. An automatic *translation* is never used — it is not what was said.

The log says which it took: `Using YouTube captions (uploaded | YouTube speech recognition, track …, per-word timing | timing estimated per line)`. An uploaded track in a language other than the spoken one is a translation — fine to read, but the words will not match the speech word for word.

- `--captions auto` *(default)*: captions when usable, Whisper otherwise.
- `--captions only`: captions or fail — use when no Whisper endpoint is configured.
- `--captions off`: always Whisper — use when the captions are known to be poor.

**Always pass `--lang` as the language actually spoken** (`en` for an English video). It defaults to `id`, and asking for `id` captions on an English video finds none (or a translation).

---

## 📝 Summarizing a Video or YouTube Link

nouclip does not summarize — **you do**, from its timed transcript. No LLM key is needed for this.

```bash
# A YouTube link: its captions when it has them — nothing is downloaded
nouclip transcript "https://youtu.be/EXAMPLE_ID" --lang en -f txt -o /tmp/talk.txt

# Only part of it (times then start at zero)
nouclip transcript "https://youtu.be/EXAMPLE_ID" --lang en --range 10:00-25:00 -o /tmp/part.txt

# A local file: transcribed with Whisper
nouclip transcript ./meeting.mp4 --lang id -o /tmp/meeting.txt
```

The TXT is paragraphs like `[04:33 -> 04:52] …`. Then:
- **Read it in parts on a long video** — a two-hour podcast is ~150k characters. Search it for what the person asked about rather than reading it top to bottom when they want one topic.
- **Put timestamps on everything**: chapters as `[mm:ss] title`, so the person can jump there — and so a follow-up "clip that part" has its range ready for `nouclip auto --range`.
- **Say where the words came from** — uploaded captions, YouTube's recognition, or Whisper — and that names and numbers in a machine transcript can be misheard; quote them as written.
- **Only what was said.** A transcript has no picture: do not describe what is on screen, and say so if the question is about visuals.
- **Write the summary in the person's language**, whatever the video's is.
- For "the best moments" rather than a summary, `nouclip highlight <link> --lang en` scores them from the same words.

---

## ⏱️ Timestamp & Range Syntax

NouClip accepts human, timestamp, and second ranges:
- **Ranges:** `--range 13:25-14:50` or `--range 01:20..02:15` or `--range 45-75`
- **Explicit From/To:** `--from 13:25 --to 14:50` (or `--start 13:25 --end 14:50`)
- **Duration:** `--from 13:25 --duration 45s` (or `--start 805 --duration 45`)
- **Several ranges, in play order:** `--timeline "1:30-1:35 + 0:00-0:15 + 0:25-0:50"` (separators `+`, `;` or `,`; every range needs an end)
- **Windows to cut out:** `--skip "0:06-0:14, 1:10-1:20"` (alias `--exclude`), next to `--range` or `--timeline`
- **Formats accepted:** `MM:SS` (`13:25`), `HH:MM:SS` (`01:13:25`), human units (`1h30m`, `13m25s`, `45s`), and raw seconds (`85.5`).

---

## 🧩 Hook-First Timelines & Skip Windows (`--timeline` / `--skip`)

A short rarely plays in source order: the punchline goes first, then the setup, and the channel bumper or sponsor read in between is cut. `auto`, `cut` and `stitch` take these flags on top of `--range`:

- `--timeline "<A> + <B> + <C>"` — the ranges to keep, **in the order they should play**. `1:30-1:35 + 0:00-0:15` plays the hook from 1:30 first. Alias: `--ranges`.
- `--timeline-file tracks.json` — the same as JSON, for manifests you write yourself: `[{ "start": "01:30", "end": "01:35", "tag": "hook" }, { "start": "00:14", "end": "00:50", "tag": "main_body" }]` (`end` or `duration`; times in any accepted form; `tag` is only for the log).
- `--skip "<X>, <Y>"` — windows to cut out of whatever was selected. `--range 0:00-1:30 --skip 0:06-0:14` keeps 0:00-0:06 and 0:14-1:30. Alone, it applies to the whole file. Alias: `--exclude`.

**Find the segments first.** Timestamps come from the transcript, not from guessing: `nouclip transcript <url> --lang en -f txt` gives `[mm:ss -> mm:ss]` paragraphs; pick the hook (the punchline or the strongest claim), the setup, and the payoff from those times, and leave applause or a pause out with `--skip`.

What happens, so you can explain it:
- The segments are spliced in **one ffmpeg pass** with frame-accurate seeks and a 30 ms fade on either side of every junction (no click). The result is always re-encoded.
- A **YouTube link downloads only the window spanning the segments** (earliest start to latest end), not the whole video. A hook from the last minute plus a setup from the first still spans nearly all of it — expect that download, it is cached for the next edit of the same video.
- **Subtitles follow the new timeline without a second transcription**: YouTube captions are re-timed onto the spliced clip, words outside the segments are dropped, and a caption never spans a cut. When Whisper runs, it simply hears the spliced clip.
- A timeline that resolves to one continuous range behaves exactly like `--range`. `--timeline` cannot be combined with `--range`/`--start`/`--end`/`--duration` — list every range in the timeline.
- Output names carry the segments: `<name>_90s-95s+0s-6s+14s-50s_short.mp4`.

```bash
# Hook first, then setup, then the payoff — one command, draft for review
nouclip auto "https://youtu.be/EXAMPLE_ID" --lang en \
  --timeline "1:30-1:35 + 0:00-0:15 + 0:25-0:50" --style hormozi --draft

# Keep the first 90 seconds minus the bumper
nouclip auto podcast.mp4 --range 0:00-1:30 --skip 0:06-0:14 --draft
```

### `stitch`: the splice as a primitive

When a clip was already transcribed (its `.whisper.json` exists) and only the edit changes, do not transcribe again — stitch and re-time:

```bash
nouclip stitch podcast.mp4 \
  --timeline "1:30-1:35 + 0:00-0:15" \
  --subtitles ~/.nouclip/transcripts/podcast.whisper.json \
  -o stitched.mp4 \
  --output-subtitles stitched.whisper.json

nouclip subtitle stitched.mp4 --sub stitched.whisper.json --style standard -o final.mp4
```

The `--subtitles` JSON must be timed against the **source** video's clock (the one you are stitching). The re-timed JSON records the `timeline` it came from and tags every word with its segment, so `nouclip subtitle` ends a caption at every cut.

---

## 🎨 Typography Presets (`--style`)

NouClip includes 5 built-in typography presets:
- `--style standard`: Clean, static phrase/sentence-based typography (Arial, 50px, bold outline, balanced 2-line wraps) without per-word karaoke highlighting. **Essential for translated videos, international podcasts, or educational content** where rapid single-word karaoke jumping creates cognitive clash and breaks compound phrases.
- `--style hormozi`: High-energy all-caps (Arial Black, 70px), electric neon green highlight (`&H0000FF00`), pop scaling 118%, thick 6px outline.
- `--style storyteller`: Clean natural-case (Arial, 54px), soft cyan highlight (`&H0050E3C2`), refined 3px outline.
- `--style cinematic`: Elegant all-caps wide-tracking (Trebuchet MS, 58px, spacing +4), golden amber highlight (`&H0000A5FF`).
- `--style default`: Classic all-caps (Arial Black, 62px) with yellow highlight (`&H0000FFFF`).

Each preset carries its own font size. `--font-size`, `--primary-color` and `--highlight-color` are overrides: pass them only to deviate from the preset, otherwise leave them out so the preset renders as designed.

---

## 🌐 Agent Translation & Localization Workflow (For AI Agents)

When clipping foreign-language videos (e.g. English audio for an Indonesian audience):

1. **Why not raw machine translation?**
   YouTube auto-translate or raw machine translation is literal, awkward, preserves verbal filler ("Anda tahu", "fakta bahwa"), and chops compound phrases unnaturally (e.g. "pakar rantai" on line 1 and "pasokan" on line 2).

2. **The Agent-as-Translator Pattern**:
   nouclip does not need an external translation API or LLM key — **you (the AI Agent) are the LLM**.
   - Step 1: Export timed transcript JSON for the clipped range:
     ```bash
     nouclip transcript "<videoOrUrl>" --lang en --format json --range 13:25-14:10 -o /tmp/raw_transcript.json
     ```
   - Step 2: Read `/tmp/raw_transcript.json` with the `read` tool.
   - Step 3: Localize and translate the dialogue into natural, engaging spoken language (e.g. conversational Indonesian). Keep the sentence timestamps (`start`, `end`) intact and map the words or phrases.
   - Step 4: Write the translated JSON or compile an ASS script:
     ```bash
     nouclip subtitle ./clipped.mp4 --sub /tmp/translated.json --style standard -o ./final.mp4
     ```
   The `standard` preset will automatically balance line lengths, split clauses at punctuation, and hold each phrase stationary for 2–3 seconds so viewers can easily read and comprehend.

### 💡 Language Matching vs. Subtitle Style Rule (Agent Guidance)

When deciding which `--style` to apply:

- **Same Language (Audio matches subtitle language)**:
  - *Examples:* English audio with English captions, or Indonesian audio with Indonesian captions.
  - **Use Kinetic presets** (`default`, `hormozi`, `storyteller`, `cinematic`). Active per-word pop animations work effectively because the viewer's eyes and ears process the exact same spoken words synchronously.

- **Cross-Language / Translated Subtitles (Audio differs from subtitle language)**:
  - *Examples:* English audio with Indonesian translated subtitles.
  - **Recommended default:** `--style standard` (calm, static 2-line wraps held steady for 2–3s).
  - **If Kinetic subtitles are explicitly requested for translated videos (Acoustic Anchor Protocol)**:
    - **Never linearly interpolate:** Do not divide total sentence duration evenly across translated words. Grammatical word-order shifts and pauses will cause severe subtitle drift.
    - **Acoustic Speech Burst Mapping:** Inspect Whisper/ASR word timestamps to find vocal pauses and silence gaps (`>0.3s`). Chunk the translated text into short phrases (3–6 words) matching each vocal cluster.
    - **Punchline Intonation Locking:** Lock key translated emphasis words (e.g. "BERLAWANAN", "KEBALIKANNYA", "TIDAK ADA LAGI") to the exact millisecond when the speaker raises their pitch or delivers rhetorical punchlines.
    - **Always enforce `--no-scale`:** Eliminate vertical line-height jitter so text remains rock solid.

### 🛑 Eliminating Subtitle Jitter (`--no-scale`)

- In libass (FFmpeg ASS subtitle engine), pop scaling (`\fscx\fscy`) can cause noticeable vertical line jumping and stutter on bottom/center-aligned multi-word lines as word scales fluctuate during font transforms.
- **Solution:** Pass `--no-scale` (available on `nouclip auto` and `nouclip subtitle`). This locks font scaling strictly at 100% and uses pure color-transition highlighting (`#FFFF00` yellow active, `#FFFFFF` white inactive), keeping subtitles rock-solid and stable.

---

## ⚡ Cache Overwrite & Forced Processing (`--force`)
- By default, `nouclip` caches YouTube downloads in `~/.nouclip/downloads/`.
- Pass `--force` on `nouclip auto` or `nouclip download` to bypass the cache and force a fresh download and cut.

---

## ✂️ Silence & Pause Trimming (`--silence-trim`)

- Automatically detects silent pauses between spoken words using Whisper word timestamps (`--silence-gap 0.6` by default).
- Excises silent gaps and concatenates video seamlessly with FFmpeg.
- Automatically recalculates and frame-shifts subtitle `.ass` timestamps so captions stay 100% aligned with the trimmed video.

---

## 🎵 Background Music & Sidechain Ducking (`--bgm`)

- `--bgm <path>`: Background music track to loop and mix with video audio.
- Auto sidechain ducking: BGM volume automatically attenuates when speech is detected and gently rises back up during silence.
- `--bgm-volume <volume>`: BGM volume factor (default: `0.10`).
- `--no-ducking`: Disables sidechain compression for constant volume mixing.

---

## 📐 Aspect Ratios & Framing Modes

| Preset | Target Resolution | Description |
|---|---|---|
| `9:16` *(default)* | 1080x1920 | TikTok, YouTube Shorts, Instagram Reels |
| `1:1` | 1080x1080 | Instagram Feed, Square Video |
| `4:5` | 1080x1350 | Instagram Portrait Feed |
| `16:9` | 1920x1080 | YouTube Horizontal, Widescreen |
| `4:3` | 1440x1080 | Classic standard definition |

### Framing Styles (`--mode`)
- `--mode blur` *(default, or `--blur`)*: Scales and heavily blurs background video, overlays clean centered foreground. Ideal for podcasts and screen-shares.
- `--mode center` *(or `--center`)*: Full-bleed zoom and center crop to fill the entire target canvas.
- `--mode pad`: Letterbox / pillarbox with black padding bars.
- `--mode stretch`: Scales directly without maintaining source aspect ratio.

---

## ✍️ Staged & Draft Review Workflow (MANDATORY FOR AI AGENTS)

> **⚠️ STRICT DIRECTIVE FOR ALL AI AGENTS:**
> 1. **ALWAYS use `--draft` (or `--no-burn`) on `nouclip auto` and video clipping.** Never run a blind end-to-end burn in one step.
> 2. **ALWAYS inspect and edit the intermediate `.ass` transcript** to fix typos, acronyms, or styling before rendering.
> 3. **MANDATORY USER CONFIRMATION:** Always present the draft cuts, summary, and transcript snippet to the user, and **WAIT for explicit user approval before triggering the final render/burn**.

AI Whisper STT can mishear proper nouns, brand names, or slang. The staging protocol guarantees zero hallucinated/typo subtitles:

### Step 1: Generate Segment & Subtitle Draft
```bash
nouclip auto "https://youtu.be/EXAMPLE_ID" \
  --range 13:25-14:10 \
  --aspect 9:16 \
  --style hormozi \
  --blur \
  --draft
```
Output will return:
- Segment Video: `~/.nouclip/segments/video_framed_9x16_blur.mp4`
- Subtitle Script: `~/.nouclip/transcripts/video_13m25s-14m10s.ass`

### Step 2: Review & Edit Subtitle
Read and correct any typos in the `.ass` file:
```bash
# Agent opens ~/.nouclip/transcripts/<name>.ass and edits words, casing, or styles directly
```

### Step 3: Present Draft & Await User Confirmation
Show the clip proposal and transcript draft to the user in your natural conversational voice/language (the following is an illustrative example):
```text
"Draft clip & subtitles are ready (13:25 - 14:10):
- Hook / Topic: 'Why we migrated to Hono...'
- Style: Hormozi (Neon Green highlight)
- Silence Trim: Enabled (>0.6s excised)
- BGM: lofi_beat.mp3 (Sidechain ducking active)

Ready to proceed with final rendering?"
```
**CRITICAL:** Present the plan in your natural voice, and **STOP to wait for explicit user confirmation**. DO NOT proceed to Step 4 until approved.

### Step 4: Burn Verified Subtitles into Final Video (After Approval)
```bash
nouclip subtitle ~/.nouclip/segments/video_framed_9x16_blur.mp4 \
  --sub ~/.nouclip/transcripts/video_13m25s-14m10s.ass \
  --bgm "lofi_music.mp3" \
  -o ~/.nouclip/output/final_short.mp4
```

---

## 🛠️ CLI Command Reference

### 1. `info` / `paths` — Storage & Service Introspection
```bash
nouclip info [options]
  --json                    Output results as clean JSON payload
```

### 2. `list` / `ls` — Stored Artifacts Discovery
```bash
nouclip list [type] [options]
  [type]                    Asset category: "downloads", "transcripts", "segments", "output", "all"
  --json                    Output asset list as clean JSON payload
```

### 3. `auto` — End-to-End Automated Pipeline
```bash
nouclip auto <videoOrUrl> [options]
  -r, --range <range>       Time range e.g. "13:25-14:50", "01:20..02:15", "45-75"
  -s, --start, --from <t>   Start timestamp e.g. "13:25", "01:13:25", "85s"
  -e, --end, --to <t>       End timestamp e.g. "14:50", "01:15:00"
  -d, --duration <time>     Duration e.g. "30s", "1m", "45"
  --timeline <segments>     Segments to splice, in this order e.g. "1:30-1:35 + 0:00-0:15 + 0:25-0:50"
  --ranges <segments>       Alias for --timeline
  --timeline-file <path>    JSON list of segments: [{ "start": "01:30", "end": "01:35", "tag": "hook" }]
  --skip <windows>          Windows to cut out of the selection e.g. "0:06-0:14, 1:10-1:20"
  --exclude <windows>       Alias for --skip
  -a, --aspect <ratio>      Target aspect: "9:16", "1:1", "4:5", "16:9", "4:3", custom "W:H" (default: "9:16")
  -m, --mode <mode>         Framing style: "blur", "center", "pad", "stretch" (default: "blur")
  --blur                    Shortcut for --mode blur (blurred background letterbox)
  --center                  Shortcut for --mode center (crop fill)
  --no-subtitles            Do not generate or burn subtitles (clean reframed video only)
  --no-subs, --no-subtitle  Aliases for --no-subtitles
  -l, --lang <lang>         Spoken language, for captions and Whisper (default: "id")
  --captions <mode>         YouTube captions: "auto" (before Whisper), "only", "off" (default: "auto")
  --style <preset>          Typography style: "default", "hormozi", "storyteller", "cinematic"
  --font-size <size>        Font size override (default: the --style preset size)
  --primary-color <hex>     Inactive text color override e.g. "&H00FFFFFF&"
  --highlight-color <hex>   Active animated word color override e.g. "&H0000FFFF&"
  --silence-trim            Auto-trim silent pauses (>0.6s) between words for rapid pacing
  --silence-gap <seconds>   Silence threshold in seconds before trimming (default: 0.6)
  --bgm <path>              Background music track to mix with sidechain ducking
  --bgm-volume <volume>     BGM volume factor (default: 0.10)
  --no-ducking              Disable sidechain audio ducking (constant volume BGM)
  --draft, --no-burn        Pause before burning for subtitle review (MANDATORY FOR AGENTS)
  -o, --output <path>       Output video path
  --download-dir <dir>      Custom directory to store downloaded videos
  --output-dir <dir>        Custom directory to store final videos
  --keep-temp               Keep intermediate WAV and temporary files

Default output: <workspace>/output/<name><range>_short.mp4
                (or <name><range>_<aspect>_clean.mp4 with --no-subtitles;
                 a timeline writes <range> as its segments, e.g. _90s-95s+0s-6s+14s-50s)
```

### 4. `download` — YouTube Downloader & Caching
```bash
nouclip download <url> [options]
  -s, --start <time>        Start timestamp e.g. "13:25", "85s"
  -e, --end <time>          End timestamp e.g. "14:50"
  -o, --output <filename>   Output filename template
  --dir <directory>         Output download directory
  --force                   Force re-download even if already cached
```

### 5. `cut` — Fast Video Segment Clipping & Splicing
```bash
nouclip cut <video> [options]
  -r, --range <range>       Time range e.g. "13:25-14:50", "80-110"
  -s, --start, --from <t>   Start timestamp
  -e, --end, --to <t>       End timestamp
  -d, --duration <time>     Duration e.g. "30s", "45"
  --timeline <segments>     Segments to splice, in this order e.g. "1:30-1:35 + 0:00-0:15" (alias: --ranges)
  --timeline-file <path>    JSON list of segments
  --skip <windows>          Windows to cut out e.g. "0:06-0:14, 1:10-1:20" (alias: --exclude)
  -o, --output <path>       Output MP4 path
  --reencode                Re-encode video with libx264 (default: false fast stream copy;
                            --timeline and --skip always re-encode, frame-accurately)
```

### 6. `stitch` — Splice Segments & Re-time Existing Subtitles
```bash
nouclip stitch <video> [options]
  --timeline <segments>     Segments to splice, in this order e.g. "1:30-1:35 + 0:00-0:15" (alias: --ranges)
  --timeline-file <path>    JSON list of segments
  --skip <windows>          Windows to cut out e.g. "0:06-0:14, 1:10-1:20" (alias: --exclude)
  -r, --range <range>       Base range to cut --skip windows out of e.g. "0:00-1:30"
  -s, --start, --from <t>   Start of the base range
  -e, --end, --to <t>       End of the base range
  -d, --duration <time>     Duration of the base range
  --subtitles <json>        Word timestamps JSON of the source video (its .whisper.json) to re-time
  --output-subtitles <json> Where to write the re-timed JSON
                            (default: <workspace>/transcripts/<output name>.whisper.json)
  -o, --output <path>       Output MP4 path (default: <workspace>/segments/<name>_stitched<segments>.mp4)
```

### 7. `crop` / `reframe` — Aspect Ratio Converter
```bash
nouclip crop <video> [options]
  -a, --aspect <ratio>      Target aspect: "9:16", "1:1", "4:5", "16:9", "4:3", custom "W:H" (default: "9:16")
  -m, --mode <mode>         Framing style: "blur", "center", "pad", "stretch" (default: "blur")
  --blur                    Shortcut for --mode blur
  --center                  Shortcut for --mode center (crop fill)
  -o, --output <path>       Output MP4 path
```

### 8. `extract` — Audio & Whisper Transcription
```bash
nouclip extract <video> [options]
  -r, --range <range>       Limit extraction to range e.g. "13:25-14:50"
  -s, --start, --from <t>   Start timestamp
  -e, --end, --to <t>       End timestamp
  -d, --duration <time>     Duration
  -l, --lang <lang>         Language for Whisper transcription (default: "id")
  -m, --model <model>       Whisper model name (default: "large-v3")
  --keep-wav                Keep the intermediate 16kHz mono WAV file
  -o, --output <path>       Output JSON (default: <workspace>/transcripts/<name><range>.whisper.json)
```

### 9. `transcript` — Timed Transcript of a File, JSON, or YouTube Link
```bash
nouclip transcript <videoOrJsonOrUrl> [options]
  -f, --format <format>     Export format: "txt", "srt", "vtt", "json" (default: "txt")
  -l, --lang <lang>         Spoken language, for captions and Whisper (default: "id")
  --captions <mode>         YouTube captions: "auto" (before Whisper), "only", "off" (default: "auto")
  -r, --range <range>       Only this range, e.g. "10:00-25:00" (times then start at zero)
  -s, --start, --from <t>   Start timestamp
  -e, --end, --to <t>       End timestamp
  -d, --duration <time>     Duration
  -o, --output <path>       Output file (default: <workspace>/transcripts/<name>_transcript.<format>)
```

### 10. `subtitle` — Animated Subtitle Burner & Audio Mixing
```bash
nouclip subtitle <video> [options]
  -s, --sub <path>          Path to .ass subtitle file or .json word timestamps
  -t, --timestamps <json>   Path to Whisper word timestamps JSON (alias for --sub)
  --style <preset>          Subtitle style: "default", "hormozi", "storyteller", "cinematic"
                            (only applied when --sub points at a .json, not a ready .ass)
  --font-size <size>        Font size override (default: the --style preset size)
  --primary-color <hex>     Inactive text color override (preset default: &H00FFFFFF&)
  --highlight-color <hex>   Active animated word color override (preset default: &H0000FFFF&)
  --bgm <path>              Background music track to mix with sidechain ducking
  --bgm-volume <volume>     BGM audio volume factor (default: 0.10)
  --no-ducking              Disable sidechain audio ducking (constant volume BGM)
  -o, --output <path>       Output MP4 path (default: <workspace>/output/<name>_subtitled.mp4)
```

### 11. `highlight` — AI Moments Discovery (Optional LLM Heuristics)
```bash
nouclip highlight <videoOrJsonOrUrl> [options]
  -l, --lang <lang>         Spoken language, for captions and Whisper (default: "id")
  --captions <mode>         YouTube captions: "auto" (before Whisper), "only", "off" (default: "auto")
  -k, --keyword <keyword>   Focus highlight search on a specific topic / keyword
  -m, --max-clips <count>   Maximum number of highlight clips to generate (default: 5)
  --min-duration <sec>      Minimum clip duration in seconds (default: 25)
  --max-duration <sec>      Maximum clip duration in seconds (default: 60)
  --budget <seconds>        Total duration cap across all returned clips (default: 180)
  -o, --output <path>       Output JSON (default: <transcript>.highlights.json)
```
Takes a Whisper JSON from `nouclip extract`, or a YouTube link directly — its captions are read and saved as that JSON first. Without an LLM API key it falls back to local heuristic density clustering, so it still works fully offline; `--keyword` always uses keyword matching instead of the LLM.

---

## ⚙️ Environment Variables & Agent E2E Setup

NouClip automatically loads configuration from `~/.nouclip/.env` (global) and `./.env` (local directory). Existing shell environment variables take precedence.

### Minimal vs Optional Configuration
- **THE ONLY ONE TO SET:** `NOUCLIP_OPENAI_AUDIO_URL` — your Whisper STT endpoint. It falls back to `http://localhost:3900` (a local VoiceStudio backend), so it can be omitted **only** when a local Whisper server already listens there; any other setup (Groq, OpenAI, a different port) must set it or every transcription step fails.
- **OPTIONAL:** Everything else works out-of-the-box using sensible defaults!
  - `NOUCLIP_OPENAI_AUDIO_API_KEY` is **optional** (leave blank for local Whisper compute).
  - All storage paths default cleanly to `~/.nouclip/`.
  - LLM variables are **optional** (only used when extracting viral moments via LLM heuristics).
  - Binaries (`ffmpeg`, `ffprobe`, `yt-dlp`) are auto-detected from system `$PATH`.

### Quick Minimal Setup (Local VoiceStudio)
```bash
mkdir -p ~/.nouclip
cat << 'EOF' > ~/.nouclip/.env
# Required: Endpoint for Whisper STT
NOUCLIP_OPENAI_AUDIO_URL=http://localhost:3900
EOF
```

### Complete Environment Variables Reference Table

| Variable Name | Fallback Key | Requirement | Default Value | Description |
|---|---|---|---|---|
| `NOUCLIP_OPENAI_AUDIO_URL` | `OPENAI_AUDIO_URL` | **Set in practice** | `http://localhost:3900` | Whisper STT endpoint (local or remote OpenAI/Groq) |
| `NOUCLIP_OPENAI_AUDIO_API_KEY` | `OPENAI_AUDIO_API_KEY` | **Optional** | *(empty)* | API Key for audio endpoint (not required for local compute) |
| `NOUCLIP_OPENAI_AUDIO_MODEL` | `OPENAI_AUDIO_MODEL` | **Optional** | `large-v3` | Whisper model identifier |
| `NOUCLIP_WORKSPACE_DIR` | - | **Optional** | `./.nouclip` if present, else `~/.nouclip` | Root workspace directory for all artifacts & caches |
| `NOUCLIP_DOWNLOAD_DIR` | - | **Optional** | `~/.nouclip/downloads` | Storage directory for cached downloaded videos |
| `NOUCLIP_TRANSCRIPT_DIR` | - | **Optional** | `~/.nouclip/transcripts` | Storage for Whisper JSON & ASS subtitle scripts |
| `NOUCLIP_SEGMENT_DIR` | - | **Optional** | `~/.nouclip/segments` | Storage for cropped segments & reframed MP4s |
| `NOUCLIP_OUTPUT_DIR` | - | **Optional** | `~/.nouclip/output` | Destination for final rendered videos |
| `NOUCLIP_OPENAI_LLM_URL` | `OPENAI_LLM_URL` | **Optional** | `https://api.openai.com/v1` | OpenAI-compatible endpoint for moment analysis |
| `NOUCLIP_OPENAI_LLM_API_KEY` | `OPENAI_LLM_API_KEY` | **Optional** | *(empty)* | API key for LLM analysis |
| `NOUCLIP_OPENAI_LLM_MODEL` | `OPENAI_LLM_MODEL` | **Optional** | `gpt-4o-mini` | LLM model name for moment heuristics |
| `NOUCLIP_FFMPEG_PATH` | `FFMPEG_PATH` | **Optional** | `ffmpeg` on PATH | Custom path to FFmpeg binary |
| `NOUCLIP_FFPROBE_PATH` | `FFPROBE_PATH` | **Optional** | `ffprobe` on PATH | Custom path to FFprobe binary |
| `NOUCLIP_YTDLP_PATH` | `YTDLP_PATH` | **Optional** | `yt-dlp` on PATH | Custom path to yt-dlp binary |

