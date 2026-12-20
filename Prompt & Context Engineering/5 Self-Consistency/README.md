# Self-Consistency

Self-consistency generates several candidate solutions to the same problem and chooses the answer that appears most often.

The technique improves reasoning performance by sampling diverse solutions and aggregating their final answers. It was introduced in [Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171).

## Human analogy

Ask five analysts to calculate the same financial metric:

| Analyst | Answer |
|---|---:|
| A | 42 |
| B | 42 |
| C | 40 |
| D | 42 |
| E | 41 |

The majority answer is 42 because three analysts selected it. The agreement is 3 out of 5, or 60%.

## Examples

- **Majority voting:** The notebook selects 42 because it has three votes and 60% agreement.
- **Multiple model generations:** Five generations may produce answers such as `['20', '20', '25', '20', '20']`, with `20` receiving four votes.
- **Abstain when agreement is insufficient:** A minimum agreement level can determine whether the majority answer is accepted or sent for manual review.

For a threshold of 70%, the notebook accepts `20` for one set of five answers, while insufficient agreement returns `Manual review`.

## Production use

- Mathematical reasoning
- Complex classification
- Document extraction
- Candidate answer selection
- Evaluation systems

**Remember:** Agreement is different from correctness. Several model calls can return the same incorrect answer.