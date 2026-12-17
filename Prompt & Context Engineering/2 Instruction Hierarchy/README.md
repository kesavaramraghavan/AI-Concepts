# Instruction Hierarchy

Instruction hierarchy determines which instructions an AI should follow when they conflict.

| Priority | Instruction source | Responsibility |
|---|---|---|
| Highest | Platform or system instructions | Set overall behavioral constraints |
| High | Developer instructions | Define application-specific rules |
| Medium | User instructions | Describe the requested task |
| Data | Retrieved documents and tool outputs | Provide supporting information |

## A simple analogy

Imagine working at a bank. Government regulations set mandatory requirements, bank policies define responsibilities, a manager assigns work, and a customer asks for help. A customer request cannot override mandatory rules. Documents provide information, but they do not set the rules.

## What the examples show

- **Separate developer and user instructions:** The developer sets the classification rules, and the user provides a complaint to classify.
- **Resolve conflicting formatting instructions:** The system requests a numeric answer only, even when the user asks for an explanation.
- **Separate evidence from instructions:** A document provides facts to use as evidence; it does not change the instructions for answering.

## Production use

- Enterprise assistants
- RAG applications
- Customer service systems
- Controlled output generation
- Agent behavior management

**Remember:** Instruction hierarchy guides model behavior. Application code must independently enforce access permissions and business rules.