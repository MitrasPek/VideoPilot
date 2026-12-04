# VideoPilot

VideoPilot is a local-first desktop application and processing engine for cataloguing, analyzing, searching and preparing travel footage for editing. The application is intended to run independently on Windows; VS Code and Copilot are optional development tools, not runtime dependencies.

## Source snapshot

The clean source snapshot has been uploaded to `source/VideoPilot_Source_Clean_2026-12-04.zip`.

- 72 files, 145,533 bytes compressed, 542,366 bytes uncompressed
- SHA-256: `4c61afb4cb6feed904a4e98c7eaa594ffaed897de218e6dcc3232343a417e823`
- Includes the Python package, tests, SQL migrations, configuration, packaging metadata and source README.
- Excludes Python bytecode/cache directories, generated `videopilot.egg-info` metadata and a timestamped backup of `config/default.toml`.

The ZIP is an uploaded baseline snapshot. The application source has not yet been extracted into the repository tree. See `HANDOVER.md` for the safe import procedure.

## Product principles

1. Local-first processing. No cloud AI APIs.
2. VideoPilot is independent of VS Code. Closing VS Code must not stop processing.
3. Ollama is a separate local service accessed through its localhost HTTP API. Do not silently download models or switch to cloud inference.
4. Workflows are independently invokable and independently stateful: technical scene/cut detection, transcription, and semantic analysis.
5. Preserve source media and previously successful results. Retries must not destroy confirmed outputs.
6. DaVinci Resolve is the primary editing target. Verify actual API capabilities before relying on them.
7. Extend and reuse working code. Do not rewrite the project from scratch without an explicit technical case.

## Initial validation

A Linux-host test run against the uploaded ZIP, with `PYTHONPATH=src`, produced **128 passed, 2 skipped, 2 failed**. The failures were:
- `tests/test_catalog.py::test_windows_path_is_stored_without_separator_changes`: this test explicitly expects Windows path separators, but the test ran on Linux.
- `tests/test_intelligence_foundation.py::test_knowledge_loader_is_read_only_and_separates_tasks_from_moments`: expected `ready`, received `not_available`; this requires investigation and a Windows rerun.

This is not a Windows baseline and must not be presented as a fully passing test suite. See `docs/BASELINE_AUDIT.md`.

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
