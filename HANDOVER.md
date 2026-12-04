# VideoPilot: agent handover

Read this file first, then `README.md`, `docs/DECISIONS.md`, `docs/PROJECT_PLAN.md` and `TASKS.md`.

## Mission
Continue VideoPilot as a standalone local Windows application for tourism video analysis and editing preparation. DaVinci Resolve is the primary NLE target. Do not redesign or rewrite the application from scratch.

## Current repository state
The repository was initially a screenshot-only shell. The current onboarding commit adds project documentation. The source archive has been inspected and a cleaned 72-file ZIP prepared, but the application source has not yet been unpacked into this repository. Do not assume the source tree is already present.

## First actions
1. Inspect `git status`, current branch and recent commits.
2. Confirm whether the clean source archive has been uploaded to `source/VideoPilot_Source_Clean_2026-12-04.zip`. If not, stop and request/perform the archive import; do not fabricate missing files.
3. Compare archive contents with the user's current Windows working copy and Copilot work before choosing the authoritative source revision.
4. Extract only after reconciliation. Preserve existing screenshots, history and any newer work.
5. Run tests on Windows in the intended Python 3.11 environment. Record exact results.
6. Update this handover, `TASKS.md` and `DEVELOPMENT_LOG.md` with verified findings.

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
Complete P0 repository/source reconciliation in `TASKS.md`. Only after the source is present and the Windows baseline is verified should implementation work resume.
