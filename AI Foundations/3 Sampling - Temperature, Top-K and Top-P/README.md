# Sampling: Temperature, Top-K, and Top-P

## What this notebook is about

When an AI model generates text, it assigns probabilities to possible next words or tokens. For example, after “I went to the supermarket to buy some…”, it might consider “Milk” more likely than “Chocolate.”

**Sampling** is how the model chooses from those possibilities. This notebook explores three settings that influence that choice: temperature, Top-K, and Top-P.

## What we explored

### 1. Temperature

Temperature changes how concentrated or varied the model’s choices are:

- **Lower temperature** makes likely choices more dominant, which can be useful for predictable tasks.
- **Higher temperature** spreads probability across more choices, which can encourage variety.
- **Temperature 0** may use greedy selection, depending on the model or API.

The notebook demonstrates this with a small set of possible next words and with example prompts. Temperature affects randomness; it does not guarantee that an answer is correct or that repeated responses will be identical.

### 2. Top-K sampling

Top-K limits the model’s choices to the **K most likely candidates**. For example, with K set to 3, the model samples from only the three highest-probability options.

Top-K controls how many candidates remain available.

### 3. Top-P sampling

Top-P, also called **nucleus sampling**, keeps the most likely candidates until their combined probability reaches or passes a chosen threshold.

For example, with Top-P set to 0.80, the notebook adds candidates in probability order until their cumulative probability reaches at least 80%.

Top-P controls how much of the probability distribution is considered.

## Comparing the three

| Setting | What it changes |
|---|---|
| Temperature | How concentrated or varied the probabilities are |
| Top-K | How many candidates can be selected |
| Top-P | How much cumulative probability is included |

These settings are common in language-model tools, but support and behavior can vary between models and APIs.

## Key takeaway

Temperature, Top-K, and Top-P influence how an AI model chooses its next token. They can make responses more predictable or more varied, but the best settings depend on the task and the model.