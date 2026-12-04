# VideoPilot

VideoPilot is a local-first desktop application and processing engine for cataloguing, analyzing, searching and preparing travel footage for editing. The application is intended to run independently on Windows; VS Code and Copilot are optional development tools, not runtime dependencies.

## Current source snapshot

The initial source snapshot is being onboarded from `VideoPilot_Source_Clean_2026-12-04.zip`. It contains the Python package, tests, configuration, SQL migrations and project documentation. The snapshot is a baseline for reconciliation, not a declaration that every planned feature is complete.

- Python package: `src/videopilot/`
- Tests: `tests/`
- Configuration: `config/default.toml`
- Database migrations: `src/videopilot/db/migrations/`
- Packaging and CLI entry points: `pyproject.toml`
- Search design: `docs/search-architecture.md`
- Project plan: `docs/PROJECT_PLAN.md`
- Decisions: `docs/DECISIONS.md`
- Work queue: `TASKS.md`
- Agent handover: `HANDOVER.md`

## Important status caveat

The source archive's README contains a readiness report and test/runtime claims recorded by its author. Those claims have not yet been independently rerun against this repository snapshot. Treat them as historical evidence, not as current verified CI results. The first engineering task is to reconcile the archive with the live Windows working copy and run the complete test suite in the intended environment.

## Product principles

1. Local-first processing. No cloud AI APIs.
2. VideoPilot is independent of VS Code. Closing VS Code must not stop processing.
3. Ollama is a separate local service accessed through its localhost HTTP API. Do not silently download models or switch to cloud inference.
4. Workflows are independently invokable and independently stateful: technical scene/cut detection, transcription, and semantic analysis.
5. Preserve source media and previously successful results. Retries must not destroy confirmed outputs.
6. DaVinci Resolve is the primary editing target. Verify actual API capabilities before relying on them.
7. Extend and reuse working code. Do not rewrite the project from scratch without an explicit technical case.

## Setup

The project targets Python 3.11 or newer. Verify the current Windows environment before changing the interpreter or dependency set.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[test,desktop]"
python -m pytest -q
```

The exact first-run commands and optional local dependencies must be confirmed against the current source and the user's Windows machine before operational use. Never run real Vision or transcription jobs until the local engine, model and configuration have been explicitly checked.

## Safety and data

- Keep source media outside the repository.
- Keep local databases, cache, logs, temporary files, models and credentials out of Git.
- Never commit `.env`, tokens, passwords, private keys, personal media or machine-specific paths.
- Do not overwrite or migrate the user's working database without a verified backup and explicit approval.
- Keep changes on a feature branch until reviewed, unless the user explicitly directs otherwise.

## Development documents

Read `HANDOVER.md` before making changes. It defines the expected agent workflow and project constraints.
