# Stop Sequences and Logprobs

## 4.1 Stop Sequences

A stop sequence is a word or phrase that tells an AI model when to stop generating text.

Imagine asking someone to keep talking until you say **“STOP.”** The moment you say it, they stop. A stop sequence works in a similar way.

Some APIs stop text generation as soon as they encounter a matching sequence. Other applications stop the output locally by removing everything after the marker.

Stop sequences are useful for:

- Keeping answers within a required format
- Ending code generation at a clear point
- Avoiding unnecessary text
- Separating an answer from extra explanation

They do not guarantee a correct answer. The model still needs a clear prompt, and API support may vary.

## 4.2 Logprobs

Logprobs, or log probabilities, show how likely the model considered a generated token.

A token is a small piece of text, such as a word or part of a word.

Think of a student answering a multiple-choice question and choosing how strongly they favor each option. Logprobs give a similar signal about the model’s choice of the next token.

Logprobs use a logarithmic scale. Negative values can be converted back to probability using an exponential calculation:

- -0.01 means a probability close to 99%
- -0.5 means about 61%
- -2.0 means about 14%
- -5.0 means about 0.67%

Applications can use logprobs to identify uncertain predictions and send low-confidence results for human review. A real confidence limit should be tested with labeled data rather than guessed.

High token probability does not mean the answer is true or factually correct. Logprobs describe model preference, not real-world truth.