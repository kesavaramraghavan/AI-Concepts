# Context Windows

## What this project is about

This notebook explains how AI models handle limits on the amount of text they can process at one time.

An AI model’s **context window** is the maximum amount of information it can use during a conversation or task. This includes:

- The user’s input
- Previous conversation history
- Extra documents or instructions
- The response the model needs to create

## What we practiced

### 1. Checking whether a request fits the context limit

We created a simple example with:

- A context window of 9,000 tokens
- 7,000 input tokens
- 2,500 reserved tokens for the output

We then checked whether everything fits:

```python
if input_tokens + reserved_tokens > CONTEXT_WINDOW:
    print("Exceeded the context limit")
else:
    print("Context within limit")
```

In this example, the request exceeds the limit because:

```text
7,000 input tokens + 2,500 reserved tokens = 9,500 tokens
```

The context limit is 9,000 tokens, so the input is too large.

### 2. Truncating a large document

We also created a long document and limited it to a certain number of tokens.

```python
def truncated_tokens(context, max_tokens):
    tokens = encoder.encode(context)
    return encoder.decode(tokens[:max_tokens])
```

This is useful because a large document may need to be shortened before sending it to an AI model.

We:

- Converted the document into tokens
- Selected only the first 1,500 tokens
- Decoded those tokens back into text
- Counted the final number of tokens

### 3. Keeping only recent conversation history

A conversation can become too long over time. One solution is to keep only the most recent messages:

```python
history = [
    "I work with Python",
    "I love making AI projects",
    "Explain RAG",
    "Explain AI agents"
]

recent_history = history[-3:]
```

This removes older messages and keeps the latest three entries.

## Why context windows matter

When text is too large for the model:

- The request may fail
- Older information may be lost
- Important details may be removed
- The model may produce incomplete results
- The cost of the request may increase

For this reason, applications often:

- Count tokens before sending a request
- Limit or summarize conversation history
- Split documents into smaller sections
- Reserve tokens for the generated response
- Keep only relevant information in context

## Getting started

### 1. Install the requirements

From the project folder, run:

```powershell
pip install -r requirements.txt
```

### 2. Open the notebook

```powershell
jupyter notebook
```

Open:

```text
context.ipynb
```

Run each cell from top to bottom.

## Main package used

- `tiktoken` — converts text into tokens and helps with basic context calculations

## Key takeaway

A context window is a model’s short-term working memory. Managing it properly helps ensure that important information remains available and that AI requests stay within model limits.