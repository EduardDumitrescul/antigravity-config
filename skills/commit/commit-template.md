# Commit Message Template

```text
<Imperative title, max 72 characters, no trailing period>

<Paragraph 1: Explain WHY this change is being made. Wrap lines at 72
characters.>

<Paragraph 2 (optional): Briefly explain HOW it is done at a high level
— do not walk through or explain the code.>

<Paragraph 3 (optional): Concisely mention any quirks, caveats, or edge
cases if applicable.>

Testing:
- <test_method_name> [added]
- <test_method_name> [modified]
- <test_method_name> [added, parameterized]
- <test_method_name> [removed]

<Optional links/paths to high-level reference docs (design docs, architecture diagrams, ADRs) — never list touched files>
```

## Test Tags

- `[added]` — new test method
- `[modified]` — existing test updated for new or changed behavior
- `[parameterized]` — test converted to or written with parameterized inputs (can combine, e.g., `[added, parameterized]`)
- `[removed]` — obsolete test method deleted

## Example

```text
Cache ontology lookup results per agent session

Repeated graph queries for unchanged entity schemas were adding
~180ms of latency per tool call and hitting Cosmos DB RU limits under
concurrent agent runs.

Introduces a bounded in-memory TTL cache in the MCP server keyed by
entity type and schema version, invalidated when a write tool mutates
the ontology.

Cache is per-process and does not sync across horizontal replicas;
short TTL (30s) bounds staleness until distributed invalidation is
added.

Testing:
- test_ontology_cache_hit_skips_cosmos [added]
- test_ontology_write_invalidates_cache [added, parameterized]
- test_lookup_entity_schema [modified]

docs/architecture/ontology-memory.md
```
