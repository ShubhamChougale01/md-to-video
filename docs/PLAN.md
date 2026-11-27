# Plan: `md-to-video` — free, local, shareable plugin

**Goal:** turn any markdown or text file into a narrated MP4 with no paid services. Runs locally with Python, ffmpeg and free text-to-speech.

**Editable-deck renderer (2026-11-20, approved plan):** slides can now come from a real `.pptx` built with PptxGenJS (`build_deck.js`: content-driven layouts stat/flow/cards/rows/split/focus/callout, never the same twice in a row, narration as speaker notes, rule warnings, `--plan-only` for the approval step) and rasterised by LibreOffice + PyMuPDF (`render_deck.py`). `build_slides.py --renderer auto` uses it when Node, `pptxgenjs`, LibreOffice and `pymupdf` are present and falls back to Pillow otherwise; `assemble_video.py` copies `deck.pptx` to `final/vN/<name>.pptx`. Decisions: written from scratch (the inspiring `deck-builder` skill is CC BY-NC 4.0, so none of its content is used; credited in the README); AI image generation is not included (paid service). Audio, assembly and subtitles are unchanged. Tests: `tests/test_deck.py`. Verified end to end (2026-11-20, 7-slide sample, edge-tts `en-US-AriaNeural`, LibreOffice 26.8): preview, full build, SRT and embedded-subtitle MP4 (2m51s, 1920x1080), `final/vN/<name>.pptx` with narration in the notes; a one-slide revision redrew only affected images, reused all audio and made `final/v2`. Review fixes: relative paths, stat only for real metrics, and layouts are now tracked in the slides manifest because a layout can shift when a neighbour changes. 9:16 verified end to end (2026-11-24: 1080x1920 MP4, SRT, burned-subtitle MP4; the burn takes ~6 min for 3 min of video). That run showed burned subtitles drawn huge and over the slide footer, so `make_subtitles.py` now burns with an explicit style (`BURN_STYLE`: smaller font, lifted margin) and portrait decks reserve a clear band above the footer; flow cards in landscape are sized to their text. Plugin version 1.1.0. Still open: listening to the audio (not judged by a person yet).

**v2.0.0 (2026-11-25): two new input modes.** Step 0 router in `SKILL.md`: a markdown file (unchanged), **topic research** (`references/modes/research.md`, `check_sources.py`), **repo KT handover** (`repo-kt.md`) and **repo explore** (`repo-explore.md`), with shared rules in `repo-common.md` and scripts `scan_repo.py`, `verify_claims.py`, `extract_snippet.py` (shared helpers in `repo_util.py`). Generated modes write `<slug>_video.md` plus a sources or claims file, and stop at a new **draft approval** checkpoint before any slide, audio or video. Slides gain an optional `code` snippet (`apply_points.py` validates it; new `code` layout in `build_deck.js` and the Pillow fallback). Decisions: generated files are always `.md` (only `##` headings make slides); claims are one line each with `[Sn]` or `path:line` evidence and unconfirmed items go to "To verify"; repo code is never run and secret files are never opened; research queries go to web search while repo contents never do. Tests: `tests/test_research.py`, `tests/test_repo.py`, additions to `tests/test_deck.py`. **Out of scope, a separate future skill: PR walkthrough with a browser (e.g. `pr-to-video`).** Animations and paid APIs remain out of scope.

**Phase 3 done:** full `SKILL.md` workflow (7 steps, with the script-approval checkpoint and the `points` step), `references/script-style.md`, `references/review-checklist.md`, and `requirements.txt` copied into the skill folder so a plugin install is self-contained. Not yet tested by loading the plugin in Claude Code or running the skill end to end (Phase 4).

**Phase 4 progress:** full 22-slide run done on the sample (`output/full/`): 17m 22s MP4 (H.264 + AAC, 1920x1080, ~29 MB) + 278-cue SRT. Found and fixed: a `#` Conclusion heading was silently dropped (review script now errors on text outside any slide); `assemble_video.py` default preset changed `medium` -> `veryfast` (the medium run took ~25 min). Added `apply_points.py`. Still to do: watch the MP4 for sync, edge cases, offline voice, load the plugin in Claude Code, and re-time assembly with the new preset.

**Voice-choice workflow added (user request):** new `voice_samples.py` (samples read the user's own slide 1 text, filterable by accent/gender); `SKILL.md` now has step 6 "Choose the voice and preview" (ask preference -> samples -> slide-1 preview video -> explicit confirmation) before step 7 "Build everything". Tested the sample script with accent and gender filters; the full skill flow is not yet tested end to end.

**Plugin load test (done):** `claude plugin validate` passes (only directory-submission items missing: LICENSE, icon). A fresh `claude -p --plugin-dir` session discovered the skill as `md-to-video:md-to-video`, found the scripts and ran check_env + review. Found and fixed: scripts crashed under `python -I` (sibling import) -> sys.path fix; SKILL.md now says what to do when Python packages are missing (offer a venv, never install into system Python). Not yet tested through the skill: the full flow (clean, voice samples, preview, build).

**Motion mode (user request, in progress):** user wants animated diagrams synced to the narration, not static slides. Built `build_motion.py` (Pillow frames piped to ffmpeg; elements triggered by narration phrases via word-level timings) and upgraded `make_audio.py` to save word timings (`words` in the manifest; sentence timings for subtitles are derived from them). Prototype: slide 1 of the Prompt Engineering video, `output/motion_proto/clips/slide_01.mp4` (68.6 s, ~150 s to render). Frames checked; not yet watched end to end by the user. Open: user feedback on the style; scenes for slides 2-4; `assemble_video.py` must accept pre-rendered clips; subtitles via timeline; SKILL.md motion workflow (scene authoring step); build_motion tests (long/odd phrases, missing words).

**Restructure (2026-11-17):** output now lives in `output/<name>/{final/vN,history,work}` (`project.py`, `--project` on every script); plan moved to `docs/`; existing builds migrated. Older paths in the notes above (`output/full/`, `output/motion_proto/clips/`) predate this: `full/` is now `output/AI_Engineering_Concepts/`. Revision support (Phase 6) is done: hash-based change detection for audio and images, per-slide voice, versioned finals (never deleted automatically; a warning past 3 and a manual `project.py prune`), automatic `history/` snapshots. See `docs/workflow.md` for the workflow.

**Status:** Plan approved. Phase 1 (skeleton + venv) done. Phase 2: steps 1-3 done (`check_env.py`, `review_markdown.py`, `split_slides.py`, tested on the sample and original files). Steps 4-5 done (`build_slides.py`, `make_audio.py`; tested on slides 1, 2, 10). Steps 6-7 done (`assemble_video.py`, `make_subtitles.py`, plus helper `ffmpeg_util.py`); ffmpeg 9.0.2 installed via winget. Verified end to end on slides 1-2: 1m48s MP4 (H.264 + AAC, 1920x1080) with 26 subtitle cues. Phase 2 complete. Not yet run on all 21 slides.
**Known gap:** auto-derived on-slide key points (first sentence per paragraph) are weak. Fix in Phase 3: the skill has Claude write a `points` list per slide into `slides.json` at the script-approval step; `build_slides.py` already uses `points` when present.

## Phase 0: Decisions
| Decision | Choice |
|---|---|
| Plugin name | `md-to-video` |
| Voice engine | `edge-tts` (free, needs internet); offline fallback `pyttsx3` |
| Slide rendering | Pillow-drawn PNGs, 1920x1080 |
| Video assembly | ffmpeg (not yet installed; install only with user OK, via `winget`) |
| Platform | Windows first; keep paths cross-platform |
| Branding | `theme.json` default; optional Coditas theme |

## Phase 1: Plugin skeleton  [DONE]
- Folder structure, `.claude-plugin/plugin.json`, README, SKILL.md stub, theme.json
- Virtual environment `.venv` with `edge-tts`, `pillow`, `pyttsx3`
- Done when: plugin loads in Claude Code and the skill shows up (verify in Phase 4)

## Phase 2: Pipeline scripts  (`skills/md-to-video/scripts/`)
Each script does one job and takes file paths as arguments.

| Step | Script | What it does | Output |
|---|---|---|---|
| 1 | `check_env.py` | Checks Python, ffmpeg, edge-tts. Reports what is missing and prints the install command. Never installs. | pass/fail report |
| 2 | `review_markdown.py` | Flags meta sections, tables, slide labels, long slides, unattributed quotes, mixed spelling. | readiness report |
| 3 | `split_slides.py` | Splits cleaned file by `##` headings into per-slide JSON. | `slides.json` |
| 4 | `build_slides.py` | Renders one 1920x1080 PNG per slide using the theme. | `slide_01.png`... |
| 5 | `make_audio.py` | One MP3 per slide with edge-tts (voice/accent are arguments); records durations. | `slide_01.mp3`... |
| 6 | `assemble_video.py` | Pairs image + audio per slide, short pause between, concatenates via ffmpeg. | `output.mp4` |
| 7 | `make_subtitles.py` | SRT from script and audio timings. | `output.srt` |

## Phase 3: The skill (`SKILL.md`)
Workflow with a user checkpoint at each approval step:
1. Intake: read input, check environment.
2. Review: run review, report in the agreed format (assessment, strengths, improvements, recommendations, readiness).
3. Clean: write a `_video.md` copy; original untouched.
4. Confirm choices: slide count, voice/accent, aspect (16:9 or 9:16), theme.
5. Script approval: show narration for every slide. Nothing renders until approved.
6. Build: run steps 4-7, report progress.
7. Deliver: MP4, SRT, working folder; offer per-slide revisions.

References: `script-style.md` (write for the ear), `review-checklist.md` (six review criteria + output format).

## Phase 4: Testing
| Test | Input | Pass condition |
|---|---|---|
| Real file | `tests/fixtures/AI_Engineering_sample.md` | Playable MP4, audio in sync |
| Edge cases | tables, very long slide, non-English text | Clear warnings, no crash |
| Missing dependency | ffmpeg absent | Helpful message, no partial output |
| Offline | no internet | Fallback voice offered |

## Phase 5: Packaging and sharing
1. README: install steps, requirements, usage example.
2. Validate: load plugin fresh, run the skill end to end.
3. Marketplace file so teammates can install from a git repo or shared folder.
4. Tag `1.0.0`.

## Risks
- `edge-tts` is an unofficial interface to Microsoft's service and could change; offline fallback covers it.
- Free voices are less natural than paid ones.
- Output is static slides with narration, not motion graphics; simple fade transitions are the realistic extra.
- ffmpeg installation needs user approval.

## Suggested order
Phase 1 -> scripts 1-3 -> first working video from the sample file -> remaining scripts and polish.
