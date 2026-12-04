# Copilot task: source onboarding, then retry-safety fix

Read `HANDOVER.md`, `README.md`, `docs/DECISIONS.md`, `docs/PROJECT_PLAN.md`, `docs/BASELINE_AUDIT.md` (if present), and `TASKS.md` before editing.

## Phase 1: import and reconcile the source

1. Start from the latest `main`; create a feature branch named `feature/source-onboarding-and-retry-safety`.
2. Inspect `source/VideoPilot_Source_Clean_2026-12-04.zip` and extract its source files into the repository root.
3. Preserve existing project documentation, screenshots, `.gitignore` and Git history. Reconcile rather than blindly overwrite root `README.md`.
4. Exclude bytecode, cache folders, generated `*.egg-info`, backup configs, databases, logs, local media, models, virtual environments and secrets.
5. Check every conflicting path. Preserve the more complete/current version and document conflicts.
6. Confirm the resulting source tree includes `src/videopilot/`, `tests/`, `config/`, `pyproject.toml`, and SQL migrations.

## Phase 2: reproduce and classify baseline tests

1. Use Python 3.11 on Windows if available in the agent environment; otherwise state clearly that Windows verification remains pending.
2. Run the full suite and record the exact command and pass/skip/fail counts.
3. Linux reference result from the uploaded archive: 128 passed, 2 skipped, 2 failed. One failure is a Windows-path separator assertion executed on Linux. The other is `test_knowledge_loader_is_read_only_and_separates_tasks_from_moments`, which expected `ready` but got `not_available`; investigate it, do not dismiss it as a platform issue without evidence.
4. Do not edit tests merely to make the suite green. Fix the underlying defect or explicitly document a justified platform-specific expectation.

## Phase 3: fix retry safety only

The source README states that partial/failed desktop analysis retries can replace stored frames before a new attempt succeeds. This violates the requirement to preserve previously successful results.

1. Trace the full analysis run lifecycle in `src/videopilot/analysis/service.py`, database schema/migrations and desktop Core/UI.
2. Confirm precisely where the current successful run's frames/scenes/cache references are deleted or replaced.
3. Implement an atomic/safe replacement strategy: keep the previous successful run and its data usable until a new run is fully complete and verified. Failed or partial attempts must remain separately inspectable and must not destroy the last successful output.
4. Preserve source media and existing user databases. Add a migration only if required and backwards-compatible.
5. Add regression tests for: prior successful run remains available after a failed retry; remains available after a partial retry; successful replacement becomes current only after completion; cache cleanup does not invalidate retained results.
6. Run targeted tests, then the full test suite. Record evidence.

## Constraints

- Do not implement the semantic aggregation architecture in this task. First map what exists and report the gap; it is a separate task.
- Do not redesign the app, replace dependencies, or make unrelated refactors.
- Do not change Ollama lifecycle, introduce cloud APIs, auto-download models, or auto-start Resolve.
- Do not touch personal media, local production databases, or existing Resolve projects.
- Do not merge to `main`. Commit the work on the feature branch and report the commit SHA, changed files, test results, and remaining blockers.
- Update `TASKS.md` and `DEVELOPMENT_LOG.md` with verified results in the same branch.
