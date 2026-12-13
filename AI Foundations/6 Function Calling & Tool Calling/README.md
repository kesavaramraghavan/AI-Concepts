# Function Calling and Tool Calling

## What is it?

Function calling lets an AI model ask an application to run a specific function. The model suggests the function and provides the required information, but the application performs the actual action.

Tool calling is a broader idea. A tool can be a function, search service, database, or other capability that helps the model complete a task.

## Architecture

<img width="696" height="1484" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/c2d57c09-f6ec-44f1-9135-faa809d9a96f" />


## A simple human analogy

Imagine a CEO asking an assistant:

> “How much laptop inventory do we have?”

The assistant checks the inventory system and gives the answer.

Here, the AI model acts as the assistant. It decides that inventory information is needed and asks the application to check it. The application looks up the real data and sends the result back.

In the notebook, this process is demonstrated with tools that can:

- Check available product inventory
- Find a product’s price
- Use the result to answer the user

## Why it matters

Function and tool calling allow AI applications to work with reliable, outside systems instead of guessing.

The model proposes an action. The application then validates the request, applies permissions and security checks, and executes it.

This approach is useful for:

- AI agents
- MCP integrations
- Customer service assistants
- Database assistants
- Enterprise workflow automation

## Key takeaway

An AI model can decide which tool is needed, but the application remains responsible for checking and running the action safely.
