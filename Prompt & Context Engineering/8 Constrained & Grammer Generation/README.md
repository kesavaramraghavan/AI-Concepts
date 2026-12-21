# Constrained and Grammar-Based Generation

## 8.1 Constrained Generation

### What is it?

Constrained generation restricts the outputs a model is allowed to generate.

### Human analogy

A dropdown menu allows you to select only predefined options.

### Examples

- **Restrict candidate tokens manually:** The notebook limits sentiment predictions to predefined labels. It excludes `Amazing` when the allowed set contains only `Positive`, `Negative` and `Neutral`.
- **Constrain output with Pydantic:** A `Literal` field restricts the parsed sentiment label to a fixed set of values.
- **Restrict output using JSON Schema:** A strict JSON schema limits a support-ticket category to `Billing`, `Delivery` or `Account` and forbids extra properties.

## 8.2 Grammar-Based Generation

### What is it?

Grammar-based generation uses formal syntax rules to define valid output sequences.

It can constrain outputs such as identifiers, expressions and domain-specific languages.

### Human analogy

English grammar follows rules for constructing sentences.

Programming languages use grammars to define valid expressions.

### Examples

- **Validate a grammar using Lark:** The notebook validates an invoice reference against a grammar requiring `INV-` followed by exactly four digits.
- **Generate only valid characters:** A character-level generator builds invoice references by selecting only from digits and prepending `INV-`.
- **Define an LLM custom-tool grammar:** A function tool uses a JSON Schema pattern to require an invoice reference in the format `INV-` plus four digits.

### Production use

- Structured extraction
- Domain-specific language generation
- Strict API payload generation
- Identifiers and reference numbers

**Remember:** A grammatically valid output can still contain incorrect information.