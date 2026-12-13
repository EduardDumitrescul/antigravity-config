# Flashcard Template

````markdown
## Flashcards

###### <Single, unambiguous question testing one fact or trade-off>? #card
<One crisp sentence (~15–20 words max) with **bold** key terms and optional [[Wikilinks]].>

###### <Question for an irreducible set of N items (N)>? #card
- **<Item 1>** — <3–6 words>
- **<Item 2>** — <3–6 words>
````

## Example

````markdown
## Flashcards

###### What happens to RU cost in Cosmos DB when a query omits the partition key? #card
It fans out across all partitions, sharply increasing **Request Unit (RU)** cost and latency.

###### How does Cosmos DB prevent lost updates under concurrent writes? #card
**Optimistic concurrency** via `_etag` — writes fail if the document's tag changed since read.

###### How does Delta Lake guarantee ACID isolation for concurrent readers and writers? #card
Atomic versioned snapshots recorded in the **`_delta_log`** transaction log.

###### Why shouldn't an agent run heavy analytical aggregations directly on Cosmos DB? #card
Cross-partition scans burn high **RU/s** and lack columnar storage or governed BI semantics.

###### What connects an operational Cosmos DB store to a governed Databricks lakehouse? #card
**[[Change Data Capture|CDC]]** (Cosmos DB Change Feed) streaming mutations into Delta Lake.
````
