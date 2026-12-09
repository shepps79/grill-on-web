# Persistence and recovery

## Settled storage direction

Use SQLite, Diesel, and diesel-async with a rational third-normal-form relational design. SeaORM is superseded.

Use Diesel's typed query DSL and generated schema for compile-time query/type checking. This does not replace runtime handling of constraints, locks, I/O failures, migration compatibility, or stale writes. Raw SQL does not acquire all typed-DSL guarantees merely by going through Diesel.

For SQLite, diesel-async provides `SyncConnectionWrapper<SqliteConnection>`: an async-facing interface over blocking SQLite operations with the execution boundary handled by the crate. Do not assume SQLite has become a natively asynchronous database driver.

## Ownership

The application stores interviews, current and historical understanding, drafts, submitted answers, visual presentation descriptions, participants, admission state, and links to harness conversations.

The harness remains authoritative for its native transcript, provider configuration, tool state, and model-context reconstruction. Store the harness type, workspace, and supported native conversation locator rather than inventing universal session portability.

Never rely on an in-memory MCP callback or a browser component as the only record of a pending question.

## Candidate relational areas

These are inputs to the deeper database design, not a finalized schema or generated ORM model.

| Area | Candidate relations/responsibilities |
|---|---|
| Interview identity/state | Interviews, opening statements, lifecycle, owner reference, current revision. |
| Historical state | Interview revisions/checkpoints and versioned content needed to reconstruct them. |
| Exploration | Questions, offered options, parent/dependency relationships, side-quest findings and dispositions. |
| Answers | Submitted answers, selections, qualifications, drafts, authorship, expected/current revisions. |
| Knowledge | Statements and their revisions, kinds, scope/standing, evidence links, dependencies, and supersession. |
| Evidence | Source locators/excerpts and their association with claims or decisions. |
| Fork lineage | New interview to source-checkpoint relations; multiple source rows for composition. |
| Imported context | Item-level source provenance and target-interview standing without rewriting source items. |
| Collaboration | Interview participants, roles, invitations, approvals/revocations, and logical connection/grace state. |
| Harness association | Workspace, harness type, native conversation locator, connection/recovery metadata. |
| Interaction delivery | Stable interaction IDs, pending/answered status, idempotency records, result retrieval. |
| Browser recovery | Ordered event records/cursors and reconstructable presentation checkpoints. |

Normalize real relationships. Do not encode participant lists, option selections, lineage, or current decisions as comma-separated fields or one giant JSON blob.

Opaque OpenUI descriptions, source payloads, or bounded event bodies may be appropriate document values, but must not become the only record of core relationships. Define what is authoritative versus a derived snapshot/projection. Index and foreign-key design follows actual access paths.

## Historical reconstruction

Forking at a past point requires more than an ever-increasing current version number. Retain reconstructable, acknowledged domain revisions and identify the exact source revision for every fork/import.

A conventional versioned relational model is the intended direction. Full event sourcing is not a prerequisite. The storage strategy for historical rows/checkpoints is still open.

Do not conflate:

- A container version used to reject stale edits.
- A historical checkpoint from which understanding can be reconstructed.
- A browser event cursor used to resume delivery.
- A native harness message/session locator.

The same implementation may connect them, but their semantics differ.

## SQL migrations area

Use the latest proposed Rust layout with migrations inside the backend package:

```text
apps/backend/
├── diesel.toml
├── migrations/
│   └── <timestamp>_<description>/
│       ├── up.sql
│       └── down.sql
└── src/infrastructure/storage/
    ├── schema.rs
    ├── models.rs
    └── repositories/
```

Use version-controlled SQL and a reproducible schema-generation process. Verify migrations on a fresh database and relevant upgrades. Document any irreversible migration instead of assuming every schema change has a lossless rollback. Migration application timing and backup policy remain open.

There is no SeaORM migration crate in the chosen direction, and no actual migration is being created in this ideas capture.

## Atomic writes and simple concurrency

Use short transactions for version checks, accepted changes, retained history, and corresponding durable state-change records. Do not hold a database transaction/connection while a person answers a question or a model runs.

Accept one answer for the current pending interaction revision. Retried identical requests should be idempotent. Stale competing writes refresh rather than invoke an automatic merge engine.

Publishing to a browser or delivering to a harness must not be treated as atomically committed merely because a database transaction succeeded. Define retry/reconciliation around those external effects. An outbox or equivalent approach is a candidate, not a mandated platform component.

## Browser transport

Use ordinary HTTP for start/edit/save/submit/defer/reopen/cancel operations and SSE for updates. The stream is delivery, not session ownership.

Proposed recovery sequence:

1. Open a stable interview URL and pass the current access/admission checks.
2. Read a consistent snapshot and its event cursor.
3. Subscribe for events after that cursor.
4. Replay missed events and switch to live delivery without a gap.
5. Ignore already-applied event IDs.
6. Fetch a new snapshot if the replay cursor has expired.

One multiplexed stream per tab avoids a separate connection per question or side-quest. Send heartbeats. Document buffering and long-lived-response requirements for reverse proxies. EventSource reconnects an existing connection automatically; a reopened page must explicitly restore state and establish its new stream.

Keep historical reconstruction independent of SSE event retention: pruning a delivery log must not silently destroy promised historical fork points.

## Browser closure and drafts

A closed tab does not cancel the interview or count as consent. Investigations may finish and questions may remain pending while no browser is present.

Autosave drafts during editing. Only backend-acknowledged data is guaranteed recoverable; a last-second browser-unload save is not a guarantee. Retain enough presentation description to reconstruct the view, not a serialized DOM.

On reconnect, respect guest admission/grace rules before serving snapshots or replay. An event cursor alone cannot authorize a connection.

## MCP and harness recovery

A timed-out or cancelled MCP request cannot later receive a result as if the original call were still open. Persist the interaction and its result, and provide a way to retrieve/re-wait using its stable ID. Do not reissue a question solely because a transport process restarted.

Restoring a saved UI does not prove a native harness run can resume. Reconcile the association with harness-supported session recovery and clearly report when a run is no longer attached. Avoid blindly retrying an accepted agent prompt and generating duplicate work.

Exact timeout/cancellation/backgrounding behaviour requires real-harness tests, in the chosen rollout order.

## Deployment limits

SQLite is appropriate for the local service and can suit a single hosted instance with persistent storage. Multi-user participation does not imply a multi-instance distributed database design. Horizontal scaling, replication, and a hosted relay are not requirements silently introduced by the sharing feature.

Do not log raw invitations, owner capabilities, credentials, or unnecessary sensitive tool output. Retention, backup, deletion, and export policies need explicit follow-up.
