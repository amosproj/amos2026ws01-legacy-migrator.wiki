**SunsetTracker · AMOS Winter Semester 2026/27 · Technical Design Documentation**

[GitHub Wiki](https://github.com/amosproj/amos2026ws01-legacy-migrator/wiki/Technical-Design-Documentation)

## Architectural goal

SunsetTracker helps teams understand what has moved from a legacy system to its target and which dependencies remain. It analyzes pinned Git revisions and makes the resulting knowledge available through chat, comparisons and arc42 views.

The design separates deterministic analysis from explanation. The `IngestionPipeline` extracts and normalizes facts, the `GraphStore` retains them by snapshot, and chat orchestration retrieves evidence for the model to explain. Each source reference identifies the repository, commit and lines that support the answer.

This document describes the Sprint 06 design with PRs #132–#136 integrated. The Sprint 02 architecture defines the component boundaries. The diagrams below show the mid-project implementation and the remaining target integrations. [Sprint 02 Software Architecture](https://github.com/amosproj/amos2026ws01-legacy-migrator/blob/sprint-05-release/Deliverables/sprint-02/software-architecture.pdf)

## Building blocks and data flows

Solid arrows show flows in the integrated release described here. Dashed arrows show target integrations.

### From Git sources to queryable evidence

```mermaid
flowchart TB
    Git["GitDepot"]
    Ingest["IngestionPipeline"]
    Facts["Canonical handoff"]
    Text["sources.jsonl"]
    Store["GraphStore · Neo4j"]
    Git --> Ingest
    Ingest --> Facts
    Ingest --> Text
    Facts --> Store
```

The loader checks component revisions against `stage.json`. Graphify extracts structure per component. The run records component roots in `code-graphs.jsonl`, observations in `entities.jsonl`, and edges in `relationships.jsonl`. It writes `snapshot-identity.json` and a separate source export. `ingest` exports and persists the facts, and `persist-handoff` imports an existing export into Neo4j. [Ingestion and storage · PR #132](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/132)

<div style="break-before: page;"></div>

### From evidence to chat and architecture views

```mermaid
flowchart TB
    UI["ChatUI"]
    Chat["FastAPI chat"]
    Store["Neo4j"]
    Query["Typed symbol lookup"]
    Text["sources.jsonl"]
    Resolve["Fragment resolver"]
    Model["QueryService + LlmAdapter"]
    Server["External LLM server"]
    UI --> Chat
    Chat --> Query
    Store --> Query
    Query -->|"SourceSpan and stage"| Resolve
    Text --> Resolve
    Resolve --> Model
    Model --> Server
```

The frontend and backend are hosted separately. The backend selects one imported run through `GRAPH_RUN_DIR`. Its manifest identifies the Neo4j snapshot, and the source export supplies the exact text. For the Catalog demo, the backend matches symbol names and endpoint terms in the question. It sends the resolved excerpts to the model and streams those excerpts and the answer through `POST /api/chat` as NDJSON. ChatUI shows the excerpts in source cards with GitHub links pinned to the commit and line range. With a graph run configured, a missing hit or a source revision mismatch produces a visible error. [Chat integration · PR #135](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/135)

```mermaid
flowchart TB
    ChatUI["ChatUI"] -.-> Mcp["McpFacade"]
    Mcp -.-> Chat["Chat orchestration"]
    Mcp -.-> Ingest["Ingestion jobs"]
    ViewsUI["ViewsUI"] -.-> Views["ViewGenerator"]
    Views -.-> Store["GraphStore"]
```

The current chat route and `QueryService` cover the orchestration needed for the Catalog slice. The target `McpFacade` exposes backend capabilities as tools. The target `ViewGenerator` projects the selected graph into arc42 context, building-block and deployment views. The current arc42 views and revision comparisons use demonstration data. Shared legacy and target selection is a separate integration step. [#97](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/97)

## Consolidation contract

**The graph exported by ingestion is canonical.** A `CodeGraph` groups the observations of one component at a pinned revision. Relationships join observation IDs and retain their original edge type and provenance where available. Neo4j is the queryable copy of those facts for a given snapshot. Plaintext stays in the matching source export. [Canonical records](https://github.com/amosproj/amos2026ws01-legacy-migrator/blob/develop/backend/shared_contracts/records.py)

| Work | Contract and implementation status |
| --- | --- |
| **#91–#93 · Shared format** | `SourceSpan` carries repository ID, full commit SHA, normalized path and inclusive line range. Source-backed observations carry a span. External and unresolved observations have explicit variants. Snapshot identity records the source revisions, schema and extraction setup. [PR #106](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/106) · [PR #117](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/117) |
| **#94 · Import** | Neo4j stores entities and relationships by snapshot and preserves their IDs and spans. Reimporting the same handoff preserves the graph state. Import reports malformed rows by file and line and can continue with valid facts. [PR #132](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/132) |
| **#95 · Query** | PR #125 first added a typed Catalog symbol query directly over `entities.jsonl`. PR #133 adds querying against a selected Neo4j snapshot using the same result contract. Results retain symbol identities, names, qualified names and spans. Chat uses this internally. The design of a dedicated `/api/graph` endpoint remains open. [PR #125](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/125) · [PR #133](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/133) |
| **#67 · Source retrieval** | The resolver selects text by stage, repository, commit, path and line range. It returns the excerpt and a commit-pinned GitHub link. `POST /api/source-fragment` exposes that lookup directly. [PR #134](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/134) |
| **#96 · Evidence integration** | The adapter combines each result's `SourceSpan` with its stage to form a `FragmentPosition`. Chat resolves it against the source export and uses the excerpt both in the prompt and in the response. [PR #135](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/135) |

The Catalog slice exercises the shared contract across ingestion, storage, query and retrieval. Full AST body ranges for functions, methods and classes remain a follow-up. [#99 · Contract consolidation](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/99) · [#116 · Full line ranges](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/116)

## Code organization and technology choices

| Layer | Responsibility |
| --- | --- |
| **Application** | `frontend/src/` owns chat, comparisons and arc42 views. `backend/app/` owns HTTP, typed symbol queries, source retrieval and model access. `backend/code-ingestion-pipeline/` owns extraction, export and graph persistence. `backend/shared_contracts/` owns the models that cross those boundaries. |
| **Framework** | React, TypeScript and Vite support the frontend. FastAPI and Pydantic provide the HTTP and validation boundaries. Graphify extracts code structure, and the Neo4j Python driver reads and writes the graph. The MCP SDK belongs at the planned backend tool boundary. |
| **Platform** | Git supplies pinned sources. Neo4j implements the `GraphStore` for the mid-project release. The model runs as a separate service behind the OpenAI-compatible adapter. The demo uses Ollama with `qwen3.5:2b` and Compose runs the import and application services. [Demo runtime · PR #136](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/136) |

## Reference scenario and verification

The reference scenario comes from the Catalog transition between `step-05` and `step-06`. The demo queries the target Catalog service at `step-06`. Asking where its Product and Category endpoints are implemented resolves to the route annotations in `ProductResource.java:28` and `CategoryResource.java:17` at commit `474422cf156eb9bcce4267578b089a15edcc3733`.

The checks cover repeat imports, agreement between the JSONL and Neo4j symbol results, exact source excerpts and links, and a structured error when revisions disagree. The chat test checks that the excerpts reaching the model request are the same excerpts sent to the frontend. [Integration tests](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/135/files)

## Related documentation

- [User Documentation](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/109) covers application workflows.
- [Build and Deployment Documentation](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/111) covers setup, configuration, tests and deployment.