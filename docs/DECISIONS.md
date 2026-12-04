# VideoPilot: decisions register

This file is the durable record of user-approved product and architecture decisions. New decisions must be appended with date, context and impact. Do not silently reverse an accepted decision.

## D-001: Standalone application
VideoPilot is a standalone local application/engine. VS Code is optional and may monitor/connect to a running instance, but is not required for execution. Closing VS Code must not stop processing.

## D-002: Local AI only
No cloud AI APIs. Ollama is a separate local service accessed through `127.0.0.1:11434`. The current agreed baseline is to check availability and installed models without automatically starting Ollama or downloading models. Any change to this lifecycle requires an explicit decision.

## D-003: Three independent workflows
Technical cut/scene detection, transcription and semantic analysis are separately invokable and independently stateful. They may share stored data but must not be coupled into one mandatory pipeline.

## D-004: Two-pass visual analysis
Primary visual analysis uses sequential nominal 10-second intervals. A second semantic aggregation pass merges neighboring intervals into variable-length scenes according to event/action/context continuity. Preserve both layers and rerun aggregation without repeating primary Vision work when possible.

## D-005: Reuse VideoAnalyser
Inspect the earlier VideoAnalyser source and reuse/adapt proven implementation where appropriate. Do not blindly copy or rewrite it without compatibility review.

## D-006: Resolve is the primary NLE
DaVinci Resolve is the primary editing target; Premiere is later. Design for complete integration, but verify the installed API and actual feature support. Do not overwrite existing Resolve projects.

## D-007: Retry safety
A retry must not destroy previously successful results before the replacement succeeds. Preserve provenance, model/settings versions and media fingerprints.

## D-008: Independent per-workflow status
Each media item displays separate video, transcription and semantic status indicators. Import and scan states are not analysis completion states.

## D-009: User hardware constraints
The target environment is Windows 11 on a laptop with 8 GB RAM and integrated graphics. Favor bounded memory, sequential local inference and real-media validation.

## D-010: Repository as source of truth
Architecture decisions, work items, validation results and handover instructions belong in Git. Agents must read the repository documents rather than rely on chat history.
