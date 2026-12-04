# VideoPilot work queue

Status labels: `TODO`, `IN_PROGRESS`, `BLOCKED`, `DONE`. Update this file when work starts or finishes. Do not mark an item DONE without evidence.

## P0: Establish a trustworthy baseline

- [ ] **TODO** Upload and unpack the clean source snapshot into the repository, preserving the current repository history and screenshots.
- [ ] **TODO** Compare the archive with the current Windows working copy and any Copilot changes. Identify the authoritative revision before merging.
- [ ] **TODO** Inspect repository status, branches and commit history before modifying application code.
- [ ] **TODO** Run the full test suite on the target Windows/Python environment. Record exact command, pass/skip/fail counts and failures.
- [ ] **TODO** Reconcile README status claims with independently verified results.
- [ ] **TODO** Inspect the earlier VideoAnalyser source and document reusable modules, dependencies and migration path.

## P1: Architecture and workflow foundations

- [ ] **TODO** Map existing implementation to the three independent workflows: technical cuts, transcription, semantic analysis.
- [ ] **TODO** Identify current data model, migration state, provenance/fingerprints and retry behavior.
- [ ] **TODO** Design/persist separate primary 10-second visual interval records and semantic scene aggregation records.
- [ ] **TODO** Verify that re-running semantic aggregation does not repeat primary Vision processing.
- [ ] **TODO** Verify retry safety for all successful analysis/transcription results.
- [ ] **TODO** Implement explicit independent per-workflow states in the UI and core.

## P2: Local AI and resource lifecycle

- [ ] **TODO** Verify Ollama localhost health and installed model tags without starting Ollama.
- [ ] **TODO** Document actual memory/runtime measurements for available models on the target laptop.
- [ ] **TODO** Design controlled model load/unload lifecycle without implicit downloads or cloud fallback.
- [ ] **TODO** Add bounded sequential processing and clear progress/error reporting.

## P3: DaVinci Resolve integration

- [ ] **TODO** Inventory the current adapter and verified Resolve API operations.
- [ ] **TODO** Design stable media identity, source fingerprint and proxy/original relationships.
- [ ] **TODO** Specify bidirectional sync, change tracking, conflict handling and user approval.
- [ ] **TODO** Verify read/import/bin/marker/timeline/export operations on a separate test project.
- [ ] **TODO** Protect existing Resolve projects from overwrite.

## P4: Semantic search and AutoClip

- [ ] **TODO** Distinguish current lexical search from future semantic retrieval and embeddings.
- [ ] **TODO** Define Russian vocabulary and English synonyms for the local footage catalogue.
- [ ] **TODO** Design AutoClip retrieval, evidence ranking, exact In/Out selection, story/tempo construction, preview and approval.

## Working rules

- One coherent task at a time; avoid broad rewrites.
- Keep changes small enough to test, but do not build throwaway integrations.
- Update `DEVELOPMENT_LOG.md`, `TASKS.md` and relevant decision/architecture documents in the same change.
- Stop and ask the user before changing architecture, expanding scope, deleting data, replacing dependencies, or overwriting existing project/editor data.
