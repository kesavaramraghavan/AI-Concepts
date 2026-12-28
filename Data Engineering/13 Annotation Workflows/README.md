# Annotation Workflows

### What is it?
Annotation is the process of assigning labels, answers, categories, or evidence to data.

An annotation workflow manages how tasks are distributed, reviewed, corrected, and approved.

### Human analogy
Imagine three professors independently grading the same examination.

When they disagree, a senior professor reviews the answer and resolves the disagreement.

### Production workflow

![Annotation workflow](./annotation%20workflow.png)

### Example 1 — Assign annotation tasks
The notebook creates a DataFrame of pending annotation tasks and assigns the tasks to an annotator.

### Example 2 — Measure inter-annotator agreement
The notebook calculates raw agreement and Cohen's Kappa for labels assigned by two annotators.

### What is Cohen's Kappa?
Cohen's Kappa measures agreement while accounting for the agreement expected by chance.

\[
\kappa = \frac{P_o-P_e}{1-P_e}
\]

Where:

- \(P_o\) is observed agreement.
- \(P_e\) is expected agreement by chance.

| Value | Interpretation |
|---|---|
| 1 | Perfect agreement |
| 0 | Agreement equivalent to chance expectation |
| Below 0 | Agreement below chance expectation |

Interpretation depends on label distribution, task complexity, and business requirements.

### Example 3 — Detect disagreements for adjudication
The notebook compares both annotators' labels and adds conflicting tasks to a review queue.

### Annotation tools

- Label Studio
- Argilla
- Doccano
- Prodigy
- Custom Streamlit annotation applications

### Annotation guidelines should include

- Task definition
- Allowed labels
- Positive examples
- Negative examples
- Ambiguous cases
- Missing-information rules
- Evidence requirements
- Escalation rules
- Quality acceptance criteria
- Guideline version

**Remember:** Annotation disagreement is valuable information. It can reveal ambiguous instructions, unclear labels, or genuinely difficult business cases.