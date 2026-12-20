# Prompt Chaining and Decomposition

## 4.1 Prompt Chaining

Prompt chaining connects multiple processing steps so that each step receives the output of the previous one.

It is like a news company with separate employees. A journalist collects information, an editor summarizes it, a proofreader checks it, and a publisher prepares the final article. Each person continues work from the previous person’s result.

The notebook demonstrates three chains:

- **Extract, summarize, and translate:** Important facts are extracted, reduced to one sentence, and translated into Tamil.
- **Customer support pipeline:** A complaint is classified, the category is validated, and an acknowledgement is drafted without claiming that a refund was completed.
- **ESG extraction and calculation:** Scope 1 and Scope 2 emissions are extracted, then Python adds them and produces the total.

**Engineering takeaway:** Perform deterministic calculations in Python whenever practical. This keeps calculations accurate and avoids asking a model to perform arithmetic.

## 4.2 Task Decomposition

Task decomposition breaks a complex problem into smaller, independently solvable subtasks.

It is like organizing a wedding. The work can be divided into venue selection, catering, invitations, transportation, and other smaller tasks.

The notebook demonstrates:

- **Manual decomposition:** A financial analysis is divided into revenue, expenses, net income, profit margin, and year-over-year comparison.
- **LLM-generated decomposition:** The model creates an independently verifiable plan for analyzing a sustainability report.
- **Concurrent execution:** Independent financial metrics are extracted at the same time using asynchronous model calls.

## Chaining vs. Decomposition

| Prompt chaining | Task decomposition |
|---|---|
| Connects processing stages | Divides a complex problem |
| Often sequential | Can run subtasks in parallel |
| One output feeds the next step | Subtasks may be independent |
| Example: Extract → Summarize | Example: Extract several metrics |