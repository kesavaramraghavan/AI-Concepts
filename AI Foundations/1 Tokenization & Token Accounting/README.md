I’ll inspect the tokenization folder and nearby project context, then draft a plain-language README at the tagged file.

Read 
Completed with input: {
  "path": "C:\\Users\\kesav\\Downloads\\AI works\\AI-Concepts\\AI Foundations\\1 Tokenization & Token Accounting\\README.md"
}

Read , lines 1 to 200
Completed with input: {
  "path": "C:\\Users\\kesav\\Downloads\\AI works\\AI-Concepts\\README.md",
  "view_range": [
    1,
    200
  ]
}

Read , lines 1 to 200
Completed with input: {
  "path": "C:\\Users\\kesav\\Downloads\\AI works\\AI-Concepts\\AI Foundations\\1 Tokenization & Token Accounting\\tokenization.ipynb",
  "view_range": [
    1,
    200
  ]
}

Read , lines 200 to 400
Completed with input: {
  "path": "C:\\Users\\kesav\\Downloads\\AI works\\AI-Concepts\\AI Foundations\\1 Tokenization & Token Accounting\\tokenization.ipynb",
  "view_range": [
    200,
    400
  ]
}

Read , lines 1 to 100
Completed with input: {
  "path": "C:\\Users\\kesav\\Downloads\\AI works\\AI-Concepts\\requirements.txt",
  "view_range": [
    1,
    100
  ]
}

Read , lines 1 to 30
Completed with input: {
  "path": "C:\\Users\\kesav\\Downloads\\AI works\\AI-Concepts\\LICENSE",
  "view_range": [
    1,
    30
  ]
}

Find files matching `**/.env*`

# Tokenization and Token Counting

## What this project is about

This notebook explains a simple but important idea: AI models do not read text exactly like humans do. They split text into small pieces called **tokens**.

We use **tokenization** to:

- Break sentences into tokens
- Convert text into token numbers
- Convert tokens back into text
- Count how many tokens a prompt uses
- Check token usage when calling an AI model

## What we practiced

### 1. Converting text into tokens

We used `tiktoken` and the `o200k_base` encoding to convert text such as:

```text
I love paris & flight
```

into token numbers:

```text
[40, 3047, 55530, 827, 15243]
```

The notebook also shows the text represented by each token.

### 2. Comparing token counts

Different text and languages can use different numbers of tokens.

For example:

```text
Hello                    -> 1 token
வணக்கம்                  -> 3 tokens
நன்றி                    -> 2 tokens
How is it going?         -> 5 tokens
```

This helps us understand that one word does not always equal one token.

### 3. Encoding and decoding text

We converted a complete sentence into tokens and then decoded it back into text:

```python
token = encoder.encode(text)
decoded_text = encoder.decode(token)
```

We also checked that the original and decoded text were the same.

### 4. Counting prompt tokens

We created a simple function that counts the tokens in a prompt:

```python
def count_tokens(text):
    return len(encoder.encode(text))
```

For the prompt:

```text
Can you help me learn how AI works?
```

The result was:

```text
9 tokens
```

### 5. Checking AI model usage

The notebook asks an AI model to explain RAG in two sentences.

It then reads the response usage details:

- Input tokens
- Output tokens
- Total tokens

Token usage helps us estimate the cost and size of an AI request.

## Getting started

### 1. Install the requirements

From the project folder, run:

```powershell
pip install -r requirements.txt
```

### 2. Create a `.env` file

Add the following values:

```env
api_key=YOUR_API_KEY
Model=YOUR_MODEL_NAME
```

Do not commit your API key.

### 3. Open the notebook

```powershell
jupyter notebook
```

Open:

```text
tokenization.ipynb
```

Run each cell from top to bottom.

## Main packages used

- `tiktoken` — converts text into tokens
- `python-dotenv` — loads environment variables
- `together` — sends requests to an AI model
- `jupyter` — runs the notebook examples

## Key takeaway

AI systems work with tokens, not normal words. Learning about tokenization and token accounting helps us understand prompt limits, API usage, costs, and why different languages or phrases can use different amounts of tokens.