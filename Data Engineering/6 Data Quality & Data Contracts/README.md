# Data Quality & Data Contracts

## Data Quality

### What is it?
Data quality measures whether data is suitable for its intended purpose.

### Human analogy
Before submitting a university application, you check whether every required field is filled, dates are correct, and supporting documents are present.

### Example 1 — Detect missing values
The notebook uses `isna().sum()` to identify missing values in each column.

### Example 2 — Detect duplicate records
The notebook detects duplicate records by checking the `company` and `year` columns.

### Example 3 — Validate business rules
The notebook applies a demonstration data contract that assumes revenue is nonnegative and records begin in 2000.

### Common data quality dimensions

| Dimension | Meaning |
|---|---|
| Completeness | Required values exist |
| Accuracy | Values reflect reality |
| Validity | Values follow expected rules |
| Consistency | Related records agree |
| Uniqueness | Unwanted duplicates are absent |
| Timeliness | Data is sufficiently current |
| Integrity | Relationships remain valid |

## Data Contracts

### What is it?
A data contract defines the expected schema, types, constraints, and responsibilities between data producers and consumers.

### Human analogy
A supplier agrees to deliver products in a specific size, quantity, and packaging.

When the delivery violates the agreement, the receiving system flags it.

### Example 1 — Define a Pydantic data contract
The notebook defines a `FinancialRecord` model with strict configuration, required fields, valid year and revenue ranges, and supported currency values.

### Example 2 — Validate incoming data
The notebook creates a `FinancialRecord` to confirm that incoming values satisfy the contract.

### Example 3 — Quarantine invalid records
The notebook separates valid records into an accepted collection and invalid records into a quarantine collection with validation errors.

### Production tools

- Pydantic
- Pandera
- Great Expectations
- Soda
- dbt tests
- JSON Schema

**Remember:** Data quality measures the condition of data. Data contracts define the expectations it must satisfy.