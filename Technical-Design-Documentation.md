**SunsetTracker · AMOS Winter Semester 2026/27**
## Architectural goal

SunsetTracker helps teams understand what has moved from a legacy system to its target and which dependencies remain. It analyzes pinned Git revisions and makes the resulting knowledge available through chat, comparisons and arc42 views.

The design separates deterministic analysis from explanation. The `IngestionPipeline` extracts and normalizes facts, the `GraphStore` retains them by snapshot, and the `ChatOrchestrator` retrieves evidence for the model to explain. A migration claim can then be traced to the repository, commit and lines that support it.

## Building blocks and data flows

Solid arrows show integrated flows. Dashed arrows show target integrations. Each box identifies whether the component is integrated, available as a branch prototype, or planned.

### From Git sources to queryable evidence

```mermaid
flowchart LR
    Git["GitDepot<br/>Pinned checkouts integrated"]
    Ingest["IngestionPipeline<br/>Graphify integrated"]
    Facts["Canonical graph facts<br/>Integrated"]
    Store["GraphStore<br/>Import and storage planned"]
    Query["Graph queries<br/>Typed models integrated, retrieval planned"]
    Fragment["Source fragment resolver<br/>Branch prototype"]
    Git -->|"Pinned revisions"| Ingest
    Ingest -->|"Versioned JSONL"| Facts
    Facts -.->|"Idempotent import · #94"| Store
    Store -.->|"Facts from selected snapshots · #95"| Query
    Query -.->|"SourceSpan and stage · #96"| Fragment
    Git -.->|"Source loaded at the pinned commit"| Fragment
```

The loader verifies the selected stage's component commits against `stage.json` and exports source text and metadata in `sources.jsonl`. Graphify extracts structure per component. The normalizer emits component roots in `code-graphs.jsonl`, observations in `entities.jsonl`, and edges in `relationships.jsonl`. These files form the storage handoff. [Ingestion pipeline](https://github.com/amosproj/amos2026ws01-legacy-migrator/blob/sprint-05-release/backend/code-ingestion-pipeline/README.md)

### From evidence to chat and architecture views

```mermaid
flowchart TB
    subgraph Presentation["Presentation tier"]
        ChatUI["ChatUI<br/>Integrated"]
        ViewsUI["ViewsUI<br/>Demo views integrated"]
    end
    subgraph Domain["Domain tier · Python / FastAPI"]
        HTTP["HTTP chat and QueryService<br/>Integrated"]
        MCP["McpFacade<br/>Planned"]
        Chat["ChatOrchestrator<br/>Evidence flow planned"]
        Ingest["IngestionPipeline<br/>CLI integrated"]
        Views["ViewGenerator<br/>Graph projection planned"]
        LLM["LlmAdapter<br/>Integrated"]
    end
    subgraph Persistence["Persistence tier"]
        Store["GraphStore<br/>Planned"]
    end
    Server["LlmServer<br/>External, supported when configured"]
    ChatUI -->|"HTTP and NDJSON"| HTTP
    HTTP -->|"Current model call"| LLM
    LLM -->|"OpenAI-compatible HTTP"| Server
    ChatUI -.->|"Tool calls"| MCP
    MCP -.->|"Delegate request"| Chat
    MCP -.->|"Start analysis"| Ingest
    HTTP -.->|"Question and snapshot scope"| Chat
    Chat -.->|"Retrieve evidence through graph queries"| Store
    Chat -.->|"Prompt and evidence"| LLM
    Chat -.->|"Cited answer via API"| ChatUI
    ViewsUI -.->|"Request scoped arc42 view"| Views
    Views -.->|"Read scoped graph"| Store
```

The frontend and backend are hosted separately. The current HTTP path streams model output, and the evidence cards, arc42 views and revision comparisons use demonstration data. The target `ChatOrchestrator` combines typed graph results with resolved source fragments. The `ViewGenerator` projects the selected graph into context, building-block and deployment views. Shared legacy and target selection across views is tracked in #97. [Backend API](https://github.com/amosproj/amos2026ws01-legacy-migrator/blob/sprint-05-release/backend/app/main.py) · [#26](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/26) · [#97](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/97)

## Consolidation contract

**The graph exported by ingestion is the canonical graph.** A `CodeGraph` groups the observations of one component at a pinned revision. Symbol observations are nodes. Relationship records connect their observation IDs and preserve the original edge type and provenance where available. Graph storage preserves these identities and semantics when it loads the records. Additional component links can build on the same subgraphs. [Canonical records](https://github.com/amosproj/amos2026ws01-legacy-migrator/blob/sprint-05-release/backend/shared_contracts/records.py) · [Schema decision](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/78#issuecomment-6976542830)

| Work | Contract and implementation status |
| --- | --- |
| **#91–#93 · Shared position and fact format** | Integrated. `SourceSpan` carries repository ID, full commit SHA, normalized file path and inclusive line range. Source-backed observations carry the span. External and unresolved observations have explicit variants. The analysis snapshot ID includes source revisions, schema, extractors and extraction configuration. [PR #106](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/106) · [PR #117](https://github.com/amosproj/amos2026ws01-legacy-migrator/pull/117) |
| **#94 · Import** | Planned. Validate and load canonical facts by snapshot, preserving identities and evidence. A repeat import of the same facts yields the same graph state. Malformed records produce structured errors. [#94](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/94) |
| **#95 · Query** | Typed result models are integrated. Retrieval over loaded facts is planned. Symbol results carry their identifiers, names and typed `SourceSpan`. The public shape of a dedicated graph API is still open. [#95](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/95) |
| **#96 and #67 · Resolve** | The resolver exists on a feature branch. The planned adapter combines the query result's `SourceSpan` with its stage context, resolves the exact source, and returns the excerpt and Git link. A commit mismatch or unavailable fragment produces an explicit error. [#96](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/96) · [#67 scope decision](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/67#issuecomment-6771539866) |

## Code organization and technology choices

| Layer | Responsibility |
| --- | --- |
| **Application** | `frontend/src/` owns the React and TypeScript views. `backend/app/` currently owns HTTP, query handling and model access. The ingestion CLI and its adapters live in `backend/code-ingestion-pipeline/`. `backend/shared_contracts/` owns the Pydantic models and schema generation used across the backend. |
| **Framework** | React and Vite support the frontend, FastAPI and Pydantic provide the API and validation boundaries, and Graphify provides structural extraction. The Sprint 02 design places the planned MCP SDK integration at the backend boundary. |
| **Platform** | Git supplies pinned sources, and the model runs as a separate service, for example Ollama, behind the OpenAI-compatible adapter. The `GraphStore` is the persistence boundary for graph facts and their provenance. |

The #94 import contract defines the behavior the selected engine must support. [Sprint 02 Software Architecture](https://github.com/amosproj/amos2026ws01-legacy-migrator/blob/sprint-05-release/Deliverables/sprint-02/software-architecture.pdf) · [#94](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/94)

## Reference scenario and verification

Use the Catalog transition from `step-05` to `step-06` to demonstrate the consolidation. Import the `step-06` facts twice, check that the graph state is stable, and query two symbols in different files. Each result should resolve to the expected text and Git link at the selected commit. A stale commit should produce a structured error.

## Related documentation

- **User Documentation** covers application workflows. [#109](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/109)
- **Build and Deployment Documentation** covers setup, configuration, tests and deployment. [#111](https://github.com/amosproj/amos2026ws01-legacy-migrator/issues/111)