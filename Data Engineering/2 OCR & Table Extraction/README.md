# OCR & Table Extraction

## 15.1 OCR — Optical Character Recognition

OCR converts text inside images into machine-readable characters.

It is similar to looking at a photograph of a receipt and manually typing its contents into Excel. OCR automates this process.

The notebook demonstrates:

- **Extracting text from an image:** Tesseract OCR reads text from an image with `pytesseract.image_to_string()`.
- **OCRing a scanned PDF page:** PyMuPDF renders a PDF page at 300 DPI, and Tesseract extracts text from the resulting image.
- **Extracting OCR confidence scores:** `image_to_data()` returns a confidence score for each recognized word.

The notebook uses a confidence threshold of 70 to identify uncertain words. This threshold is illustrative and should be calibrated for the documents being processed.

### Production use

- Scanned financial statements
- Receipts
- Invoices
- Historical documents
- Image-based reports

**Remember:** OCR errors involving decimal points, units and negative signs can fundamentally change extracted financial information.

## 15.2 Table Extraction

Table extraction converts visually arranged rows and columns into structured data.

It is similar to copying a financial statement from a PDF into an Excel spreadsheet.

The notebook demonstrates:

- **Extracting tables with PDFPlumber:** `extract_tables()` identifies and returns table rows from a PDF page.
- **Converting a table into a DataFrame:** PDFPlumber extracts the header and data rows, and pandas converts them into a tabular DataFrame.
- **Extracting tables with PyMuPDF:** `find_tables()` discovers tables on each PDF page, and `to_pandas()` converts them into DataFrames. See the [PyMuPDF table extraction documentation](https://pymupdf.readthedocs.io/en/latest/classes/page/index.html).

Production table extraction may need to handle merged cells, multi-page tables, repeated column headers, currency symbols, accounting parentheses, units expressed in millions, tables without borders, and footnotes.

PyMuPDF provides page-level table discovery through find_tables(). pymupdf.readthedocs.io
Important production challenges
- Merged cells
- Multi-page tables
- Repeated column headers
- Currency symbols
- Accounting parentheses
- Units expressed in millions
- Tables without borders
- Footnotes affecting interpretation

**Remember:** Extract column headers and units together with the values.