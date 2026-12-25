# Document Ingestion & PDF Parsing

## 14.1 Document Ingestion

Document ingestion is the process of collecting documents from different sources and bringing them into a standardized processing pipeline.

Imagine a university receiving thousands of applications.

Before evaluating them, the university must collect, register, identify, and organize every application.

The notebook demonstrates three ingestion examples:

- **Discover files:** The `Path.rglob()` method recursively finds every file in a source folder and reports the filename, extension, and size.
- **Support multiple document types:** A set of accepted extensions filters the discovered files and distinguishes supported formats from unsupported formats.
- **Create an ingestion manifest:** Each file is represented by a filename, path, size, SHA-256 hash, and UTC ingestion timestamp.

The manifest gives every document a stable identity. The hash helps detect duplicate or changed files, the path records its source, and the timestamp records when ingestion occurred.

## Production use

- SharePoint ingestion
- S3 document pipelines
- Enterprise knowledge bases
- Financial report processing
- ESG document repositories

**Remember:** Start tracking document identity before parsing.

---

## 14.2 PDF Parsing

PDF parsing extracts text, metadata, images, coordinates, and other structured information from PDF documents.

Imagine converting a printed annual report into editable digital information.

A parser makes the PDF available for search, analysis, chunking, extraction, and retrieval. It may return text at the document, page, or coordinate level.

The notebook demonstrates three PDF parsing examples:

- **Extract text using PyMuPDF:** `pymupdf.open()` loads a PDF, and `page.get_text()` extracts text from each page.
- **Preserve page-level information:** Each record stores the document name, page number, and extracted text so that downstream results retain their source.
- **Identify pages that may require OCR:** A page with little extracted text and embedded images may contain scanned content and may need an OCR pass.

The OCR check is a heuristic. Sparse digital pages and mixed scanned documents may require additional checks.

## Production use

- Annual report extraction
- Legal document processing
- Invoice processing
- Contract intelligence
- RAG ingestion

**Remember:** Preserve page numbers and document identifiers so generated answers can cite their sources.