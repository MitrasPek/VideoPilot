# VideoPilot: project plan and target architecture

Status: agreed product requirements and implementation plan. This document does not assert that the listed features are already implemented.

## 1. Product and operating model

VideoPilot is a standalone local application/processing engine for tourism footage. It owns task execution, media analysis, storage, decisions and project generation. VS Code is an optional development shell/monitor. Closing VS Code must not stop VideoPilot.

- Windows 11 is the primary operating environment.
- Local processing only. No cloud AI APIs.
- Ollama is a separately running local service, reached through `127.0.0.1:11434`.
- Check Ollama availability and installed model tags. Do not automatically start Ollama, download models or unload models without an explicit lifecycle design and user approval.
- DaVinci Resolve is the primary NLE target. Premiere support is later.
- Extend the existing architecture and reuse proven code; do not rebuild from scratch.

## 2. Three independent workflows

### 2.1 Technical scene/cut detection

An independent workflow that detects technical edit cuts/boundaries and records timecodes. It must be reviewable and exportable to Resolve without requiring transcription, Ollama or semantic analysis.

### 2.2 Transcription

An independent audio-to-text workflow with timestamped segments, review and export. It must not require scene detection or semantic analysis.

### 2.3 Semantic analysis

An independently invoked workflow with explicit source selection: video only, audio only, or video plus audio. It can combine existing outputs from the selected workflows to identify events, interesting moments and meaningful segments with exact In/Out points. If required preprocessing is missing, explain what is missing and offer to run it. Do not conflate technical cut detection, frame description and semantic episode understanding.

All three workflows share a media identity and common data model but retain independent states and results. Do not rerun completed work unnecessarily. A failed retry must not delete successful prior results.

## 3. Two-pass visual understanding

Retain the proven approach from the earlier VideoAnalyser project. Inspect its actual source before deciding what can be reused.

### Pass A: primary interval analysis

- Process sequential nominal 10-second intervals; the final interval may be shorter.
- Extract frames according to the verified VideoAnalyser implementation and current hardware constraints.
- Use the selected local Vision model to describe observable content, objects, people, actions, setting and notable features.
- Persist each interval's start/end, frame references, description, model and settings.
- Keep these primary interval records as a durable layer.

### Pass B: semantic aggregation

- Analyze neighboring interval results for event/action/place/context continuity.
- Merge intervals into variable-length semantic scenes based on content, not fixed 10-second grouping.
- Detect semantic transitions and refine true In/Out boundaries using available evidence.
- Preserve primary interval analyses. Re-running aggregation with another model/settings must not require repeating frame extraction and Vision analysis when the primary layer remains valid.

Technical cuts are a separate signal. A semantic scene may span multiple technical cuts if the content represents one continuing event.

## 4. Resolve integration

Design the data model and exchange architecture for the complete target now, even if implementation is staged.

Target capabilities:
- Read existing Resolve projects and media library.
- Import VideoPilot media into Media Pool and organize Bins.
- Transfer technical cuts/timecodes/markers, transcripts, semantic analysis and selected clips.
- Create/export timelines and sequences.
- Track synchronization changes and versions; require user-controlled application.
- Preserve original media and support proxy workflows. Use stable media IDs plus fingerprints/checksums; validate duration, frame rate and timebase. Prefer original media with attached proxies where supported. Verify installed Resolve API support before promising functionality.
- Protect existing projects and results from accidental overwrite.
- Use FCPXML only as a user-selected fallback where appropriate.

Resolve must already be running for live API use. Do not launch it automatically. Treat IntelliSearch as supplementary; its full hit/segment retrieval is not yet confirmed. VideoPilot needs its own Russian-language catalogue with English search synonyms.

## 5. AutoClip target

Interpret a creative request, retrieve relevant clips, combine visual/speech/audio evidence, rank candidate segments, choose precise In/Out points, construct a story with suitable tempo and duration, show a preview and rationale, then require user approval before transfer to Resolve.

## 6. Status UI

Each media item must show three independent workflow statuses: video/scene, transcription/audio and semantic analysis.

Status meanings:
- Grey: not processed.
- Yellow: queued/waiting.
- Blue: processing.
- Green: successful.
- Red: error.
- Purple: partial result or review required.

Do not color the whole row. Put distinct indicators next to the filename, with text/tooltips as well as color. An error remains red; use purple for partial/review only when there is no error. Import/cataloguing is not analysis. Scanning does not mean analysis. “Completed” requires confirmed results.

## 7. Hardware and quality constraints

The current target laptop is modest (Ryzen 5 5625U, 8 GB RAM, integrated Radeon). Design for sequential inference, bounded frame/image sizes, controlled caches and clear resource limits. Do not assume large Vision models will fit or run acceptably. Validate on real representative footage before declaring readiness.

## 8. Required validation

- Independent execution and status for all three workflows.
- Correct 10-second primary intervals, including a shorter final interval.
- Semantic aggregation creates variable-length scenes and can be rerun independently.
- Retry safety preserves prior successful outputs.
- No cloud inference and no automatic Ollama/model downloads.
- Resolve handoff is verified against the installed version and a separate test project; existing user projects remain untouched.
- Tests pass in the target Windows environment, plus documented runtime checks on representative media.
