# Document Parsing in RAG

## 1. What Is Document Parsing?

Document parsing is the process of extracting and understanding information from documents while identifying their structure and different content elements.

Documents may contain:

- Text and paragraphs.
- Headings and subheadings.
- Tables.
- Images.
- Lists.
- Page numbers.
- Headers and footers.

A document parser helps extract these elements and organize them into a format that an application can process.

In a RAG (Retrieval-Augmented Generation) system, document parsing helps prepare information for chunking, embedding generation, and retrieval.

## 2. Why Is Document Parsing Important?

Documents do not always contain simple, continuous text.

For example, a PDF may contain tables, multiple columns, images, and headings.

Simply extracting all the text may lose important information about how the content is organized.

Document parsing helps to:

- Extract text from different document formats.
- Identify headings and paragraphs.
- Extract tables and structured information.
- Preserve useful document structure.
- Process complex PDFs.
- Prepare content for RAG pipelines.

## 3. Document Loading vs Document Parsing

Document loading and document parsing are related, but they perform different tasks.

| Document Loading | Document Parsing |
|---|---|
| Imports a document into an application | Extracts and interprets its content |
| Connects to a file or data source | Identifies text and document structure |
| Makes document content available | Organizes extracted information |
| Example: Opening a PDF | Example: Extracting its tables and headings |

**Example:**

Suppose you upload a PDF containing a research paper.

- Document loading reads the PDF.
- Document parsing extracts its text, headings, tables, and other useful elements.

Both steps help prepare the document for a RAG system.

## 4. Types of Document Content

Document parsers may handle several types of content.

### 4.1 Text

Text includes sentences, paragraphs, and descriptions.

Example:

```text
Artificial intelligence is a field of computer science
that focuses on building intelligent systems.
```

### 4.2 Headings

Headings represent the organization of a document.

Example:

```text
Chapter 1: Introduction

Chapter 2: Machine Learning

Chapter 3: Deep Learning
```

Preserving headings helps maintain context when documents are divided into chunks.

### 4.3 Tables

Tables contain structured information arranged in rows and columns.

Example:

| Technology | Purpose |
|---|---|
| Python | Programming |
| TensorFlow | Machine Learning |
| LangChain | LLM Application Development |

A parser may extract a table into structured data or convert it into readable text.

### 4.4 Images

Documents may contain diagrams, charts, screenshots, and illustrations.

Basic text extraction may not understand information inside these images.

OCR or vision-based models may be needed to extract or interpret their content.

## 5. Popular Document Parsing Tools

Different tools support different document formats and extraction requirements.

| Tool | Common Purpose |
|---|---|
| PyMuPDF | Extracting text and information from PDFs |
| PyPDF | Reading PDF documents |
| pdfplumber | Extracting PDF text and tables |
| Unstructured | Processing different document types |
| Docling | Parsing complex documents |
| Apache Tika | Extracting content and metadata from many formats |
| Beautiful Soup | Parsing HTML content |

The choice depends on document complexity, accuracy requirements, supported formats, and processing needs.

## 6. Extracting Text from PDF Using PyMuPDF

PyMuPDF is a Python library that can extract text and other information from PDF files.

Install it:

```bash
pip install pymupdf
```

Example:

```python
import pymupdf

document = pymupdf.open("sample.pdf")

for page_number, page in enumerate(document, start=1):
    text = page.get_text()

    print(f"Page {page_number}")
    print(text)

document.close()
```

Explanation:

- `pymupdf.open()` opens the PDF.
- `document` represents the PDF file.
- `document` contains individual pages.
- `page.get_text()` extracts text from a page.
- `document.close()` closes the file.

This is useful when extracting text from PDF documents for further processing.

**Note:** Text extraction quality depends on the PDF structure. Scanned PDFs may require OCR.

## 7. Extracting Tables from PDF Using pdfplumber

Tables often contain useful information that should not be lost during document processing.

The `pdfplumber` library can help extract tables from PDFs.

Install it:

```bash
pip install pdfplumber
```

Example:

```python
import pdfplumber

with pdfplumber.open("sample.pdf") as pdf:

    for page_number, page in enumerate(pdf.pages, start=1):

        tables = page.extract_tables()

        print(f"Page {page_number}")

        for table in tables:
            for row in table:
                print(row)
```

This example:

1. Opens the PDF.
2. Reads each page.
3. Searches for table structures.
4. Extracts available table data.
5. Prints the extracted rows.

Table extraction may require additional processing because complex layouts are not always detected perfectly.

## 8. What Is OCR?

OCR stands for **Optical Character Recognition**.

It is a technology used to recognize and extract text from images.

For example, a scanned PDF may contain a photograph of a printed page instead of selectable text.

A normal PDF text extractor may return little or no text.

OCR helps convert the text inside the image into machine-readable content.

### OCR Workflow

```text
Scanned PDF
     |
     v
Page Images
     |
     v
OCR Processing
     |
     v
Recognized Text
     |
     v
Text Processing
```

Popular OCR tools include:

- Tesseract OCR.
- EasyOCR.
- PaddleOCR.
- Cloud-based document AI services.

OCR results may contain errors, so extracted text should be checked when accuracy is important.

## 9. Document Parsing Using Unstructured

Unstructured is a library designed to process different document formats and extract their content into structured elements.

It can work with formats such as PDF, HTML, Word documents, and text files.

Install it:

```bash
pip install "unstructured[all-docs]"
```

Example using a PDF:

```python
from unstructured.partition.pdf import partition_pdf

elements = partition_pdf(
    filename="sample.pdf"
)

for element in elements:
    print("Type:", type(element).__name__)
    print("Content:", element.text)
    print()
```

The parser may identify different elements, such as:

- Titles.
- Narrative text.
- List items.
- Tables.
- Other document elements.

The exact output depends on the document and parsing configuration.

## 10. Preserving Document Structure

Preserving document structure is important when preparing information for RAG.

Consider this example:

```text
Machine Learning

Machine learning is a branch of artificial intelligence.

Types of Machine Learning

1. Supervised Learning
2. Unsupervised Learning
3. Reinforcement Learning
```

If the content is extracted without preserving its headings, later chunks may lose important context.

A better representation keeps the heading associated with its related content.

For example:

```text
Section: Types of Machine Learning

Content:
1. Supervised Learning
2. Unsupervised Learning
3. Reinforcement Learning
```

This can help the retrieval system understand what a particular chunk represents.

## 11. Document Parsing in RAG

Document parsing is part of the document preparation and indexing process.

A typical workflow:

```text
        Document Sources
               |
               v
        Document Loading
               |
               v
        Document Parsing
               |
               v
      Extracted Content
               |
               v
        Text Processing
               |
               v
          Chunking
               |
               v
       Generate Embeddings
               |
               v
        Vector Database
               |
               v
           Retrieval
               |
               v
          LLM Response
```

### Example

Imagine building a RAG application for research papers.

The system needs to:

1. Load PDF research papers.
2. Extract headings and paragraphs.
3. Extract useful tables where possible.
4. Apply OCR when scanned content requires it.
5. Preserve useful metadata.
6. Divide the extracted content into chunks.
7. Generate embeddings.
8. Store the embeddings in a vector database.

When a user asks a question, the system can retrieve relevant chunks and provide them to the LLM.

## 12. Common Challenges in Document Parsing

### 1. Complex PDF Layouts

Documents may contain multiple columns, tables, and different text positions.

**Solution:** Use a parser that supports layout-aware extraction.

### 2. Scanned Documents

Scanned PDFs contain images instead of selectable text.

**Solution:** Apply OCR.

### 3. Table Extraction Errors

Tables may lose their original row and column relationships.

**Solution:** Use table-aware extraction tools and validate the extracted data.

### 4. Reading Order Problems

Some parsers may extract text in the wrong order from multi-column documents.

**Solution:** Use layout-aware parsing and inspect the extracted output.

### 5. Missing Context

Extracted paragraphs may lose their relationship with headings or sections.

**Solution:** Preserve headings and relevant metadata during parsing.

### 6. Image and Diagram Understanding

Text extraction alone may not capture the information inside charts and diagrams.

**Solution:** Use OCR or vision-language models when the application requires image understanding.

## 13. Interview Questions

**Q1. What is document parsing?**

Document parsing is the process of extracting and organizing information from documents while identifying their structure and content.

**Q2. What is the difference between document loading and document parsing?**

Document loading imports the document, while parsing extracts and interprets its content and structure.

**Q3. Why is document parsing important in RAG?**

It prepares document content for further processing, chunking, embedding generation, and retrieval.

**Q4. What is OCR?**

OCR stands for Optical Character Recognition. It extracts machine-readable text from images.

**Q5. Name some document parsing tools.**

PyMuPDF, pdfplumber, Unstructured, Docling, PyPDF, and Apache Tika.

**Q6. Why should we preserve document structure?**

Preserving headings, sections, and tables helps maintain context and improves the quality of information available for retrieval.

**Q7. Can PyMuPDF extract text from scanned PDFs?**

Not directly in most cases. Scanned PDFs generally require OCR to recognize text inside page images.

**Q8. What problems can occur during document parsing?**

Common problems include incorrect reading order, missing text, table extraction errors, complex layouts, and OCR mistakes.

## 14. Practice Exercises

1. Extract text from a PDF using PyMuPDF.
2. Extract tables from a PDF using pdfplumber.
3. Install Unstructured and parse a PDF document.
4. Research how OCR works.
5. Compare the output of PyPDF and PyMuPDF.
6. Identify headings and paragraphs in a document.
7. Explain how document parsing improves a RAG pipeline.

## 15. Key Takeaways

- Document parsing extracts and organizes document content.
- Documents may contain text, headings, tables, images, and lists.
- PyMuPDF and PyPDF can extract PDF text.
- pdfplumber can help extract tables.
- Unstructured supports processing different document formats.
- OCR helps extract text from scanned documents.
- Preserving document structure and metadata helps maintain context.
- Document parsing prepares content for chunking and embedding generation in RAG.

---

**Next Topic:** Text Chunking
