# Python for RAG

## 1. Introduction

Python is one of the most widely used programming languages for building Artificial Intelligence (AI), Machine Learning (ML), and Generative AI applications.

It is also commonly used to develop Retrieval-Augmented Generation (RAG) systems.

Python provides libraries and frameworks for:
- Reading and processing documents.
- Extracting text from PDFs.
- Splitting documents into chunks.
- Generating text embeddings.
- Storing embeddings in vector databases.
- Searching for relevant information.
- Connecting applications with Large Language Models (LLMs).
- Building complete RAG pipelines.

Before building RAG applications, it is important to understand some basic Python concepts.

## 2. Why Is Python Used in RAG?

Python is popular in RAG development because it has a large ecosystem of AI and data-processing libraries.

Some reasons include:

1. **Simple Syntax:** Python is relatively easy to read and write.
2. **AI Ecosystem:** It provides libraries for machine learning and natural language processing.
3. **Document Processing:** It supports different document formats.
4. **LLM Integration:** It provides tools to connect with different LLM APIs.
5. **Vector Database Support:** It integrates with vector databases.
6. **Framework Support:** Frameworks such as LangChain and LlamaIndex simplify RAG development.

## 3. Python Concepts Required for RAG

You do not need to become an advanced Python developer before starting RAG.

However, you should understand the following concepts.

### 1. Variables

Variables store information that can be used in a program.

Example:

```python
name = "Tahseen"
language = "Python"
year = 2026

print(name)
print(language)
print(year)
```

In RAG applications, variables can store:
- User questions
- Document text
- Retrieved chunks
- API responses
- Model outputs

### 2. Data Types

Python provides different data types for storing information.

| Data Type | Example | Purpose |
|---|---|---|
| String | `"Hello"` | Stores text |
| Integer | `100` | Stores whole numbers |
| Float | `3.14` | Stores decimal numbers |
| Boolean | `True` | Stores true or false |
| List | `[1, 2, 3]` | Stores multiple values |
| Dictionary | `{"name": "John"}` | Stores key-value pairs |
| Tuple | `(10, 20)` | Stores an ordered collection |
| Set | `{1, 2, 3}` | Stores unique values |

In RAG, strings, lists, and dictionaries are particularly useful.

### 3. Lists

A list stores multiple items in a single variable.

Example:

```python
documents = [
    "Introduction to Artificial Intelligence",
    "Introduction to Machine Learning",
    "Introduction to Generative AI"
]

print(documents)
print(documents[0])
```

In RAG, lists can store multiple document chunks.

### 4. Dictionaries

A dictionary stores information as key-value pairs.

Example:

```python
document = {
    "title": "Introduction to RAG",
    "category": "Generative AI",
    "content": "RAG combines retrieval with generation."
}

print(document["title"])
print(document["content"])
```

In RAG, dictionaries are useful for storing document metadata and retrieved results.

### 5. Loops

Loops execute a block of code multiple times.

Example:

```python
documents = [
    "Document 1",
    "Document 2",
    "Document 3"
]

for document in documents:
    print(document)
```

In RAG, loops can process multiple documents or chunks.

### 6. Functions

Functions are reusable blocks of code that perform specific tasks.

Example:

```python
def clean_text(text):
    return text.strip().lower()

document = "  Introduction to RAG  "

cleaned_document = clean_text(document)

print(cleaned_document)
```

In RAG, functions can be created for:
- Document loading
- Text cleaning
- Chunking
- Embedding generation
- Retrieval
- Answer generation

### 7. Conditional Statements

Conditional statements execute code based on a condition.

Example:

```python
similarity_score = 0.85

if similarity_score >= 0.75:
    print("Relevant document found")
else:
    print("Document is not sufficiently relevant")
```

This is a simplified example of how an application might apply a relevance threshold. Actual retrieval systems require suitable evaluation and threshold selection.

### 8. File Handling

Python can read and write files.

Example:

```python
with open("document.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

This is useful when working with text documents.

### 9. Exception Handling

Exception handling helps manage errors without unexpectedly stopping an application.

Example:

```python
try:
    with open("document.txt", "r", encoding="utf-8") as file:
        content = file.read()

    print(content)

except FileNotFoundError:
    print("Document not found.")
```

In RAG, errors can occur during:
- Document loading
- API requests
- Embedding generation
- Vector database operations
- LLM responses

### 10. Classes and Objects

Classes help organize code into reusable structures.

Example:

```python
class Document:
    def __init__(self, title, content):
        self.title = title
        self.content = content

document = Document(
    "RAG Introduction",
    "RAG combines retrieval and generation."
)

print(document.title)
print(document.content)
```

Classes can represent documents, retrievers, and other application components.

## 4. Important Python Libraries for RAG

Python provides many libraries that help build RAG applications.

### 1. LangChain

<text>**Purpose:** Framework for building LLM applications and workflows.</text>

Common uses:
- Document loading
- Text splitting
- Embedding integration
- Retriever integration
- Prompt templates
- Connecting LLMs

Website: https://www.langchain.com/

Documentation: https://docs.langchain.com/

### 2. LlamaIndex

<text>**Purpose:** Framework focused on connecting LLMs with external data.</text>

Common uses:
- Document indexing
- Data connectors
- Retrieval
- Query engines
- RAG applications

Website: https://www.llamaindex.ai/

Documentation: https://developers.llamaindex.ai/

### 3. ChromaDB

<text>**Purpose:** Vector database for storing and searching embeddings.</text>

Common uses:
- Storing document embeddings
- Similarity search
- Metadata filtering
- Retrieving relevant chunks

Website: https://www.trychroma.com/

Documentation: https://docs.trychroma.com/

### 4. Sentence Transformers

<text>**Purpose:** Generate text embeddings using pretrained models.</text>

Common uses:
- Sentence embeddings
- Semantic similarity
- Semantic search
- Retrieval systems

Website: https://sbert.net/

Documentation: https://sbert.net/docs/

### 5. Hugging Face Transformers

<text>**Purpose:** Provides pretrained Transformer models and tools for working with them.</text>

Common uses:
- Loading pretrained models
- Text processing
- Embedding workflows
- NLP tasks
- Model inference

Website: https://huggingface.co/

Documentation: https://huggingface.co/docs/transformers/

### 6. PyPDF

<text>**Purpose:** Extract text and information from PDF documents.</text>

Common uses:
- Reading PDF files
- Extracting text
- Accessing PDF pages

Documentation: https://pypdf.readthedocs.io/

### 7. FastAPI

<text>**Purpose:** Build APIs for Python applications.</text>

Common uses:
- Creating RAG endpoints
- Receiving user questions
- Returning generated answers
- Connecting a frontend to a RAG backend

Website: https://fastapi.tiangolo.com/

## 5. Installing Python Libraries

Python uses package managers such as `pip` to install external libraries.

Example:

```bash
pip install langchain chromadb sentence-transformers pypdf fastapi
```

For a project, it is better to create a virtual environment.

### Create a Virtual Environment

On Windows:

```powershell
python -m venv .venv
```

Activate it:

```powershell
.venv\Scripts\Activate.ps1
```

Install the required packages:

```powershell
pip install langchain chromadb sentence-transformers pypdf fastapi
```

Save installed dependencies:

```powershell
pip freeze > requirements.txt
```

**Note:** Frameworks often use separate integration packages. Install the relevant packages based on the libraries and versions used by your project.

## 6. Understanding Document Processing with Python

Document processing is one of the first stages of a RAG application.

Suppose you have a PDF file containing information about Artificial Intelligence.

Python can extract its text.

Example using PyPDF:

```python
from pypdf import PdfReader

reader = PdfReader("document.pdf")

text = ""

for page in reader.pages:
    page_text = page.extract_text() or ""
    text += page_text + "\n"

print(text)
```

This code:
1. Opens the PDF.
2. Reads each page.
3. Extracts available text.
4. Combines the extracted text.

The extracted text can then be cleaned, divided into chunks, and processed further.

**Important:** Scanned PDFs may require OCR because they do not necessarily contain extractable text.

## 7. Understanding Text Chunking with Python

After extracting text, a RAG application usually divides it into smaller chunks.

Example:

```python
text = """
Artificial Intelligence is a field of computer science.
Machine Learning is a branch of Artificial Intelligence.
Deep Learning uses neural networks.
"""

chunk_size = 60

chunks = [
    text[i:i + chunk_size]
    for i in range(0, len(text), chunk_size)
]

for chunk in chunks:
    print(chunk)
```

This is a simple character-based example.

In production RAG systems, chunking strategies may use:
- Character-based splitting
- Recursive text splitting
- Sentence-based splitting
- Token-based splitting
- Structure-aware splitting

Chunking should preserve useful context rather than divide text arbitrarily.

## 8. Understanding Embeddings with Python

Embeddings convert text into numerical vectors.

Example using Sentence Transformers:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

sentences = [
    "What is Artificial Intelligence?",
    "Explain AI in simple words.",
    "What is the weather today?"
]

embeddings = model.encode(sentences)

print(embeddings.shape)
```

The model converts each sentence into a vector.

These vectors can be used for semantic similarity and document retrieval.

The embedding dimensions depend on the selected model.

## 9. Understanding Vector Storage with Python

After generating embeddings, a RAG system needs to store them for retrieval.

Example using ChromaDB:

```python
import chromadb

client = chromadb.Client()

collection = client.create_collection(
    name="rag_documents"
)

collection.add(
    documents=[
        "Artificial Intelligence enables machines to perform intelligent tasks.",
        "Machine Learning is a branch of Artificial Intelligence."
    ],
    ids=["doc1", "doc2"]
)

results = collection.query(
    query_texts=["What is Machine Learning?"],
    n_results=1
)

print(results["documents"])
```

ChromaDB can generate embeddings automatically when a suitable embedding function is configured.

For this simple example, ChromaDB uses its default embedding function. In a real application, choose and configure an embedding model that is appropriate for your data and retrieval requirements.

## 10. Understanding LLM Integration with Python

A RAG application sends the retrieved context and user's question to an LLM.

The LLM generates an answer using the supplied information.

A simplified example using an API client might look like this:

```python
from openai import OpenAI

client = OpenAI()

context = """
RAG stands for Retrieval-Augmented Generation.
It combines information retrieval with language generation.
"""

question = "What is RAG?"

response = client.responses.create(
    model="YOUR_MODEL_NAME",
    input=f"""
    Answer the question using the context below.

    Context:
    {context}

    Question:
    {question}
    """
)

print(response.output_text)
```

Replace `YOUR_MODEL_NAME` with a model supported by your API account.

For real applications, store API keys in environment variables rather than writing them directly in source code.

## 11. Complete RAG Workflow Using Python

Python connects the different components of a RAG application.

A simplified workflow looks like this:

```text
PDF Documents
      |
      v
Python Document Loader
      |
      v
Text Extraction
      |
      v
Text Chunking
      |
      v
Embedding Model
      |
      v
Vector Database
      |
      v
User Question
      |
      v
Question Embedding
      |
      v
Document Retrieval
      |
      v
Retrieved Context
      |
      v
LLM API
      |
      v
Generated Answer
```

Python acts as the programming layer that connects document processing, embeddings, retrieval, and generation.

## 12. Important Python Concepts to Focus On

Before building a complete RAG application, understand these concepts:

| Concept | Why It Is Important |
|---|---|
| Variables | Store questions, documents, and results |
| Strings | Handle extracted text |
| Lists | Store document chunks |
| Dictionaries | Store document metadata |
| Loops | Process multiple documents |
| Functions | Build reusable components |
| Conditional Statements | Apply application logic |
| File Handling | Read and write documents |
| Exception Handling | Manage errors |
| Classes and Objects | Organize application components |
| Modules | Organize Python code |
| Virtual Environments | Manage dependencies |
| APIs | Connect to external LLM services |
| Async Programming | Handle asynchronous operations |

## 13. Common Interview Questions

**Q1. Why is Python widely used in RAG development?**

Python has a large ecosystem of libraries for document processing, embeddings, vector databases, LLM integration, and application development.

**Q2. What is LangChain?**

LangChain is a framework that helps developers build applications using LLMs and connect them with external tools and data sources.

**Q3. What is LlamaIndex?**

LlamaIndex is a framework designed to connect LLMs with external data sources and build retrieval-based applications.

**Q4. What is ChromaDB?**

ChromaDB is a vector database used to store and retrieve embeddings.

**Q5. What is Sentence Transformers?**

Sentence Transformers is a library that generates embeddings for sentences and other text.

**Q6. Why do we use PyPDF?**

PyPDF is a Python library used to read PDF files and extract available text.

**Q7. Why are virtual environments important?**

Virtual environments isolate project dependencies and help prevent package conflicts between different Python projects.

**Q8. What is the role of FastAPI in RAG?**

FastAPI can expose RAG functionality through API endpoints so that frontend applications or other services can interact with the system.

**Q9. What is the purpose of Python dictionaries in RAG?**

Dictionaries can store document content, metadata, retrieval results, and other structured information.

**Q10. Can we build RAG without LangChain?**

Yes. RAG can be built using Python and individual libraries for document processing, embeddings, vector storage, retrieval, and LLM integration.

## 14. Practice Exercises

1. Create a Python list containing five document names.
2. Create a dictionary containing a document title and its content.
3. Write a function that converts text to lowercase.
4. Read a text file using Python.
5. Write a program that divides text into smaller chunks.
6. Extract text from a PDF using PyPDF.
7. Generate embeddings using Sentence Transformers.
8. Store sample documents in ChromaDB.
9. Retrieve relevant documents using a similarity search.
10. Explain how Python connects the components of a RAG system.

## 15. Key Takeaways

- Python is widely used to develop RAG applications.
- Basic Python knowledge is important before building RAG systems.
- Lists and dictionaries are useful for handling documents and metadata.
- Functions help organize reusable RAG components.
- PyPDF can extract text from PDFs.
- Sentence Transformers can generate embeddings.
- ChromaDB can store and retrieve vector representations.
- LangChain and LlamaIndex provide frameworks for RAG development.
- FastAPI can expose RAG functionality through APIs.
- Python connects document processing, retrieval, and LLM generation.

## 16. What's Next?

Now that we understand the Python concepts and libraries used in RAG, the next topic is **What Is NLP (Natural Language Processing)?**

We will learn how computers process, analyze, and understand human language.

[Next: What Is NLP?](what-is-nlp.md)
