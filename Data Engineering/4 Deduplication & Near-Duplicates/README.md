# Deduplication & Near-Duplicates

## Exact Deduplication

### What is it?

Exact deduplication identifies identical documents or records.

### Human analogy

If someone emails you the same PDF five times, you need only one content copy while retaining any necessary source records.

### Examples

- **Remove duplicate strings:** The notebook converts a list of documents to unique strings while preserving the first occurrence of each value.
- **Hash-based deduplication:** The notebook calculates a SHA-256 fingerprint for each document and adds its fingerprint to a set only when it has not been seen before.
- **Normalize before hashing:** The notebook lowercases text, collapses whitespace and trims surrounding whitespace before calculating the hash.

Normalization can make formatting differences disappear. Keep raw hashes as well as normalized hashes because normalization can erase meaningful distinctions.

The notebook compares:

```text
"Revenue                   Increased by 10%"
```

with:

```text
"revenue increased by 10%"
```

After normalization and hashing, the comparison returns `True`.

## Near-Duplicate Detection

### What is it?

Near-duplicate detection identifies documents with highly similar content even when they are not identical.

### Human analogy

Two students submit essays with nearly identical content but slightly different wording.

### Examples

- **Jaccard similarity:** The notebook compares word sets and reports the size of their intersection as a proportion of their union. The example changes `10 percent` to `12 percent`, so the documents remain similar but are not identical.
- **Fuzzy matching:** RapidFuzz compares reordered and changed title strings using `token_sort_ratio`.
- **MinHash:** The notebook converts document words into 128-permutation MinHashes and compares their estimated Jaccard similarity.

### Comparison

| Technique | Best for |
|---|---|
| SHA-256 | Exact file duplicates |
| Normalized hash | Formatting differences |
| Jaccard | Shared words or shingles |
| RapidFuzz | Similar titles and short strings |
| MinHash + LSH | Large-scale duplicate discovery |
| Embedding similarity | Semantically similar documents |

**Experience tip:** Never automatically discard revised financial reports solely because their similarity is high. A single changed number may represent the most important update.