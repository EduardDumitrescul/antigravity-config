# Design Doc Template

````markdown
# <Design Title>

**Author:** <Name> | **Reviewers:** <Names, or NONE if unspecified>  
**Status:** Draft | Review | Approved | Superseded | **References:** [Related Doc](./related-doc.md)

---

## 1. Context, Goals & Non-Goals

<2–3 sentences stating the problem and why we are solving it now.>

- **Goals:** <Concrete measurable outcomes.>
- **Non-Goals:** <Explicitly out-of-scope items.>

## 2. Proposed Architecture

```mermaid
flowchart LR
    A["Component A"] --> B["Component B"] --> C["Component C"]
```

- **Key decision 1:** <Short rationale.>
- **Key decision 2:** <Short rationale.>

## 3. Alternatives & Trade-Offs

| Dimension | Option A (Chosen) | Option B (Alternative) |
| :--- | :--- | :--- |
| **<Dimension 1>** | ... | ... |
| **<Dimension 2>** | ... | ... |
| **<Dimension 3>** | ... | ... |

*(Choose only the dimensions relevant to this design — e.g., complexity, cost, latency, UX, maintainability, consistency, security.)*

**Verdict:** <1–2 sentences justifying the chosen option.>

## 4. Risks & Limitations

- **Risk / Limitation:** <Impact and mitigation.>

## 5. Open Questions

- **Q1:** <Decision still needed?>
  - **A1:** <Pending | Resolved: decision and brief rationale.>
````

## Example

````markdown
# Session-Scoped Ontology Cache for MCP Server

**Author:** Eduard Dumitrescul | **Reviewers:** None 
**Status:** Draft | **References:** [Cache Key Schema](./cache-schema.md)

---

## 1. Context, Goals & Non-Goals

Repeated Cosmos DB lookups for unchanged entity schemas add ~180 ms
latency per agent tool call and risk RU throttling under concurrent runs.

- **Goals:** Cut p95 schema lookup latency below 20 ms and reduce read RUs by >70%.
- **Non-Goals:** Cross-region cache coherence or caching mutable incident state.

## 2. Proposed Architecture

```mermaid
flowchart LR
    AGENT["LLM Agent"] <--> MCP["MCP Server (In-Memory TTL Cache)"]
    MCP -- "Cache Miss / Write" --> COSMOS["Azure Cosmos DB"]
```

- **Bounded TTL cache:** Keyed by `(entity_type, schema_version)` with 30 s TTL and LRU cap.
- **Write-through invalidation:** Any MCP schema mutation evicts matching keys immediately.

## 3. Alternatives & Trade-Offs

| Dimension | In-Memory TTL (Chosen) | Redis Sidecar |
| :--- | :--- | :--- |
| **Latency** | < 1 ms | 2–5 ms |
| **Infra / Cost** | Zero extra services | Extra managed service + cost |
| **Multi-replica sync** | Eventual (bounded by 30 s TTL) | Immediate shared state |

**Verdict:** In-memory TTL delivers the biggest latency/RU win with zero operational overhead; revisit Redis only when running >3 horizontal replicas.

## 4. Risks & Limitations

- **Stale reads across replicas:** Bounded to 30 s TTL; acceptable for slow-changing schemas.

## 5. Open Questions

- **Q1:** Should `ontology://schema` bypass cache on explicit `?fresh=true`?
  - **A1:** Pending.
````
