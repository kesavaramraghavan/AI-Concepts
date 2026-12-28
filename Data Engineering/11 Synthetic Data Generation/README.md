# Synthetic Data Generation

### What is it?
Synthetic data is artificially generated data designed to represent realistic scenarios.

### Human analogy
A pilot practices in a flight simulator before operating a real aircraft.

Synthetic data allows engineers to simulate business situations for development and evaluation.

### Example 1 - Generate synthetic customer records
The notebook uses Faker to generate seeded customer names, emails, and cities for a reproducible sample dataset.

### Example 2 - Generate synthetic ESG records
The notebook uses NumPy to generate synthetic company, year, Scope 1, Scope 2, and total emissions records.

### Example 3 - Generate synthetic question-answer pairs
The notebook creates questions and answers from synthetic ESG records, with `tCO2e` as the unit and `synthetic` as the source.

### Optional LLM-generated scenarios
The notebook optionally uses a structured model response to generate fictional customer support complaints across billing, delivery, and account categories.

### Production use

- Evaluation dataset expansion
- Rare scenario simulation
- Development environments
- Load testing
- Data augmentation
- Agent workflow testing

### Risks

- Unrealistic distributions
- Artificially easy examples
- Incorrect generated labels
- Repeated linguistic patterns
- Bias amplification
- Overestimated model performance

**Remember:** Maintain a separate, representative, human-verified evaluation dataset.