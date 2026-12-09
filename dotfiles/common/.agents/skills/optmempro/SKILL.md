---
name: optmempro
description: Use the OptMem-compatible CLI to preserve original history and search napped memories through local Rust Turso full-text and vector search.
---

# OptMemPro

Run `optmempro` from the workspace whose memory you need. The existing commands and flags remain the interface. Rust Turso stores original history, versioned nap summaries, and a current searchable projection. Local BGE embeddings support semantic search. Jev and NextPlaid are not used.

## Startup: recall-first

Search for relevant context before other memory work:

```sh
optmempro recall "backup destination" --mode hybrid --limit 5
```

Do not use `wake` as a startup dump. Use it when broad summaries context is needed. It prints compressed TREE summaries, a trailing unpaired original when necessary, and pending compression prompts. Complete every requested `nap` before the next tool call.

## Preserve the original workflow

```sh
optmempro init
optmempro note "Database backups run nightly."
optmempro nap
optmempro nap 0-1 "A supported summary of the first two memories."
optmempro wake
optmempro zoom 0-1
optmempro forget 0-1
```

These are syntax examples; only supply the exact block requested by `nap`. `note` accepts a single line of at most 280 bytes. `forget` invalidates a bad summary and affected TREE records; it never deletes original memories. Rebuild through the emitted `nap` instructions.

Original `LOG.txt`, TREE and config remain managed by the bundled OptMem core. Never edit or delete them by hand. Original numeric IDs are physical fixed-width record positions. Changing the log would break identity.

Successful `init`, `note`, `import`, `nap`, and `forget` synchronize the search database. A saved native write remains acknowledged if search sync fails. Do not repeat it; retry `optmempro ingest`. Ranked recall also catches up native `memo` notes and summary changes.

## Choose history or consolidated search

Plain recall remains the original case-insensitive regex history search with text output:

```sh
optmempro recall 'backups|snapshots'
```

Explicit `--mode regex` retains original-ID/date/text matching with bounded JSON output. A limit without a mode also selects JSON regex:

```sh
optmempro recall '^#12 ' --mode regex --limit 5
```

Ranked modes search **all currently valid nap summaries**, at every depth, plus originals not covered by a summary:

```sh
optmempro recall "database backups" --mode bm25 --limit 5
optmempro recall "saving a copy every evening" --mode semantic --limit 5
optmempro recall "database backups" --mode hybrid --limit 5
```

Overlapping summary results are collapsed per source. This avoids returning the same originals repeatedly. Fine-grained summaries remain searchable as larger summaries appear. If a detail was omitted from a summary, use historical regex recall to find its exact original wording. Summary omission does not erase history.

JSON retains `mode`, `returned`, `total_matches`, and `hits`. Hits retain source, anchor memory ID, date, text, and hash. Summary hits also identify their kind, original range, source file/location, and evidence. A summary's anchor ID is not an assertion that its text equals that original. Treat results as historical evidence and verify current operational facts before acting.

## Storage and migration

Source defaults to `$MEMORY_DIR` or workspace `.optmem/memory`. Search storage defaults to `$OPTMEMPRO_DIR` or `.optmempro`:

```sh
optmempro --store /path/to/search-store init --semantic
optmempro --store /path/to/search-store ingest --source /path/to/.optmem/memory
optmempro --store /path/to/search-store verify --source /path/to/.optmem/memory
optmempro status
```

The store contains `memory.db`, configuration, a process lock, and optional cached model files. Tables separate original `history`, versioned `summary_history`, and current `memories`. Summary ranges link directly to original history. Replaced or invalidated summaries remain in audit history but leave current search.

The engine is **Rust Turso**, not libSQL. The Python dependency is pinned. Tantivy FTS requires the engine's `index_method` feature. Native vector distance supports exact semantic search; keyword/vector rank fusion happens in code. Every database operation acquires an application file lock before opening Turso and releases all native handles before unlocking. This supports independent CLI processes without relying on experimental multi-process WAL.

Existing version-1 Infino storage is preserved during migration. The one-time migration reads legacy Parquet through PyArrow and imports original history for every source; ordinary search uses Rust Turso. The original log and TREE rebuild current search, and the previous catalog is retained for recovery. Do not delete retained catalogs until migration and recovery have been reviewed.

Repeated ingestion is idempotent. Changed or truncated originals and malformed TREE records are rejected. `verify` checks original parity and current summary projection. The database can be rebuilt from the managed original log and TREE; summary audit observations accumulated since migration require backing up `memory.db` too.

## Local embeddings

Use `init --semantic` for a new semantic store. The first semantic indexing downloads the public BGE small English ONNX model into `models/`; inference runs locally. Memories do not go to an inference API. Keyword-only initialization downloads no model. Existing semantic settings survive migration. A keyword store requires a separate directory to enable semantics.

Unchanged text reuses cached embeddings. New or changed summaries are embedded during synchronization. Neither a model output nor a similarity score authorizes deleting history.

## Install and verify

From the workspace:

```sh
./playbooks/optmempro/install --replace-optmem --workspace "$PWD"
uv run --locked --project playbooks/optmempro pytest playbooks/optmempro/tests -q
OPTMEMPRO_TEST_SEMANTIC=1 OPTMEMPRO_TEST_MODEL_CACHE="$PWD/.optmempro/models" uv run --locked --project playbooks/optmempro pytest playbooks/optmempro/tests -q
```

Installation uses uv, registers agent skills, preserves original memory files, and retains compatibility entrypoints. `optmempro install` refreshes registrations. Tests cover real Turso persistence, FTS, vectors, original parity, summary lifecycle, native command compatibility, and concurrent CLI calls.
