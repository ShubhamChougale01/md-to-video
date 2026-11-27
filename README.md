# 🎬 md-to-video

> **A Claude Code plugin that turns a markdown file, a researched topic, or a code repository into a narrated MP4 with subtitles — using only free, local tools. No paid services, no accounts.**

[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-blue?style=flat-square)](https://claude.com/claude-code)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square)](https://www.python.org/)
[![ffmpeg](https://img.shields.io/badge/Video-ffmpeg-green?style=flat-square)](https://ffmpeg.org/)
[![Tests](https://img.shields.io/badge/Tests-130%20passing-brightgreen?style=flat-square)](tests)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/Version-2.0.0-orange?style=flat-square)](https://github.com/ShubhamChougale01/md-to-video)

```
notes.md  ->  review  ->  clean copy  ->  script approval  ->  voice choice + preview  ->  slides + audio + video + subtitles
```

---

## What Is md-to-video?

You have notes, a topic, or a codebase that needs explaining. Recording a narrated video by hand means slides, a script, a voiceover, editing and subtitles.

**md-to-video** does that pipeline for you inside Claude Code. You ask for a video, approve the script and the voice, and get an MP4 with subtitles (and an editable `.pptx` deck when the deck renderer is installed). Every step runs on your machine with free tools.

---

## Why Use It?

| Problem | What md-to-video Does |
|---------|----------------------|
| Making slides by hand | Builds one slide per `##` section, with icons, numbered cards and your title in the footer |
| Recording a voiceover | Generates narration per slide in the voice you pick after hearing samples |
| Writing subtitles | Creates an `.srt` from the audio's sentence timings, optionally embedded as a track |
| Re-recording after one change | Only the edited slides are regenerated; every build is a new version |
| Explaining a repo for handover | Reads the repo (never runs it), cites `path:line` for every fact, shows real code on slides |
| Paid video tools and accounts | Python, edge-tts and ffmpeg only |

---

## Features

- **Slides** — 1920x1080 or vertical 1080x1920, in a dark brand style by default: logo, gradient side panel with the slide number, a line icon and numbered cards. Set `"icon"` on a slide in `slides.json` (`key`, `code`, `search`, `terminal`, `gear`, `network`, `check`), or let icons cycle. `--theme assets/theme_classic.json` gives a plain white look.
- **Editable deck (optional)** — with Node.js, PptxGenJS, LibreOffice and PyMuPDF installed, slides are built as a real `.pptx` and delivered next to the video.
- **Voiceover** — one narration clip per slide, in the voice you choose after hearing samples; a slide can have its own voice.
- **Video** — a single MP4 (H.264 video, AAC audio) with a short fade between slides.
- **Subtitles** — an `.srt` file, optionally embedded as a toggleable track or burned into the picture.
- **Approval checkpoints** — nothing renders until you approve the narration, and full audio is generated only after you confirm a voice.
- **Incremental rebuilds** — audio and images carry a hash of their inputs, so only changed slides are redone.

---

## ⚡ Quick Setup (2 Steps)

### Step 1 — Install the plugin

From inside Claude Code (version 2.1.275 or later):

```
/plugin install md-to-video --marketplace ShubhamChougale01/md-to-video
```

Or try it from a local clone:

```bash
git clone https://github.com/ShubhamChougale01/md-to-video.git
claude --plugin-dir md-to-video
```

### Step 2 — Install the Python packages into a virtual environment

```bash
python -m venv .venv

# Windows
.venv\Scripts\python -m pip install -r skills\md-to-video\requirements.txt

# Mac / Linux
.venv/bin/python -m pip install -r skills/md-to-video/requirements.txt
```

That's it. The skill runs `check_env.py` for you, reports anything missing, and asks before installing anything.

> **Tip:** On Linux the offline `pyttsx3` voice also needs `sudo apt install espeak-ng`.

---

## Usage

Open Claude Code and ask, for example:

```
> Make a video from notes.md.
```

Claude follows the skill's workflow and stops for your approval at the key points.

### Four Ways to Start

Step 0 of the skill asks what you are starting from (or picks the mode from your request). Every mode only changes **where the markdown comes from**; from there the pipeline is the same.

| You say | Mode | What Claude produces first |
|---|---|---|
| "Make a video from `notes.md`" | Markdown file | review, optional clean copy |
| "Research how heat pumps work and make a 4-minute video" | 🔎 **Topic research** | `heat_pumps_video.md` + `heat_pumps_sources.md` (sources and claims) |
| "Make a KT handover video for this repo" (or a Git URL) | 📦 **Repo, KT handover** | `<project>_video.md` + `<project>_claims.md`, fixed structure (what it is, features, architecture, stack, how to run, what is built, where to look next) |
| "Walk me through how login works in this repo" | 🧭 **Repo, explore** | a 1-3 minute video with the real code lines on screen |

For the generated modes you get a **draft approval** checkpoint (script, sources or claims, a "To verify" list, estimated length) before any slide, audio or video is made.

- **Evidence** — every fact in a generated script has an id in the claims file: `[S1]` sources for research, `path:line` references for repos. Unconfirmed items are left out and listed under "To verify". `check_sources.py` and `verify_claims.py` check this mechanically.
- **Repo safety** — the repo is read, never changed, and none of its code is run. Secret files (`.env`, keys) are never opened; only their names are listed. Code on slides is copied by `extract_snippet.py` (max 12 lines, secret-looking values masked), never typed by the model. Repo contents are never sent to web search. For a private repo use the offline voice.
- **Research privacy** — search queries go to an online search service; Claude says so once before searching.
- **Defaults** — KT 4-6 min, Explore 1-3 min, research 3-5 min. Generated files are always `.md`, and an existing file is never overwritten (`_2`, `_3`).

> **Want to explain a pull request instead?** See the companion plugin [**pr-walkthrough**](https://github.com/ShubhamChougale01/pr-walkthrough): a live, narrated, read-only walkthrough of a GitHub PR in the browser.

### Writing Your Markdown

```
# Document title                 (not narrated)
# Topic name                     (optional small label on the slides)
## Slide title                   (one slide per ## heading)
Narration written as flowing prose.
```

If `###` headings are nested under `##`, the `###` headings become the slides. Tables and code blocks are skipped, so describe them in prose. Details: `skills/md-to-video/references/script-style.md`.

### Changing a Video Later

Edit `output/<name>/work/slides.json` and re-run the build.

- Only edited slides are regenerated; reordered slides reuse their audio (after moving slides, run `project.py renumber`).
- A slide can use its own voice: `"voice": "en-GB-SoniaNeural"`.
- Every assemble makes a new `final/vN/` and a `history/vN/` snapshot.
- Nothing is deleted automatically: with more than 3 versions you get a warning and the command `project.py prune <project> --keep 3`.

A table of what each kind of edit redoes is in [`docs/workflow.md`](docs/workflow.md).

---

## How It Works

Step 0 picks the starting point; then eight steps, with checkpoints where you approve:

```
intake -> review -> clean copy -> choices -> script approval -> voice choice + preview -> build -> deliver
                                     ^
                     generated modes add a draft approval here
```

The full description is in [`docs/workflow.md`](docs/workflow.md); Claude follows `skills/md-to-video/SKILL.md`.

### Output Layout

Each video gets its own folder, `output/<name>/`, next to the source markdown (`scripts/project.py init INPUT.md --out ROOT` puts it elsewhere):

```
output/
  README.md              index of all videos (auto-generated)
  <name>/
    final/vN/            <name>.mp4, <name>.srt, <name>_subs.mp4, <name>.pptx
                         (old versions are deleted only when you ask; .pptx only with the deck renderer)
    history/vN/          slides.json + theme.json snapshot per version (never pruned)
    work/                slides.json, deck.pptx, slides/, audio/, timeline.json,
                         voice_samples/, preview/                  (safe to delete)
```

`output/` is git-ignored. Every script takes `--project output/<name>` and uses these paths.

### Scripts

All in `skills/md-to-video/scripts/`; each prints `--help`.

| Script | Job |
|---|---|
| `project.py` | creates the `output/<name>/` folders, finds the next `final/vN`, writes the `output/README.md` index |
| `check_env.py` | reports missing tools; never installs |
| `review_markdown.py` | mechanical readiness check |
| `split_slides.py` | markdown to `slides.json` |
| `apply_points.py` | merges on-screen points, display titles and `code` snippets into `slides.json` |
| `check_sources.py` | research mode: checks a script against its sources file (undefined sources, missing URLs, unsupported numbers and quotes) |
| `scan_repo.py` | repo modes: deterministic facts about a repo (tree, manifests, entry points, tests, run commands, TODOs); never opens secret files |
| `verify_claims.py` | repo modes: every `ref: path:start-end` in a claims file exists and is in range |
| `extract_snippet.py` | repo modes: exact lines from a file as JSON for a slide (max 12 lines, secrets masked) |
| `repo_util.py` | helper: the shared read-only safety rules for the repo scripts |
| `build_slides.py` | renders slide PNGs; only changed slides are redrawn. `--renderer auto` (default) uses the deck renderer when installed, else Pillow |
| `build_deck.js` | PptxGenJS: builds the editable `deck.pptx` (content-driven layouts incl. `code`, narration as speaker notes); `--plan-only` prints the layout per slide |
| `render_deck.py` | LibreOffice + PyMuPDF: rasterises the deck to `slide_NN.png` at the video size |
| `voice_samples.py` | short sample clips from your own text, filterable by accent and gender |
| `make_audio.py` | narration audio per slide (`edge` or offline `pyttsx3`); only changed slides are redone; optional per-slide `voice` |
| `assemble_video.py` | combines images and audio into the next `final/vN/` MP4 |
| `make_subtitles.py` | SRT (into the latest `final/vN/`) from the audio's sentence timings; `--embed` adds a toggleable-track MP4, `--burn` a burned-in MP4 (`<name>_subs.mp4`) |
| `ffmpeg_util.py` | helper that finds ffmpeg, even right after a winget install |

---

## Project Structure

```
md-to-video/
├── .claude-plugin/            plugin.json, marketplace.json, icon.png
├── skills/md-to-video/
│   ├── SKILL.md               the workflow Claude follows
│   ├── requirements.txt       Python packages (single source of truth)
│   ├── requirements-deck.txt  optional deck renderer (pymupdf)
│   ├── package.json           optional deck renderer (pptxgenjs)
│   ├── assets/
│   │   ├── theme.json         default look: dark brand style (logo, colours, cards)
│   │   ├── theme_classic.json the plain white look (pass with --theme)
│   │   ├── logo_lite.png      logo used by the default look
│   │   └── templates/         HTML/CSS slide templates and sample renders
│   ├── references/            script-style.md, review-checklist.md, revising.md, deck-design.md
│   │   └── modes/             research.md, repo-kt.md, repo-explore.md, repo-common.md
│   └── scripts/               the pipeline scripts (flat)
├── tests/                     unit and pipeline tests
│   └── fixtures/              sample markdown, research/ sources, sample_repo/ (tiny repo)
├── docs/                      PLAN.md, V2_PLAN.md, workflow.md, flow.md
├── README.md
├── LICENSE
└── .gitignore                 (not in git: .venv/, output/, __pycache__/)
```

---

## Requirements

| Need | Why | Install |
|---|---|---|
| Python 3.10+ | runs the scripts | [python.org](https://www.python.org/) |
| ffmpeg (with ffprobe) | builds the MP4 | Windows: `winget install Gyan.FFmpeg` (then open a new terminal) · macOS: `brew install ffmpeg` · Linux: `sudo apt install ffmpeg` |
| `pillow` | draws the slides | `pip install pillow` |
| `edge-tts` | natural voices (needs internet) | `pip install edge-tts` |
| `pyttsx3` *(optional)* | offline fallback voice | `pip install pyttsx3` |
| Node.js 18+, `pptxgenjs`, LibreOffice, `pymupdf` *(optional, all four)* | the **editable-deck renderer**: slides built as a real `.pptx`, delivered next to the video. Without them the Pillow slides are used. | `npm install` in `skills/md-to-video` · `pip install -r skills/md-to-video/requirements-deck.txt` · Windows: `winget install TheDocumentFoundation.LibreOffice` · macOS: `brew install --cask libreoffice` · Linux: `sudo apt install libreoffice-impress` |

---

## Tests

```bash
# Windows
.venv\Scripts\python -m unittest discover -s tests -v

# Mac / Linux
.venv/bin/python -m unittest discover -s tests -v
```

130 tests, standard library only, no network needed. The pipeline tests are skipped if ffmpeg or Pillow is missing; the deck tests (`tests/test_deck.py`) are skipped without Node + `pptxgenjs`, and the render test also without LibreOffice + PyMuPDF.

They cover project layout and versioning, the index, markdown splitting, review exit codes, `apply_points`, subtitle timing, slide sizes, a real split-to-subtitles build with generated audio, the revision features (change detection, per-slide voice, reorder reuse, history snapshots, pruning, stale-audio warnings) using a fake speech engine, and the research and repo modes.

---

## Good to Know

- **Privacy** — the default voice engine, `edge-tts`, sends your slide text to Microsoft's online speech service. For sensitive content use the offline engine (`--engine pyttsx3`), whose voices sound more robotic.
- **Speed** — slide images and audio are quick. Assembling a long video is the slow part: a 17-minute video took about 25 minutes with the `medium` encoder preset. The default is now `veryfast` (`--preset` to change it).
- **Output type** — the video is static slides with narration and fades, not animation.
- **Subtitles** — an `.srt` file is not shown by every player. Embedding it as a track works in players that support subtitle tracks; burning it into the picture works everywhere but needs a full re-encode.
- **Facts** — the tools do not verify statistics, quotes or dates. Check them before publishing.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `ffmpeg not found` right after installing | Open a new terminal. The scripts also search the winget install folder. |
| `No module named ...` | The Python you ran is not the one with the packages. Use the virtual environment's Python. |
| Slide text overflows | Shorten the on-screen points (about 4, each under ~110 characters). |
| Video plays but no sound, or no subtitles | Try another player (VLC), check the player's and Windows volume, and use the embedded-subtitle copy. |

---

## Status

**Working and tested**
- A full 22-slide, 17-minute video with audio and subtitles.
- The pipeline end to end on a small file: `project.py init`, split, slides, audio, assemble (three runs gave `final/v1` to `v3`), subtitles, preview and the index.
- Plugin validation, skill discovery and path resolution in a fresh Claude Code session.
- The revision flow with real edge-tts: after editing one slide's text and giving another its own voice, exactly those two were regenerated.

**Not yet tested**
- The voice step in automated tests (`make_audio.py` and `voice_samples.py` need edge-tts and internet), the offline voice, non-English text, very long slides and tables through the whole flow, and the `veryfast` encoder setting on a full video.

---

## FAQ

**Does it need an API key or a paid account?**
No. Slides, audio and video are made with free, local tools. Only the default voice (edge-tts) and research mode's web search go online.

**Can I use it on a private repo?**
Yes. The repo is read-only, its code is never run, secret files are never opened, and nothing from it is sent to web search. Use `--engine pyttsx3` so the narration stays offline too.

**Can I edit the slides after the video is made?**
Yes. Edit `output/<name>/work/slides.json` and rebuild, or open the delivered `.pptx` when the deck renderer is installed.

**Can I explain a pull request with it?**
Use the companion plugin [pr-walkthrough](https://github.com/ShubhamChougale01/pr-walkthrough), which narrates a PR live in the browser.

---

## Contributing

Open an issue or PR. The main extension points are `skills/md-to-video/scripts/` (pipeline steps), `skills/md-to-video/assets/` (themes) and `skills/md-to-video/references/modes/` (new starting modes). Run the tests before opening a PR.

---

## License

MIT — see [LICENSE](LICENSE).

The deck layouts and rules are our own design, inspired by the idea of content-driven layouts in the open-source [`deck-builder`](https://github.com/lowrentkicker/deck-builder) skill. That project is CC BY-NC 4.0 (non-commercial), so none of its text or code is included here.

---

<p align="center">Built for people who would rather write notes than edit videos.</p>
