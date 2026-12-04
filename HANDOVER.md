# VideoPilot: agent handover

Read this file first, then `README.md`, `docs/DECISIONS.md`, `docs/PROJECT_PLAN.md`, `docs/BASELINE_AUDIT.md` and `TASKS.md`.

## Mission
Continue VideoPilot as a standalone local Windows application for tourism video analysis and editing preparation. DaVinci Resolve is the primary NLE target. Do not redesign or rewrite the application from scratch.

## Current repository state
The clean source snapshot is uploaded at `source/VideoPilot_Source_Clean_2026-12-04.zip` (72 files, SHA-256 recorded in README and DEVELOPMENT_LOG). The application source is not yet extracted into the repository tree. The repository already contains project documentation and screenshots. Preserve them.

## First actions for Copilot
1. Inspect `git status`, current branch and recent commits. Do not work on `main`; create a dedicated feature branch.
2. Inspect the uploaded ZIP and its file list. Extract the application source into the repository root, preserving existing docs, screenshots, `.gitignore` and Git history. Do not replace root `README.md` blindly; reconcile source README with current project README.
3. Do not commit the ZIP's generated caches, bytecode, `*.egg-info`, backup config files, local databases, media, logs, models, secrets or virtual environments.
4. Before importing a file that conflicts with an existing repository file, compare both versions and retain the more complete/current content. Record conflicts and rationale.
5. Run tests on Windows in the intended Python 3.11 environment. Record exact command, pass/skip/fail counts and failures. The Linux-host result is 128 passed, 2 skipped, 2 failed; one failure is a Windows-path assertion on Linux, and the other needs investigation.
6. Inspect the current architecture and identify what is already implemented versus missing. In particular inspect `analysis/service.py`, `analysis/vision.py`, database migrations, `transcription.py`, desktop Core/UI and Resolve adapter.
7. Update `TASKS.md`, `DEVELOPMENT_LOG.md` and relevant docs with verified findings. Commit the import and baseline reconciliation separately from application fixes.

## Immediate engineering priorities
- Fix retry safety: the current README/source documentation explicitly warns that partial/failed desktop analysis retries can replace stored frames before a new attempt succeeds. Preserve the last successful run until a replacement is complete and verified.
- Establish independent lifecycle/status for technical cuts, transcription and semantic analysis.
- Design and implement the distinct primary visual interval layer and semantic aggregation layer. Primary frame sampling currently exists at a nominal 10-second interval; semantic variable-length aggregation must be assessed and implemented without conflating it with technical cuts.
- Inspect and reuse earlier VideoAnalyser source where available. Do not claim reuse until that source is located and reviewed.
- Verify all changes on Windows, not only Linux.

## Non-negotiable constraints
- Local-only AI. No cloud API, no automatic model download and no silent cloud fallback.
- Ollama remains a separate service unless the user explicitly approves a changed lifecycle.
- Three independent workflows: technical cut detection, transcription, semantic analysis.
- Primary visual analysis samples sequential nominal 10-second intervals; semantic aggregation merges them into variable-length event scenes.
- Keep primary interval data separate from semantic scenes.
- Preserve successful results on retry.
- Inspect and reuse earlier VideoAnalyser code rather than duplicating it.
- Do not overwrite source media, user databases or existing Resolve projects.
- Verify Resolve API operations against the installed version before claiming support.
- Ask before architecture changes, destructive actions, dependency replacement or scope expansion.

## Agent execution style
Use one bounded work item at a time. Make reversible changes, run targeted tests, then the full suite when appropriate. Keep the Git branch clean and commit with clear messages. Update durable docs in the same commit as meaningful implementation changes. Never report tests or runtime behavior as verified unless actually run and recorded.

## Next recommended work item
Complete source import and Windows baseline reconciliation, then fix retry safety as the first code change. See `TASKS.md`.
