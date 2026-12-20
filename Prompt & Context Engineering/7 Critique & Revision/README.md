# Critique and Revision

## 7.1 Critique

### What is it?

Critique means evaluating a generated response against evidence, requirements or a predefined rubric.

### Human analogy

A professor reviews an assignment and identifies mistakes without rewriting the entire assignment.

### Examples

- **Rule-based critique:** The notebook checks a short answer for sufficient detail and numerical evidence. It rejects an answer with fewer than ten words and one that contains no numbers.
- **Evidence-based LLM critique:** The model compares an answer with supplied evidence and identifies unsupported or incorrect claims.
- **Structured critique:** Pydantic defines a stable evaluation format with a correctness flag, issue list and missing-information list.

## 7.2 Revision

### What is it?

Revision means correcting a generated response using critique feedback.

### Human analogy

A student receives comments from a professor, corrects the assignment and submits it again.

### Examples

- **Revise using feedback:** The notebook sends the evidence, original answer and critique to the model so it can produce a corrected answer.
- **Iterative critique and revision:** The notebook repeatedly evaluates a draft against evidence and asks the model to revise it until the structured evaluation passes or three iterations complete.

### Production use

- Report generation
- Code review
- Hallucination reduction
- Document summarization
- Automated evaluation

**Remember:** A model reviewing its own output can repeat the original mistakes. Independent evidence and deterministic checks improve reliability.