# Structured Outputs and Pydantic

## 5.1 Structured Outputs

Structured output means asking an AI model to return information in a fixed and organized format.

Imagine an HR form where everyone must fill in the same fields: name, role, and experience. Each person’s answer follows a clear shape instead of being written freely.

The notebook uses a similar idea. The same person information can be returned as:

- Name
- Role
- Experience

This makes the result easier for a program to read, store, and process.

## 5.2 Pydantic

Pydantic is a Python library used to define the expected data structure and validate that the data is correct.

A Pydantic model can require fields such as name, role, and experience, while also setting rules for them. For example, experience should not be a negative number.

If the value does not follow the rules, Pydantic rejects it and explains which field is invalid.

## Using Pydantic with an AI model

An AI model can extract information from text and return it in a format defined by a Pydantic model.

For example, invoice text can be converted into separate fields for:

- Invoice number
- Vendor
- Amount
- Currency

The application then validates the returned data before using it.

## Common Uses

Structured outputs are useful for tasks such as:

- Reading resumes
- Extracting invoice details
- Reviewing contracts
- Processing ESG reports
- Sorting support tickets

## Key takeaway

Structured outputs help an AI return consistent data. Pydantic helps check that the data has the correct fields and valid values.

Schema validation does not prove that extracted information is true. The application should still compare important facts with the original source.