# Script-to-Explainer Video Pipeline

A local, file-based pipeline that turns a plain-text narration script into a scene-by-scene explainer video. Windows SAPI synthesizes narration audio, word-level timestamps drive scene timing, Claude (via hand-authored planning files) decides how the script should be segmented and visualized, Manim renders procedural/mathematical animation as transparent assets, and Remotion composes everything — narration, Manim layers, and React-based scene graphics — into a final rendered MP4.

The narration script (`input/script.txt`) is treated as immutable: it is only ever sliced by character offset, never rewritten, and every downstream artifact (timestamps, segments, scene code, frame ranges) is derived mechanically from it rather than hand-typed.

## Features

- **Script-driven pipeline** — a single narration `.txt` file drives audio, timing, segmentation, and video generation; the script itself is never mutated.
- **Local TTS + word timing** — `tts/synthesize.ps1` uses the Windows SAPI5 voice to narrate the script and capture raw `SpeakProgress` word marks; `scripts/transcribe.py` calibrates those marks into word-accurate timestamps (with a pluggable external transcription service as the intended authoritative source, currently unconfigured — see `transcription/config.json`).
- **Semantic segmentation** — `planning/segment_spec.json` is a hand/AI-authored file naming where each idea starts and which rendering engine it needs; `scripts/segment.py` mechanically expands it into per-scene folders, transcripts (sliced, not retyped), and visual plans.
- **Human-in-the-loop review** — `scripts/review_plan.py` spins up a local browser UI to review generated scene cards and record approvals before scenes are built or rendered.
- **Dual rendering engines** — Remotion (React/TypeScript) for layout, text, and UI-style scenes; Manim (Python) for mathematical/procedural animation, rendered to transparent WebM assets; "Mixed" scenes combine both side by side.
- **Shared visual libraries** — recurring figures (e.g. a car dataset scatter/regression, a span-and-projection diagram) live once in `manim_lib/` and `remotion/src/components/` so they render identically wherever they're reused.
- **Word-synced animation beats** — `scripts/sync_frames.py` converts specific narration words into scene-local frame numbers, which both Remotion (`useCurrentFrame()`) and Manim (`self.until(t)`) use to time animation beats.
- **Resilient rendering** — a failing Manim scene, a throwing Remotion scene, or a missing asset degrades to a labelled placeholder instead of stopping the whole pipeline.
- **Auto-generated timeline** — `scripts/build_timeline.py` regenerates the Remotion scene registry and frame ranges from `segments.json`, so the master composition (`MainComposition.tsx`) never needs manual edits when scenes are added.
- **End-to-end orchestration** — `scripts/run_pipeline.py` runs audio → transcribe → segment → manim → timeline in order, with `--from` / `--to` stage selection and a `--quality preview|final` switch, and stops for approval before rendering/composing.

## Tech Stack

- **Python 3.11** — pipeline scripts (`scripts/*.py`) and animation code
  - `manim==0.20.1` (declared in `requirements.txt`; transitive deps resolved by pip)
  - Standard library `http.server` for the local review UI (no web framework dependency)
- **TypeScript / React 19** — Remotion composition layer (`remotion/`)
  - `remotion` / `@remotion/cli` 4.0.502
  - `typescript` 5.7.2
- **Windows PowerShell** — `tts/synthesize.ps1` (SAPI5 narration + word marks via embedded C#/`System.Speech.Synthesis`), `scripts/setup.ps1` (environment bootstrap)
- **FFmpeg** — converts Manim's `.mov` (qtrle/argb, alpha-preserving) output to VP9 WebM with alpha for Remotion compositing
- **LaTeX (MiKTeX) / dvisvgm** — required by Manim for mathematical typesetting
- **Node.js / npm** — runs the Remotion toolchain
- **JSON** as the interchange format between every pipeline stage (`word_timestamps.json`, `segment_spec.json`, `segments.json`, `scene.json`, generated Remotion registry files)

## Architecture

```mermaid
flowchart TD
    Script["input/script.txt<br/><i>immutable narration</i>"]

    subgraph Audio["Stage 1-2: Narration & Timing"]
        TTS["tts/synthesize.ps1<br/>Windows SAPI5 voice"]
        GenAudio["scripts/generate_audio.py"]
        Transcribe["scripts/transcribe.py"]
        TransCfg["transcription/*<br/>local_provider.py / service_provider.py<br/>config.json (provider: local|service)"]
        Audio_wav["input/audio.wav"]
        Timestamps["input/word_timestamps.json"]
    end

    subgraph Plan["Stage 3-4: Planning & Segmentation"]
        Spec["planning/segment_spec.json<br/><i>hand/AI-authored judgement</i>"]
        Segment["scripts/segment.py"]
        Segments["planning/segments.json<br/>scenes/scene-XXX/scene.json<br/>visual_plan.md"]
        Review["scripts/review_plan.py<br/>local browser review UI"]
        Approval["planning/plan_review.json"]
    end

    subgraph SceneCode["Stage 5: Scene Code"]
        SyncFrames["scripts/sync_frames.py<br/>word -> scene-local frame"]
        ManimScenes["scenes/scene-XXX/manim/scene.py<br/>uses manim_lib/*"]
        RemotionScenes["remotion/src/components/*<br/>SceneXXX.tsx"]
    end

    subgraph ManimRender["Stage 6: Manim Rendering"]
        RenderManim["scripts/render_manim.py"]
        BuildDir["%LOCALAPPDATA%/explainer-manim<br/>(clean build path)"]
        FFmpeg["ffmpeg: .mov -> VP9 WebM (alpha)"]
        WebM["remotion/public/manim/*.webm"]
    end

    subgraph RemotionApp["Stage 7-8: Composition & Render"]
        BuildTimeline["scripts/build_timeline.py"]
        Generated["remotion/src/generated/<br/>scenes.ts, registry.ts"]
        MainComp["remotion/src/MainComposition.tsx<br/>+ SceneFrame / ManimLayer components"]
        Studio["npm run studio<br/>(Remotion Studio preview)"]
        RenderCmd["npm run render"]
        Final["output/final/final-video.mp4"]
    end

    Orchestrator["scripts/run_pipeline.py<br/>(runs stages in order, gates on approval)"]

    Script --> TTS --> Audio_wav
    Script --> GenAudio
    Audio_wav --> Transcribe
    TransCfg --> Transcribe
    Transcribe --> Timestamps
    Timestamps --> Segment
    Script -. "sliced by char offset" .-> Segment
    Spec --> Segment
    Segment --> Segments
    Segments --> Review --> Approval
    Approval -- "gates" --> RenderManim
    Approval -- "gates" --> BuildTimeline

    Segments --> SyncFrames
    Timestamps --> SyncFrames
    SyncFrames --> ManimScenes
    SyncFrames --> RemotionScenes

    ManimScenes --> RenderManim
    RenderManim --> BuildDir --> FFmpeg --> WebM

    Segments --> BuildTimeline
    BuildTimeline --> Generated
    WebM --> MainComp
    RemotionScenes --> MainComp
    Generated --> MainComp
    Audio_wav -. "staticFile audio" .-> MainComp

    MainComp --> Studio
    MainComp --> RenderCmd --> Final

    Orchestrator -.orchestrates.-> GenAudio
    Orchestrator -.orchestrates.-> Transcribe
    Orchestrator -.orchestrates.-> Segment
    Orchestrator -.orchestrates.-> RenderManim
    Orchestrator -.orchestrates.-> BuildTimeline
```

## Project Structure

```
input/script.txt              Immutable narration script (source of truth)
requirements.txt              Python dependency: manim==0.20.1

scripts/
  run_pipeline.py             Orchestrates all stages in order (audio -> transcribe -> segment -> manim -> timeline)
  generate_audio.py           Stage 1: narration synthesis (wraps tts/synthesize.ps1)
  transcribe.py                Stage 2: word timestamps, calibrated against SAPI marks or external service
  segment.py                   Stage 3: expands segment_spec.json into scenes.json, scene folders, visual plans
  review_plan.py               Stage 4: local browser UI for reviewing/approving generated scene cards
  sync_frames.py                Converts narration words to scene-local frame numbers for scene code
  render_manim.py               Stage 6: renders Manim scenes to transparent WebM, copies into remotion/public
  build_timeline.py             Stage 7: regenerates Remotion's generated scene registry/timeline from segments.json
  copy_assets.py                 Copies rendered/static assets into place
  setup.ps1                      Bootstraps the Python venv, installs deps, checks for ffmpeg/latex/node

tts/synthesize.ps1              Windows SAPI5 narration + word-mark capture (C# via System.Speech.Synthesis)

transcription/
  config.json                   Selects "local" (SAPI-derived) or "service" (external API) timestamp provider
  local_provider.py             Calibrates SAPI word marks against real audio
  service_provider.py           Client for an external transcription/timestamp service (not yet wired up)
  schema.py                     Shared word-timestamp schema

planning/
  segment_spec.json             Hand/AI-authored: where each idea/scene starts and which engine renders it
  pipeline_flow.mmd             Author's own Mermaid diagram of the pipeline stages
  segments.json / plan_review.json / visual_plan.md   Generated planning artifacts (produced by segment.py / review_plan.py)

scenes/scene-XXX/               Per-scene folder (one per segmented idea), e.g. manim/scene.py Manim source

manim_lib/                      Shared Manim building blocks
  base.py                       Base ExplainerScene (until()/wait_until()/budget() timing helpers)
  cars.py                       Shared car dataset, least-squares fit, axes, residuals
  space.py                      Shared span-and-projection figure (2D oblique projection)
  plot.py                       Generic plotting axes for other scenes
  theme.py                      Shared color/typography theme (mirrors remotion/src/styles/theme.ts)

remotion/                       Remotion (React + TypeScript) composition/render app
  package.json                  npm scripts: studio, render, still, typecheck
  src/MainComposition.tsx       Master composition; places narration audio + every scene Sequence
  src/Root.tsx / index.ts       Remotion entry points
  src/types.ts                  Shared scene metadata types (SceneMeta, SceneProps)
  src/components/               ManimLayer, SceneFrame/SceneErrorBoundary, explainer.tsx shared UI pieces
  src/styles/theme.ts           Shared color/typography theme (mirrors manim_lib/theme.py)
  src/generated/                Auto-generated scene registry/timeline (never hand-edited)

guidelines/                     Binding style rules: color_palette.md, typography.md, layout_rules.md,
                                 animation_rules.md, engine_selection.md (Remotion vs Manim vs Mixed)

CLAUDE.md                       Detailed working rules for AI agents contributing to this pipeline
```

## Getting Started

Setup and stage commands are taken directly from `scripts/setup.ps1`, `package.json`, and `CLAUDE.md`.

### Prerequisites

- Windows with PowerShell (the pipeline is Windows-specific: SAPI5 TTS, PowerShell setup script)
- Python 3.11 (via the `py` launcher)
- Node.js LTS + npm
- FFmpeg, MiKTeX (LaTeX) + dvisvgm on PATH (required by Manim)

### Install

```powershell
# Creates .venv, installs Python + npm dependencies, checks for required tools
.\scripts\setup.ps1
```

This creates `.venv` with Python 3.11, installs `requirements.txt` via pip, and runs `npm ci` inside `remotion/`.

### Run the pipeline

Always run Python stages through the project's own venv (per `CLAUDE.md`):

```bash
# Full pipeline through segmentation, then stop for review
.venv\Scripts\python.exe scripts\run_pipeline.py --to segment

# Review and approve generated scene cards (opens a local browser UI)
.venv\Scripts\python.exe scripts\review_plan.py

# Resume from a given stage (audio | transcribe | segment | manim | timeline)
.venv\Scripts\python.exe scripts\run_pipeline.py --from manim --quality preview

# Render/build a single scene's Manim asset only
.venv\Scripts\python.exe scripts\render_manim.py --quality preview --scene scene-007

# Regenerate the Remotion timeline after scene changes
.venv\Scripts\python.exe scripts\build_timeline.py
```

### Preview and render video (Remotion)

```bash
cd remotion
npm run studio     # interactive preview in Remotion Studio
npm run render      # -> output/final/final-video.mp4
npm run still        # single-frame preview -> output/previews/frame.png
npm run typecheck    # tsc --noEmit
```

## Environment Variables / Configuration

- `transcription/config.json` — selects the word-timestamp provider:
  - `provider`: `"local"` (default; derives timing from SAPI word marks) or `"service"` (external transcription API, not yet wired up)
  - `service.base_url`, `service.endpoint`, `service.method` — external service connection details (currently blank)
  - `service.auth.token_env_var` — name of the environment variable expected to hold the service's API key (default `TRANSCRIPTION_API_KEY`); no value is set in the repo
  - `service.poll.*` — polling configuration for asynchronous transcription services
- No other secrets or `.env` files were found in the codebase; the pipeline is otherwise entirely local/file-based.
