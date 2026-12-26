# Metadata & Entity Extraction

## Metadata Extraction

### What is it?
Metadata describes the properties and context of a document.

### Human analogy
A library catalog contains a book's title, author, publication year, language, and location.

These details help you find the correct book.

### Examples

- **Extract PDF metadata:** Read properties such as a PDF's title, author, format, and page count.
- **Extract metadata from filenames:** Parse details such as a company name and year from a filename.
- **Attach metadata to RAG chunks:** Store document, company, year, and page information alongside each text chunk.

## Entity Extraction

### What is it?
Entity extraction identifies specific real-world objects and values mentioned in text.

Examples include organizations, people, dates, currencies, products, and financial metrics.

### Human analogy
While reading a business contract, you highlight company names, dates, and payment amounts.

### Examples

- **Extract monetary values with regex:** Find currency amounts such as `$5 million` in text.
- **Extract entities using structured outputs:** Return fields such as company, revenue, and expenses in a defined format.
- **Normalize entities:** Map aliases and variations of a company name to a consistent canonical name.

### Production use

- Knowledge graphs
- Financial research
- Entity linking
- Metadata filtering
- Contract intelligence
- Customer record matching

**Remember:** Metadata describes the document. Entities describe objects mentioned inside the document.