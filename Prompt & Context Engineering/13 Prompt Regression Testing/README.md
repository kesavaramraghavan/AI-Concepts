# Prompt Regression Testing

Prompt regression testing checks whether changing a prompt, model, or retrieval system breaks behavior that previously worked.

It is similar to a software engineer running unit tests after changing code. AI engineers need tests after changing prompts, models, or supporting systems.

## Notebook examples

- **Create a golden dataset:** A small set of expected sentiment inputs and labels establishes known-good behavior.
- **Evaluate a prompt:** The prompt is run against every test case, and predicted labels are compared with expected labels.
- **Create a deployment quality gate:** The new prompt accuracy is compared with a baseline and allowed drop. The notebook example passes, but the values are illustrative.

Use a sufficiently large evaluation suite and confidence intervals for meaningful release decisions. Small datasets can hide regressions.

## Production metrics

| Metric | What it measures |
|---|---|
| Exact match | Correctly matched answers |
| F1 score | Classification performance |
| Faithfulness | Support from supplied evidence |
| Citation accuracy | Correct source references |
| Schema validity | Correct output structure |
| Abstention accuracy | Handling unavailable information |
| Latency | Response speed |
| Cost | Resource consumption |
| Regression rate | Previously passing cases that now fail |

## Tools to explore

- Pytest
- Promptfoo
- DeepEval
- MLflow
- Langfuse
- Ragas
- Phoenix