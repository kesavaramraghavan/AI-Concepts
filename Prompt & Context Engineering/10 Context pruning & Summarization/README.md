# Context Pruning and Summarization

## 10.1 Context Pruning

Context pruning removes information that is irrelevant, redundant, or unnecessary for the current task.

It is like updating a resume for a new role. You remove details that do not help the employer understand your suitability for that position.

The notebook demonstrates:

- **Removing duplicate context:** Repeated statements are included only once.
- **Removing low-relevance chunks:** Text below a relevance threshold is excluded.
- **Pruning conversation history:** Only the recent messages are retained.

In a production system, preserve application instructions, important user constraints, and relevant tool interactions while pruning the context.

## 10.2 Context Summarization

Context summarization compresses long information into a shorter form while attempting to keep the important facts.

It is like turning a 500-page textbook into revision notes.

The notebook demonstrates:

- **Extractive summarization:** It selects existing sentences that contain requested keywords.
- **Abstractive summarization:** An LLM rewrites the document into a shorter sentence while preserving financial numbers.
- **Hierarchical summarization:** Each document is summarized first, and the partial summaries are combined into an executive summary.

## Pruning vs. Summarization

| Pruning | Summarization |
|---|---|
| Removes content | Compresses content |
| Can retain original wording | May rewrite wording |
| Often inexpensive | May require LLM calls |
| Risk of removing evidence | Risk of changing meaning |

**Remember:** Keep original evidence available for citation and verification.