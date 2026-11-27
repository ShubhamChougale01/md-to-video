# md-to-video

A Claude Code plugin that turns a markdown or text file, a **researched topic**, or a **code repository** into a narrated MP4 video, with subtitles, using only **free, local tools**. No paid services, no accounts.

```
notes.md  ->  review  ->  clean copy  ->  script approval  ->  voice choice + preview  ->  slides + audio + video + subtitles
```

## What you get
- Slide images (1920x1080 or vertical 1080x1920), one per section of your file, in the Coditas dark style by default: logo, gradient side panel with the slide number, a line icon and numbered cards for the points. The footer label is the deck title. Set `"icon"` on a slide in `slides.json` (`key`, `code`, `search`, `terminal`, `gear`, `network`, `check`) to choose its icon; otherwise icons cycle in order. Use `--theme assets/theme_classic.json` for the plain look.
- A voiceover for each slide, in the narrator voice you choose after hearing samples.
- A single MP4 (H.264 video, AAC audio) with a short fade between slides.
- Subtitles as an `.srt` file, optionally embedded in a copy of the MP4 as a toggleable track.

## Install

From inside Claude Code (version 2.1.275 or later), install straight from GitHub:

```
/plugin install md-to-video --marketplace ShubhamChougale01/md-to-video
```

To try it from a local folder instead, start Claude Code with:

```
claude --plugin-dir <path to this folder>
```

### Requirements
| Need | Why | Install |
|---|---|---|
| Python 3.10+ | runs the scripts | python.org |
| ffmpeg (with ffprobe) | builds the MP4 | Windows: `winget install Gyan.FFmpeg` (then open a new terminal); macOS: `brew install ffmpeg`; Linux: `sudo apt install ffmpeg` |
| `pillow` | draws the slides | `pip install pillow` |
| `edge-tts` | natural voices (needs internet) | `pip install edge-tts` |
| `pyttsx3` (optional) | offline fallback voice | `pip install pyttsx3` |
| Node.js 18+, `pptxgenjs`, LibreOffice, `pymupdf` (optional, all four) | the **editable-deck renderer**: slides built as a real `.pptx`, delivered next to the video. Without them the Pillow slides are used. | `npm install` in `skills/md-to-video`; `pip install -r skills/md-to-video/requirements-deck.txt`; Windows: `winget install TheDocumentFoundation.LibreOffice`, macOS: `brew install --cask libreoffice`, Linux: `sudo apt install libreoffice-impress` |

Install the Python packages into a virtual environment, not the system Python:

```
python -m venv .venv
.venv\Scripts\python -m pip install -r skills\md-to-video\requirements.txt   # Windows
.venv/bin/python -m pip install -r skills/md-to-video/requirements.txt      # macOS / Linux
```

On Linux the offline `pyttsx3` voice also needs `sudo apt install espeak-ng`.

The skill checks all of this for you and asks before installing anything.

## Use it
Open Claude Code and ask, for example:

> Make a video from `notes.md`.

Claude then follows the skill's workflow and stops for your approval at the key points.

### Three ways to start (v2)
Step 0 of the skill asks what you are starting from (or picks the mode from your request). Every mode only changes **where the markdown comes from**; from there the pipeline is the same.

| You say | Mode | What Claude produces first |
|---|---|---|
| "Make a video from `notes.md`" | Markdown file (unchanged) | review, optional clean copy |
| "Research how heat pumps work and make a 4-minute video" | **Topic research** | `heat_pumps_video.md` + `heat_pumps_sources.md` (sources and claims) |
| "Make a KT handover video for this repo" (or a Git URL) | **Repo, KT handover** | `<project>_video.md` + `<project>_claims.md`, fixed structure (what it is, features, architecture, stack, how to run, what is built, where to look next) |
| "Walk me through how login works in this repo" | **Repo, explore** | a 1-3 minute video with the real code lines on screen |

For the generated modes you get a **draft approval** checkpoint (script, sources or claims, a "To verify" list, estimated length) before any slide, audio or video is made.

- **Evidence.** Every fact in a generated script has an id in the claims file: `[S1]` sources for research, `path:line` references for repos. Unconfirmed items are left out and listed under "To verify". `check_sources.py` and `verify_claims.py` check this mechanically.
- **Repo safety.** The repo is read, never changed, and none of its code is run. Secret files (`.env`, keys) are never opened; only their names are listed. Code shown on slides is copied by `extract_snippet.py` (max 12 lines, secret-looking values masked), never typed by the model. Repo contents are never sent to web search. For a private repo use the offline voice.
- **Research privacy.** Search queries go to an online search service; Claude says so once before searching.
- **Defaults.** KT 4-6 min, Explore 1-3 min, research 3-5 min. Generated files are always `.md`, and an existing file is never overwritten (`_2`, `_3`).
- **Not included.** Walking through a pull request in a browser is a separate future skill.

## The workflow
Step 0 picks the starting point; then eight steps, with checkpoints where you approve the narration and the voice: intake, review, clean copy, choices, script approval, voice choice and preview, build, deliver. Generated modes add a draft approval before step 4. Nothing renders until you approve the narration, and full audio is generated only after you confirm a voice. The full description is in [`docs/workflow.md`](docs/workflow.md); Claude follows `skills/md-to-video/SKILL.md`.

## Output layout
Each video gets its own folder, `output/<name>/`, next to the source markdown (`scripts/project.py init INPUT.md --out ROOT` puts it elsewhere):

```
output/
  README.md              index of all videos (auto-generated)
  <name>/
    final/vN/            <name>.mp4, <name>.srt, <name>_subs.mp4, <name>.pptx   (old versions are only deleted when you ask; .pptx only with the deck renderer)
    history/vN/          slides.json + theme.json snapshot per version (never pruned)
    work/                slides.json, deck.pptx, slides/, audio/, timeline.json,
                         voice_samples/, preview/                  (safe to delete)
```
`output/` is git-ignored. Every script takes `--project output/<name>` and uses these paths.

## Project layout
```
md-to-video/
  .claude-plugin/        plugin.json, icon.png
  skills/md-to-video/
    SKILL.md             the workflow Claude follows
    requirements.txt     Python packages (single source of truth)
    requirements-deck.txt, package.json   optional deck-renderer dependencies (pymupdf; pptxgenjs)
    assets/theme.json    default look: Coditas dark "brand" style (logo, brand colours, cards)
    assets/theme_classic.json   the earlier plain white look (pass with --theme)
    assets/logo_lite.png        white Coditas logo used by the default look
    references/          script-style.md, review-checklist.md, revising.md, deck-design.md
    references/modes/    research.md, repo-kt.md, repo-explore.md, repo-common.md
    scripts/             the pipeline scripts (flat)
  tests/fixtures/        sample markdown, research/ (sources fixtures), sample_repo/ (tiny repo)
  docs/                  PLAN.md, workflow.md
  README.md  LICENSE  .gitignore
  (not in git: .venv/, output/, __pycache__/)
```

## Writing your markdown
```
# Document title                 (not narrated)
# Topic name                     (optional small label on the slides)
## Slide title                   (one slide per ## heading)
Narration written as flowing prose.
```
If `###` headings are nested under `##`, `###` are used as slides. Tables and code blocks are skipped, so describe them in prose. Details are in `skills/md-to-video/references/script-style.md`.

## Scripts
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

## Changing a video later
Edit `output/<name>/work/slides.json` and re-run the build. Audio and images carry a hash of their inputs, so only edited slides are regenerated; a slide can use its own voice (`"voice": "en-GB-SoniaNeural"`); reordered slides reuse their audio (after moving slides, run `project.py renumber`). Every assemble makes a new `final/vN/` and a `history/vN/` snapshot. Nothing is deleted automatically: with more than 3 versions you get a warning and the command (`project.py prune <project> --keep 3`). Details and a table of what each kind of edit redoes: [`docs/workflow.md`](docs/workflow.md).

## Tests
```
.venv\Scripts\python -m unittest discover -s tests -v
```
Uses only the standard library. The pipeline tests are skipped if ffmpeg or Pillow is missing; the deck tests (`tests/test_deck.py`) are skipped without Node + `pptxgenjs`, and the render test also without LibreOffice + PyMuPDF.

## Credits and license
MIT. The deck layouts and rules are our own design, inspired by the idea of content-driven layouts in the open-source [`deck-builder`](https://github.com/lowrentkicker/deck-builder) skill. That project is CC BY-NC 4.0 (non-commercial), so none of its text or code is included here.

## Good to know
- **Privacy:** the default voice engine, `edge-tts`, sends your slide text to Microsoft's online speech service to create the audio. For sensitive content use the offline engine (`--engine pyttsx3`), whose voices sound more robotic.
- **Speed:** slide images and audio are quick. Assembling a long video is the slow part: a 17-minute video took about 25 minutes with the original `medium` encoder preset. The default is now `veryfast` (`--preset` to change it); this faster setting has not been timed on a full video yet.
- **Output type:** the video is static slides with narration and fades. Animated "motion mode" is not part of the skill; an unfinished one-slide prototype lives in `prototypes/build_motion.py`.
- **Subtitles:** an `.srt` file is not shown by every player. Embedding it as a track (`-c:s mov_text`) works in players that support subtitle tracks; burning subtitles into the picture works everywhere but needs a full re-encode.
- **Facts:** the tools do not verify statistics, quotes or dates. Check them before publishing.

## Troubleshooting
- **`ffmpeg not found` right after installing:** open a new terminal. The scripts also search the winget install folder.
- **`No module named ...`:** the Python you ran is not the one with the packages. Use the virtual environment's Python.
- **Slide text overflows:** shorten the on-screen points (about 4, each under ~110 characters).
- **Can see the video but hear nothing, or see no subtitles:** try another player (VLC), check the player's and Windows volume, and use the embedded-subtitle copy.

## Status
Working and tested:
- A full 22-slide, 17-minute video with audio and subtitles (built before the `output/<name>/` restructure; migrated into it, and its subtitles regenerate identically from the new layout).
- The restructured pipeline end to end on a small 2-slide file: `project.py init`, split, slides, audio, assemble (three runs gave `final/v1` to `v3`), subtitles, preview and the index.
- Plugin validation, and skill discovery plus path resolution in a fresh Claude Code session after the restructure (`init` and `split_slides --project` run through the plugin).

- 71 automated tests (`tests/`, no network needed): project layout and versioning, the index, markdown splitting, review exit codes, `apply_points`, subtitle timing, slide sizes, a real split-to-subtitles build with generated audio, and the revision features (change detection for audio and images, per-slide voice, reorder reuse, history snapshots, pruning, stale-audio warnings) using a fake speech engine.
- The revision flow with real edge-tts on a small project: audio made before hashes existed was recognised as unchanged; after editing one slide's text and giving another its own voice, exactly those two were regenerated, and the assemble saved `history/`.

Not yet tested: the voice step (`make_audio.py` and `voice_samples.py` need edge-tts and internet, so no automated test covers them), the offline voice, non-English text, very long slides and tables through the whole flow, and the faster encoder setting on a full video.

In progress or planned: motion mode (prototype in `prototypes/build_motion.py`, one slide prototyped; not part of the skill).

## License
MIT. See `LICENSE`.
