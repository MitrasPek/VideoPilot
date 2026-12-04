# VideoPilot work queue

Status labels: `TODO`, `IN_PROGRESS`, `BLOCKED`, `DONE`. Update this file when work starts or finishes. Do not mark an item DONE without evidence.

## P0: Establish a trustworthy baseline

- [x] **DONE** Upload clean source snapshot to `source/VideoPilot_Source_Clean_2026-12-04.zip`; verify size and SHA-256.
- [ ] **TODO** Extract source into the repository root on a feature branch, preserving existing documentation, screenshots and history.
- [ ] **TODO** Compare archive with the active Windows working copy and any Copilot changes. Identify authoritative revision before merging.
- [ ] **TODO** Run the full test suite on target Windows/Python 3.11 environment. Record exact command, pass/skip/fail counts and failures.
- [ ] **TODO** Reconcile README status claims with independently verified results.
- [ ] **TODO** Inspect earlier VideoAnalyser source and document reusable modules, dependencies and migration path.

## P1: Protect data and stabilize workflows

- [ ] **TODO** Fix retry safety: partial/failed analysis must not delete or replace the last successful frames/results until a new run completes and is verified.
- [ ] **TODO** Map implementation to three independent workflows: technical cuts, transcription, semantic analysis.
- [ ] **TODO** Identify current data model, migration state, provenance/fingerprints and retry behavior.
- [ ] **TODO** Design/persist separate primary 10-second visual interval records and semantic scene aggregation records.
- [ ] **TODO** Verify re-running semantic aggregation does not repeat primary Vision processing.
- [ ] **TODO** Verify retry safety for transcription and semantic results as well as visual analysis.
- [ ] **TODO** Implement explicit independent per-workflow states in UI and core.

## P2: Local AI and resource lifecycle

- [ ] **TODO** Verify Ollama localhost health and installed model tags without starting Ollama.
- [ ] **TODO** Document actual memory/runtime measurements for available models on the target laptop.
- [ ] **TODO** Design controlled model load/unload lifecycle without implicit downloads or cloud fallback.
- [ ] **TODO** Add bounded sequential processing and clear progress/error reporting.

## P3: DaVinci Resolve integration

- [ ] **TODO** Inventory current adapter and verified Resolve API operations.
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
