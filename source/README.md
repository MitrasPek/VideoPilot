# Source snapshot import

The clean source snapshot prepared for this repository is:

- File: `VideoPilot_Source_Clean_2026-12-04.zip`
- SHA-256: `4c61afb4cb6feed904a4e98c7eaa594ffaed897de218e6dcc3232343a417e823`
- Contents: 72 files (Python package, tests, SQL migrations, configuration, packaging metadata and README)
- Excluded: Python bytecode/cache directories, generated `videopilot.egg-info` and the timestamped backup of `config/default.toml`

The GitHub connector used for this onboarding can create UTF-8 text files but does not support binary file upload. The ZIP is therefore prepared separately and must be added to this folder through the GitHub web interface, or unpacked locally and committed after source reconciliation.

Expected archive path: `source/VideoPilot_Source_Clean_2026-12-04.zip`.

Do not blindly extract over a newer working tree. First compare the archive against the user's active Windows/Copilot checkout, then preserve the newest work and import only the missing/authoritative files. See `HANDOVER.md` and `TASKS.md`.
