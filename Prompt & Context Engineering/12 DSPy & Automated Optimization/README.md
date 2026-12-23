# DSPy and Automated Optimization

## 12.1 DSPy

DSPy is a framework for building language-model programs using task signatures, modules, metrics, and optimizers.

Instead of manually treating every prompt as one-off text, you describe the expected inputs and outputs, provide examples, and measure different implementations systematically.

The human analogy is recipe development. Traditional prompting is like manually adjusting a recipe. DSPy lets you define the desired dish, provide examples, and measure which recipe performs better.

The official documentation is available at [dspy.ai](https://dspy.ai/current/).

### Notebook examples

- **Simple prediction:** A basic question-to-answer signature sends a question to the configured language model.
- **Custom signature:** A ticket classifier defines typed input and output fields for the categories Billing, Delivery, and Account.
- **Reusable module:** An ESG extractor defines reusable extraction behavior for documents and metrics.

## 12.2 Automated Prompt Optimization

Automated prompt optimization searches for instructions, demonstrations, or program configurations that improve a measurable objective.

It is like testing multiple resume versions and tracking which version receives the most interview invitations. The goal is to improve a measured outcome, not just to make the prompt sound better.

The notebook demonstrates:

- **Manual optimization:** It compares candidate prompts against a small validation set and selects the prompt with the highest accuracy.
- **A DSPy training dataset:** Each example contains a ticket and category and marks the ticket as the input.
- **BootstrapFewShot:** A DSPy optimizer uses examples and a metric to build demonstrations for a classifier.

This small dataset demonstrates the DSPy API. Real optimization needs representative training, validation, and held-out test datasets.

## Optimization techniques

| Technique | Purpose |
|---|---|
| Grid search | Compare predefined prompts |
| Random search | Explore alternative configurations |
| BootstrapFewShot | Construct useful demonstrations |
| MIPROv2 | Optimize instructions and demonstrations |
| GEPA | Iteratively improve prompts using evaluation feedback |

**Remember:** Automatically optimizing a poor evaluation metric can make the application worse at the actual business task.