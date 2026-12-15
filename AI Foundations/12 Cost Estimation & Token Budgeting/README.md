# Cost Estimation and Token Budgeting

## 12.1 Cost Estimation

Cost estimation means calculating how much an AI request or workload is likely to cost.

The calculation is similar to an electricity bill. The final amount depends on how much is used and the price for each unit. For language models, the cost usually depends on input and output tokens.

The formula is:

\[
\text{Cost} =
\frac{T_{in}}{1,000,000}P_{in}
+
\frac{T_{out}}{1,000,000}P_{out}
\]

Where:

- \(T_{in}\) is the input tokens.
- \(T_{out}\) is the output tokens.
- \(P_{in}\) is the input price per million tokens.
- \(P_{out}\) is the output price per million tokens.

The notebook uses hypothetical rates of $2 per million input tokens and $8 per million output tokens for learning.

| Token type | Hypothetical price per million |
|---|---:|
| Input | $1.5 |
| Output | $3 |

The notebook code currently uses $1.5 per million input tokens and $3 per million output tokens. Use one consistent set of provider-specific prices in practice.

The notebook demonstrates:

- Calculating the cost of one request.
- Estimating daily and monthly cost from the number of requests.
- Tracking actual token usage from an API response.

The model’s applicable prices should replace these hypothetical prices before billing. Cached tokens, tools, and multimodal inputs may use different rates.

## 12.2 Token Budgeting

Token budgeting means dividing the available token capacity across the parts of an AI request.

It is similar to dividing a monthly salary across rent, groceries, transportation, and savings. In an AI request, the available tokens may be allocated between system instructions, chat history, the user question, retrieved documents, and the generated response.

The notebook uses a 16,000-token context window. After reserving 1,000 tokens for the system prompt, 3,000 for chat history, 500 for the user question, and 2,000 for output, 9,500 tokens remain for retrieved documents.

The document example starts with documents ranked by relevance and selects as many documents as the budget allows. It shows that a 7,000-token budget can include three documents using 6,500 tokens, while different budgets produce different selections.

The output limit example also limits the response to no more than 1,000 generated tokens.

## Production use

- RAG context optimization
- Multi-agent execution budgets
- Customer-level spending limits
- LLM application profitability
- Preventing excessive generation

**Remember:** Cost estimation measures expenditure. Token budgeting controls consumption.
