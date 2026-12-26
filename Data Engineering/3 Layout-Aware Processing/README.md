# Layout-Aware Processing

## Layout-Aware Processing

### What is it?

Layout-aware processing uses the physical structure of a document to understand how its content is organized.

It considers information such as:

- Headers
- Footers
- Titles
- Paragraphs
- Columns
- Tables
- Captions
- Coordinates
- Font sizes

### Human analogy

When reading a newspaper, you read each article according to its columns and headings.

You do not read straight across unrelated columns.

### Examples

- **Extract text blocks and coordinates:** The notebook uses PyMuPDF's `get_text("blocks")` method to extract text blocks and their bounding-box coordinates.
- **Detect potential headings using font size:** The notebook reads text spans with `get_text("dict")` and identifies spans with a font size of at least 16 points as possible headings.
- **Filter page headers and footers:** The notebook removes blocks whose vertical coordinates fall in the top 8% or bottom 8% of the page.

These percentage-based filters are simple demonstrations. Repeated content should be checked across pages before removing it.

### Layout-aware RAG metadata

Below is just an example:

```json
{
  "document": "Sustainability_Report_2024.pdf",
  "page": 45,
  "section": "Environmental Performance",
  "subsection": "Carbon Emissions",
  "content_type": "table",
  "text": "Scope 1 emissions: 500 tCO2e",
  "bbox": [100, 200, 400, 350]
}
```

### Production use

- PyMuPDF
- PDFPlumber
- Docling
- Unstructured
- LayoutParser
- Azure Document Intelligence
- Amazon Textract

**Remember:** Document structure provides semantic information that plain-text extraction can lose.
