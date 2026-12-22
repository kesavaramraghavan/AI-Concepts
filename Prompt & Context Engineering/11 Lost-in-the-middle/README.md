# Lost-in-the-Middle

Lost-in-the-middle describes a phenomenon where some language models perform worse when relevant information appears in the middle of a long context.

Research has documented substantial position-dependent performance in certain long-context tasks. The effect varies across models and workloads.

This concept is discussed in [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172).

## A simple analogy

Imagine listening to a two-hour lecture. You may remember the introduction and conclusion better than information presented halfway through.

## Illustrative accuracy

| Evidence position | Hypothetical accuracy |
|---|---:|
| Beginning | 95% |
| First quarter | 85% |
| Middle | 65% |
| Last quarter | 83% |
| End | 94% |

These numbers illustrate the phenomenon. They are not measured benchmark results.

## Notebook experiment

The notebook creates a 100-document context and places an important budget fact at positions 0, 25, 50, 75, and 100. It asks the model for the Project Aurora budget and compares the answer with the expected value.

The small experiment returns 100% accuracy at every tested position, so it does not demonstrate a lost-in-the-middle effect. Meaningful evaluation requires many questions, different context lengths, and varied documents.

## Mitigation techniques

- Retrieve fewer irrelevant documents.
- Rerank retrieved evidence.
- Remove duplicated context.
- Experiment with evidence positioning.
- Preserve important evidence during compression.
- Break large documents into smaller tasks.

**Remember:** A large context window does not guarantee effective use of every token.