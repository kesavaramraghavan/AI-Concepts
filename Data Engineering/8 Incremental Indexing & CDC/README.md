# Incremental Indexing & CDC

## Incremental Indexing

### What is it?
Incremental indexing updates only new, modified, or deleted data in an index.

### Human analogy
Imagine updating a phone directory containing one million contacts.

If ten phone numbers change, you update those ten records.

### Example 1 — Identify new documents
The notebook compares incoming document IDs with existing document IDs to find documents that need to be inserted.

### Example 2 — Detect modified documents
The notebook calculates SHA-256 hashes for document text and compares them with hashes stored in the existing index.

### Example 3 — Identify deleted documents
The notebook compares the existing document IDs with a complete new source snapshot to find IDs that must be deleted.

This deletion logic requires a complete, authoritative source snapshot. A partial ingestion batch cannot establish that absent documents were deleted.

### Production workflow

![Incremental indexing workflow](./Incremental-Indexing.png)

**Remember:** Changes to embedding models, chunking configurations, permissions, and metadata may require updates even when source text is unchanged.

---

## CDC — Change Data Capture

### What is it?
CDC identifies changes occurring in a source database and propagates them to downstream systems.

### Human analogy
Instead of checking your bank balance every second, you receive notifications whenever a transaction occurs.

### Example 1 — Simulate CDC events
The notebook applies `INSERT`, `UPDATE`, and `DELETE` events to maintain a downstream index.

### Example 2 — Prevent duplicate event processing
The notebook uses processed event IDs to skip repeated events.

### Example 3 — Reject stale updates
The notebook compares an event version with the latest version for a document and ignores older updates.

### Production architecture

![CDC event architecture](./CDC-events.png)

### Tools to explore

- Debezium
- Apache Kafka
- AWS DMS
- Apache Flink
- PostgreSQL logical replication

**Remember:** Production CDC consumers need durable checkpoints, idempotent writes, and ordering guarantees appropriate to the source.