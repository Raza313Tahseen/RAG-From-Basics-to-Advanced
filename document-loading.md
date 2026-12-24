# Document Loading in RAG

## 1. What Is Document Loading?

Document loading is the process of reading and importing data from different sources into a RAG (Retrieval-Augmented Generation) system.

A RAG application needs information to answer user questions. This information may come from PDF files, Word documents, text files, websites, databases, or other sources.

Document loading makes this information available for further processing.

For example:

```text
PDF Document
     |
     v
Document Loader
     |
     v
Extracted Text
     |
     v
Text Processing
```

The extracted text can then be cleaned, divided into chunks, converted into embeddings, and stored in a vector database.

## 2. Why Is Document Loading Important?

Document loading is the first major step in preparing external information for a RAG system.

It helps to:

- Import information from different file formats.
- Extract text from documents.
- Collect information from websites.
- Access data from multiple sources.
- Prepare content for text processing.
- Build a searchable knowledge base.

For example, imagine building a PDF question-answering application.

Users upload PDF files, and the application loads their content so that the system can later retrieve relevant information.

## 3. Common Document Sources

RAG applications can load information from several sources.

| Source | Description |
|---|---|
| PDF | Research papers, reports, and manuals |
| TXT | Plain text files |
| DOCX | Microsoft Word documents |
| CSV | Structured tabular data |
| HTML | Web pages |
| Markdown | Documentation and notes |
| Websites | Online articles and web content |
| Databases | Stored records and application data |

Different sources may require different loading methods.

## 4. What Is a Document Loader?

A document loader is a component that reads information from a particular source and converts it into a format that an application can process.

In LangChain, many document loaders return objects containing:

- `page_content`: The extracted text.
- `metadata`: Additional information about the source.

Example of a document:

```python
document = {
    "page_content": "Artificial intelligence is transforming technology.",
    "metadata": {
        "source": "ai-introduction.txt"
    }
}
```

The document contains the extracted text and information about where it came from.

## 5. Popular Document Loading Tools

Several Python libraries and frameworks can help load documents.

| Tool | Common Use |
|---|---|
| LangChain | Loading documents from different sources |
| LlamaIndex | Connecting and indexing data |
| PyPDF | Extracting text from PDF files |
| python-docx | Reading Word documents |
| Beautiful Soup | Extracting content from HTML |
| pandas | Loading CSV and tabular data |
| Unstructured | Processing different document formats |

The appropriate tool depends on the document format and application requirements.

## 6. Loading a Text File Using Python

Let's start with a simple example.

Create a file named `sample.txt`:

```text
Artificial intelligence enables computers to perform tasks
that normally require human intelligence.

Machine learning is a branch of artificial intelligence.
```

Now read the file using Python:

```python
with open("sample.txt", "r", encoding="utf-8") as file:
    text = file.read()

print(text)
```

Output:

```text
Artificial intelligence enables computers to perform tasks
that normally require human intelligence.

Machine learning is a branch of artificial intelligence.
```

Here:

- `open()` opens the file.
- `"r"` means read mode.
- `encoding="utf-8"` supports common text characters.
- `read()` reads the complete file.

## 7. Loading PDF Documents Using PyPDF

PDF files are commonly used as knowledge sources in RAG applications.

We can use PyPDF to extract text from PDF documents.

Install the library:

```bash
pip install pypdf
```

Example:

```python
from pypdf import PdfReader

reader = PdfReader("sample.pdf")

for page_number, page in enumerate(reader.pages, start=1):
    text = page.extract_text() or ""

    print(f"Page {page_number}")
    print(text)
```

This example:

1. Opens the PDF file.
2. Reads each page.
3. Extracts available text.
4. Prints the extracted content.

**Important:** Some PDFs contain scanned images instead of selectable text. These may require OCR (Optical Character Recognition) before their content can be used.

## 8. Loading Documents Using LangChain

LangChain provides document loaders for different file formats.

Install the required packages:

```bash
pip install langchain-community langchain-core
```

### Example: Text File Loader

```bash
pip install langchain-community
```

```python
from langchain_community.document_loaders import TextLoader

loader = TextLoader(
    "sample.txt",
    encoding="utf-8"
)

documents = loader.load()

for document in documents:
    print(document.page_content)
    print(document.metadata)
```

The loader reads the text file and returns document objects.

### Example: PDF Loader

Install the PDF integration:

```bash
pip install pypdf
```

Python example:

```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader("sample.pdf")

documents = loader.load()

for document in documents:
    print(document.page_content)
    print(document.metadata)
```

The loader returns document objects, commonly one per PDF page.

The metadata can include information such as the source file and page number.

## 9. Understanding Metadata

Metadata is additional information associated with a document.

It helps identify, organize, filter, and retrieve document content.

Example:

```python
document = {
    "page_content": "Machine learning is a branch of AI.",
    "metadata": {
        "source": "machine-learning.pdf",
        "page": 3,
        "category": "Artificial Intelligence"
    }
}
```

Here:

- `source` identifies the original file.
- `page` identifies the page number.
- `category` describes the document topic.

Metadata becomes especially useful when a RAG system contains many documents.

## 10. Document Loading Workflow in RAG

Document loading is part of the larger RAG indexing pipeline.

```text
        Document Sources
               |
               v
        Document Loading
               |
               v
       Extracted Documents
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

Let's understand the main stages:

1. **Document Sources:** Collect PDFs, Word files, websites, and other information.
2. **Document Loading:** Read the content from these sources.
3. **Text Processing:** Clean and prepare the extracted text.
4. **Chunking:** Divide large documents into smaller sections.
5. **Embedding Generation:** Convert chunks into numerical vectors.
6. **Vector Storage:** Store embeddings and associated metadata.
7. **Retrieval:** Find relevant chunks for a user's question.
8. **LLM Response:** Generate an answer using the retrieved context.

## 11. Document Loading vs Document Parsing

These terms are related but are not exactly the same.

| Document Loading | Document Parsing |
|---|---|
| Imports information from a source | Analyzes and extracts document structure and content |
| Connects to files or data sources | Identifies text, tables, headings, and other elements |
| Makes documents available to the application | Helps interpret the document's internal structure |

For simple text files, loading may be straightforward.

For complex PDFs containing tables, images, and multiple columns, advanced parsing may be necessary.

## 12. Common Challenges in Document Loading

### 1. Scanned PDFs

Some PDFs contain images instead of selectable text.

**Solution:** Use OCR tools to extract text from images.

### 2. Unsupported File Formats

A loader may not support every file format.

**Solution:** Choose an appropriate library or convert the file into a supported format.

### 3. Poor Formatting

Extracted text may contain unwanted spaces, line breaks, or formatting issues.

**Solution:** Apply text preprocessing after loading.

### 4. Large Documents

Large files may take longer to process and consume more memory.

**Solution:** Process documents efficiently and consider page-by-page or batch loading.

### 5. Missing Metadata

Without source information, it may be difficult to identify where retrieved content originated.

**Solution:** Preserve useful metadata such as filenames, page numbers, and document identifiers.

## 13. Interview Questions

**Q1. What is document loading in RAG?**

Document loading is the process of importing information from different sources into a RAG system for further processing and retrieval.

**Q2. What is a document loader?**

A document loader is a component that reads data from a source and converts it into a format that an application can process.

**Q3. Which tools are commonly used for document loading?**

LangChain, LlamaIndex, PyPDF, python-docx, Beautiful Soup, and Unstructured are commonly used tools.

**Q4. What is the purpose of metadata?**

Metadata stores additional information about documents, such as source, page number, category, and document ID.

**Q5. How can we load PDF documents using Python?**

We can use libraries such as PyPDF or LangChain's PDF loaders to extract text from PDF files.

**Q6. What is the difference between document loading and document parsing?**

Loading imports the document, while parsing extracts and interprets its content and structure.

**Q7. Can a RAG system read scanned PDFs directly?**

Not always. Scanned PDFs may require OCR to convert their images into machine-readable text.

## 14. Practice Exercises

1. Create a text file and load it using Python.
2. Load a PDF document using PyPDF.
3. Load a text file using LangChain's `TextLoader`.
4. Load a PDF using `PyPDFLoader`.
5. Print the `page_content` and `metadata` of a loaded document.
6. Research how OCR works with scanned PDFs.
7. Explain where document loading fits into the RAG pipeline.

## 15. Key Takeaways

- Document loading imports information into a RAG application.
- Documents can come from PDFs, Word files, text files, websites, and databases.
- Document loaders convert source data into processable document objects.
- LangChain provides loaders for many common formats.
- Metadata helps identify and organize document content.
- Scanned PDFs may require OCR.
- Document loading is an early step in the RAG indexing pipeline.

---

**Next Topic:** Document Parsing
