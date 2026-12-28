# Sensitive Data Handling

### What is it?
Sensitive data handling involves identifying, minimizing, masking, and appropriately protecting confidential information throughout an AI pipeline.

### Human analogy
Before sharing a document with another department, you remove unnecessary personal information.

### Example 1 — Mask email addresses
The notebook uses a regular expression to replace email addresses with an `[EMAIL]` placeholder.

### Example 2 — Mask fictional phone numbers
The notebook replaces fictional phone numbers in a supported format with a `[PHONE]` placeholder.

### Example 3 — Data minimization
The notebook retains only the fields needed for a support request when constructing an LLM payload.

Regex examples cover only a few formats. They are insufficient as a complete privacy solution.

### Techniques to understand

| Technique | Meaning |
|---|---|
| Masking | Hide selected portions of a value |
| Redaction | Remove sensitive content |
| Pseudonymization | Replace identifiers with substitutes |
| Anonymization | Reduce identifiability to the required standard |
| Encryption | Protect data using cryptographic methods |
| Data minimization | Process only necessary information |
| Retention policies | Control how long information is stored |

### Production areas to consider

- Input documents
- Embeddings and indexes
- Model requests
- Application logs
- Traces
- Generated outputs
- Evaluation datasets
- Backups and caches

**Remember:** Removing personal information from the final response is insufficient if it remains unnecessarily exposed elsewhere in the pipeline.