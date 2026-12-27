# Lineage & Provenance

## Data Lineage

### What is it?
Data lineage tracks how information moves and changes throughout a pipeline.

### Human analogy
Imagine tracking wheat through a supply chain.

Farm → Flour mill → Bakery → Supermarket.

Every stage transforms or transports the material.

### Example 1 — Represent transformation history
The notebook represents a PDF extraction pipeline as a sequence of operations from text extraction through chunking to embedding.

### Example 2 — Track parent and child records
The notebook follows parent links from an embedding back through its chunk, page, and source document.

## Data Provenance

### What is it?
Data provenance describes the origin, ownership, generation history, and supporting evidence of a data item.

### Human analogy
When buying a painting, you want to know who created it, when it was created, and how its authenticity was established.

### Example 1 — Store source information
The notebook records the document, publisher, reporting year, page, parser version, and retrieval date.

### Example 2 — Build a citation-aware answer
The notebook combines an extracted value with its source report and page number so the answer includes supporting evidence.

### Example 3 — Detect source changes
The notebook uses SHA-256 hashes to detect whether source content has changed.

### Lineage vs Provenance

| Lineage | Provenance |
|---|---|
| How did the data move? | Where did the data originate? |
| Transformation history | Source and supporting history |
| Upstream and downstream dependencies | Attribution and authenticity |
| Impact analysis | Evidence verification |

### Production tools

- OpenLineage
- Marquez
- DataHub
- OpenMetadata
- Apache Atlas