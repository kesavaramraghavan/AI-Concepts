# ReAct and Plan-and-Execute

## 6.1 ReAct — Reasoning and Acting

ReAct is an agent design pattern that alternates between deciding what action to take, executing that action, and observing the result. The next action depends on the previous observation.

This pattern is described in [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629).

### A simple analogy

Imagine finding a book in a library:

1. Search the catalog.
2. Observe the shelf number.
3. Walk to the shelf.
4. Find the book.
5. Return the result.

Each action is guided by what the previous step revealed.

### Architecture

![ReAct architecture](<ReAct diagram.png>)

The notebook demonstrates tools for getting a product price and calculating a total. It also shows an observation-driven agent and a model-driven ReAct loop that chooses actions until it obtains a final result.

This is a small demonstration with a fixed quantity and limited tools. A general agent should validate products and quantities against the original request.

### Production use

- Research assistants
- Customer service agents
- Database agents
- Enterprise knowledge assistants
- Tool-based AI applications

**Remember:** ReAct adapts after each observation.

## 6.2 Plan-and-Execute

Plan-and-execute creates a plan before beginning execution and then completes the planned steps.

Before traveling internationally, you might book flights, reserve accommodation, arrange transportation, and plan destinations. Circumstances may require you to revise the itinerary.

The notebook demonstrates:

- A fixed plan for getting a price, calculating a subtotal and tax, and producing a final total.
- Executing that plan while passing values through a shared state.
- Generating an execution plan with an LLM and validating that the steps match the approved order.

## ReAct vs. Plan-and-Execute

| Feature | ReAct | Plan-and-execute |
|---|---|---|
| Planning | During execution | Before execution |
| Flexibility | High | Depends on replanning |
| Best for | Exploratory problems | Predictable workflows |
| Example | Research assistant | Report generation |
| Main risk | Excessive iterations | Poor initial plan |