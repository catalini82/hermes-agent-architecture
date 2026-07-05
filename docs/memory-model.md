# Memory Model

The memory layer is designed to retrieve useful context without turning every past event into prompt bloat.

The important idea is not just “store more.” It is controlled memory: decide when to recall, what to recall, and whether the current session should be ingested at all.

## Memory layers

### Append-only archive

A raw chronological record used for provenance and recovery. It is not automatically injected into context.

### SQLite FTS5 keyword search

Useful for exact names, file paths, terms, commands, project labels, and technical keywords.

### Semantic retrieval

Useful for conceptual similarity when exact wording is unknown.

### Hybrid retrieval with RRF-style ranking

Keyword and semantic results are combined using reciprocal-rank-style fusion so the system can benefit from both precision and semantic recall.

### Context budgeting

Retrieved information must fit into a useful context budget. More context is not always better.

## Recall and ingestion toggles

The memory layer exposes two separate operational controls.

| Control | Meaning |
|---|---|
| Recall On | Relevant memory can be retrieved and injected into the current task context |
| Recall Off | The agent works without pulling prior memory into the prompt/context |
| Ingest On | Safe session output/metadata can be written into memory after the task |
| Ingest Off | The session does not write new memory |

This separation matters because reading from memory and writing to memory are different risk decisions.

## Useful memory modes

| Mode | Behavior | Example use case |
|---|---|---|
| Recall On + Ingest On | Read prior context and write safe new context | Ongoing project work |
| Recall On + Ingest Off | Read prior context but do not store current session | Temporary sensitive work that still needs history |
| Recall Off + Ingest On | Start without prior context but allow selected new facts | Fresh task that may produce reusable notes |
| Recall Off + Ingest Off | No memory read and no memory write | Clean/private/experimental session |

## Main challenge

The hard part is not storing more information. The hard part is deciding:

- what should remain raw history
- what should become a stable fact
- what should be ignored or forgotten
- what should become a reusable workflow
- what should be injected into the current context
- whether the current session should be ingested at all

## Failure modes

- stale context polluting new tasks
- too much irrelevant memory
- missing exact keyword recall
- semantic matches that are conceptually close but operationally wrong
- hidden private data leaking into an output
- memory updates happening without review
- sensitive or temporary sessions being written back when they should not be
- useful continuity being lost when recall is disabled accidentally

## Design goal

Reliable agent memory should help the agent remember the right thing at the right time, while preserving traceability, control, and user choice over memory read/write behavior.
