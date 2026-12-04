# Unified search architecture

## Scope and sources

`videopilot.unified_search.search_unified` coordinates three existing SQLite sources without adding domain tables or migrations:

| Source | Existing data | Search and time range |
| --- | --- | --- |
| `metadata` | `media_files`, `media_streams` | Name/path and stored metadata; no time range |
| `transcript` | `transcription_runs`, `transcript_segments` | Segment text and exact `start_ms`/`end_ms` |
| `visual` | `analysis_runs`, `frames`, `scenes`, `visual_descriptions` | Completed descriptions; scene interval or frame timestamp |

Stale transcript or analysis records are excluded by comparing their stored source fingerprint with the catalogued file. Visual search also uses only the latest complete analysis run matching the current file fingerprint.

## Query execution

The service validates query length, selected sources, filters, sorting and limits before opening SQLite. It reads only persisted catalogue and analysis data: it does not scan directories, decode media, start transcription, call Ollama, or perform semantic inference.

Each source is queried with a bounded `limit + 1` result window. Transcript search reuses the existing lazy FTS5 index. Visual descriptions have a rebuildable FTS5 index, maintained by SQLite insert/update/delete triggers and repopulated if absent or required triggers are missing. Both indexes use Unicode tokenization and prefix terms. If FTS5 is unavailable, the sources use Python casefold tokenization with SQLite substring matching.

Optional source-table absence is represented as `unavailable` for that source. If another requested source succeeds, the overall result is `partial`; if no source is available, it is `unavailable`. Empty text is allowed for metadata filters only. Punctuation-only text does not issue transcript/visual queries. Queries longer than 512 characters and invalid filters raise `SearchError`.

## Result contract

The report contains `status`, `message`, normalized `query`, `count`, `limit`, `truncated`, `sort`, `direction`, per-source status, and `results`.

Each normalized result provides media ID and legacy-compatible ID; source path and name; match type, matched text and rank; nullable millisecond bounds/duration and formatted timecodes; optional scene ID; source provenance; catalogue metadata; file status; and player-neutral navigation.

No confidence value is emitted because lexical ranking is not a calibrated probability. Exact time ranges come from transcript segments or scenes. When a visual match has no scene, the frame timestamp is returned without inventing an end time.

## Merge and order

Results with the same media ID, interval and casefolded normalized match text are merged while retaining distinct source provenance. The best applicable rank is retained. Ordering is stable and deterministic, with exact matches before word-prefix, full-text and metadata matches by default. Within a match class, metadata precedes transcript, which precedes visual descriptions.

## CLI and limits

The `search` command accepts a positional query or the legacy `--query` form. Repeated `--source metadata|transcript|visual` options constrain the search. Existing metadata filters remain available, including catalogue dates. The standalone `transcript-search` command and public `search_media` function remain in place.

The result window is capped at 1,000 per source and final report. Metadata matching is a SQLite substring scan; transcript and visual text use FTS5 when available. Search does not load media files into memory or make per-result database calls. Search is lexical only: user notes/tags, semantic search, embeddings, Visual Monitor and Resolve handoff implementation are future work.
