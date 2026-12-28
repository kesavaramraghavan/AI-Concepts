# Ground-Truth Dataset Creation

### What is it?
A ground-truth dataset contains verified inputs, expected answers, and supporting evidence used to evaluate an AI application.

### Human analogy
An examination has an answer key.

Without that answer key, you cannot consistently evaluate students.

Ground truth serves as the answer key for AI systems.

### Example 1 — Build a question-answer dataset
The notebook stores questions, numerical answers, units, source documents, and page numbers in a structured DataFrame.

These fictional labels demonstrate the structure. Actual ground truth should be checked against source evidence.

### Example 2 — Include unanswerable questions
The notebook adds a Scope 3 question with no expected answer and marks the required behavior as `abstain`.

This allows you to evaluate whether the model handles missing information correctly.

### Example 3 — Evaluate numerical predictions
The notebook compares expected and predicted numerical values using a relative tolerance.

The 1% tolerance is illustrative. Choose tolerances based on the task and permitted rounding.

### Recommended RAG golden dataset schema

| Column | Example |
|---|---|
| question_id | Q001 |
| question | What are Scope 1 emissions? |
| expected_answer | 500 |
| expected_unit | tCO2e |
| document_id | DOC001 |
| relevant_chunk_ids | C101, C102 |
| relevant_pages | 15 |
| evidence_text | Scope 1 emissions were 500 tCO2e |
| answerable | True |
| difficulty | Medium |
| question_type | Numerical extraction |
| reporting_year | 2024 |
| reviewer_status | Approved |
| dataset_version | v1.0 |

### Types of questions to include

- Direct factual questions
- Numerical extraction
- Multi-document reasoning
- Aggregation
- Comparison
- Temporal questions
- Ambiguous questions
- Unanswerable questions
- Conflicting evidence
- Unit conversion
- Table-based questions
- Multi-hop questions

### Suggested starter evaluation dataset

| Category | Questions |
|---|---:|
| Direct factual | 100 |
| Numerical | 75 |
| Table extraction | 75 |
| Multi-hop | 50 |
| Comparison | 50 |
| Unanswerable | 50 |
| Ambiguous | 25 |
| Conflicting evidence | 25 |
| Temporal | 50 |
| **Total** | **500** |

This is a suggested portfolio-project target, not a universal statistical requirement.

**Remember:** Without reliable ground truth, it becomes difficult to establish whether an AI system is improving.