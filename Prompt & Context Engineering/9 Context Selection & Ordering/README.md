# Context Selection and Ordering

## 9.1 Context Selection

Context selection chooses which available information to include in an LLM request.

It is like giving a tax accountant only the financial records relevant to taxes rather than every document you have ever owned. A small and relevant context is usually easier for the model to use effectively.

The notebook demonstrates three selection approaches:

- **Keyword-based selection:** It keeps documents containing a required word or phrase. For a carbon-emissions question, it selects the document that mentions “emissions.”
- **Relevance-based selection:** It ranks documents using text relevance scores and then presents the strongest matches first.
- **Selection within a token budget:** It adds relevant documents only while they fit within the available token limit.

## 9.2 Context Ordering

Context ordering determines where selected information appears within the prompt.

It is like arranging an executive report so that important findings appear where readers can notice them easily.

The notebook demonstrates:

- **Ordering by relevance:** The strongest document is placed first, followed by documents with lower relevance.
- **Placing strong evidence toward both ends:** Strong evidence is distributed toward the beginning and end of the context. This is an experimental ordering strategy and should be compared with ordinary relevance ordering.

## Production use

- RAG pipelines
- Enterprise search
- Multi-document question answering
- Long-context applications

**Remember:** Retrieval quality and the placement of retrieved evidence can both affect answer quality.