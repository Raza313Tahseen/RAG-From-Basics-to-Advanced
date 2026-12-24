# Text Chunking in RAG

## 1. What Is Text Chunking?

Text chunking is the process of dividing large documents into smaller sections called **chunks**.

In a RAG (Retrieval-Augmented Generation) system, documents can contain thousands of words. Processing an entire document as one large piece of text can make retrieval less efficient.

Chunking divides the document into smaller, manageable sections so that relevant information can be retrieved when a user asks a question.

### Example

Original document:

```text
Artificial Intelligence

Artificial intelligence is a branch of computer science.
It focuses on building systems that can perform tasks
that normally require human intelligence.

Machine Learning

Machine learning is a subset of artificial intelligence.
It allows computers to learn patterns from data.
```

After chunking:

**Chunk 1:**

```text
Artificial Intelligence

Artificial intelligence is a branch of computer science.
It focuses on building systems that can perform tasks
that normally require human intelligence.
```

**Chunk 2:**

```text
Machine Learning

Machine learning is a subset of artificial intelligence.
It allows computers to learn patterns from data.
```

The original document is now divided into smaller sections.

## 2. Why Is Text Chunking Important?

Text chunking is an important step in preparing documents for RAG.

It helps to:

- Divide large documents into manageable sections.
- Improve information retrieval.
- Reduce unnecessary context.
- Work within embedding model input limits.
- Provide relevant context to LLMs.
- Make document search more efficient.

For example, if a user asks:

```text
What is machine learning?
```

A RAG system should retrieve the section explaining machine learning instead of returning an entire 100-page document.

Chunking makes this possible.

## 3. How Does Text Chunking Work?

A typical chunking process follows these steps:

```text
        Original Document
                |
                v
         Extracted Text
                |
                v
         Text Chunking
                |
                v
       Smaller Text Sections
                |
                v
       Generate Embeddings
                |
                v
         Vector Database
                |
                v
             Retrieval
```

### Step 1: Load Documents

Read information from PDFs, Word files, websites, and other sources.

### Step 2: Extract Text

Extract the available text from the documents.

### Step 3: Divide the Text

Split the extracted text into smaller sections according to the selected chunking strategy.

### Step 4: Generate Embeddings

Convert each chunk into a numerical vector using an embedding model.

### Step 5: Store Chunks

Store the embeddings, text, and associated metadata in a vector database.

### Step 6: Retrieve Relevant Chunks

When a user asks a question, retrieve the chunks that are most relevant to the query.

## 4. What Is Chunk Size?

Chunk size determines how much text is included in one chunk.

It may be measured using:

- Characters.
- Words.
- Tokens.

In many RAG applications, token-based chunk sizes are useful because embedding models and LLMs have token limits.

### Example

Suppose a document contains 1,000 words.

If we divide it into chunks of approximately 200 words, we get around five chunks, assuming no overlap and ignoring boundary effects.

```text
Original Document: 1,000 Words

Chunk 1: 200 Words
Chunk 2: 200 Words
Chunk 3: 200 Words
Chunk 4: 200 Words
Chunk 5: 200 Words
```

Actual chunk sizes depend on the splitting method.

## 5. What Is Chunk Overlap?

Chunk overlap means repeating a small portion of text between consecutive chunks.

It helps preserve context when a sentence or topic continues across a chunk boundary.

### Example Without Overlap

```text
Chunk 1:
Machine learning allows computers to learn patterns
from data and improve their predictions.

Chunk 2:
These predictions can help solve real-world problems.
```

### Example With Overlap

```text
Chunk 1:
Machine learning allows computers to learn patterns
from data and improve their predictions.

Chunk 2:
from data and improve their predictions.
These predictions can help solve real-world problems.
```

The repeated text provides additional context to the second chunk.

### Why Is Overlap Useful?

- Reduces the chance of losing context at boundaries.
- Helps preserve relationships between sentences.
- Can improve retrieval for information spanning adjacent sections.

However, too much overlap creates redundant chunks and increases storage and processing costs.

## 6. Types of Text Chunking

There are several ways to divide documents into chunks.

### 6.1 Fixed-Size Chunking

Fixed-size chunking divides text into sections of a predefined size.

For example:

```text
Chunk Size: 100 Words

Document
   |
   v
Chunk 1: First 100 Words
Chunk 2: Next 100 Words
Chunk 3: Next 100 Words
```

**Advantages:**

- Simple to implement.
- Easy to control chunk size.
- Useful for basic RAG systems.

**Disadvantages:**

- May split sentences.
- May separate related information.
- Does not understand document meaning.

### 6.2 Sentence-Based Chunking

Sentence-based chunking divides text using sentence boundaries.

Example:

```text
Sentence 1: AI is transforming technology.

Sentence 2: Machine learning is part of AI.

Sentence 3: Deep learning uses neural networks.
```

Each sentence or group of sentences can become a chunk.

**Advantages:**

- Preserves sentence boundaries.
- Reduces incomplete sentences.
- Easy to understand.

**Disadvantages:**

- Sentence lengths vary.
- Some sentences may lack enough context.

### 6.3 Paragraph-Based Chunking

Paragraph-based chunking divides documents according to paragraph boundaries.

Example:

```text
Paragraph 1:
Artificial intelligence is a field of computer science.

Paragraph 2:
Machine learning is a subset of artificial intelligence.
```

Each paragraph can become a separate chunk or be combined with nearby paragraphs.

**Advantages:**

- Preserves natural text structure.
- Keeps related sentences together.

**Disadvantages:**

- Paragraph lengths can vary significantly.
- Some paragraphs may be too large or too small.

### 6.4 Recursive Character Chunking

Recursive character chunking divides text using a sequence of separators.

For example:

1. Paragraph boundaries.
2. Line breaks.
3. Sentence boundaries.
4. Spaces.
5. Individual characters, if necessary.

It attempts to keep related text together while respecting a target chunk size.

**Advantages:**

- More flexible than simple fixed-size splitting.
- Tries to preserve natural text boundaries.
- Useful for general-purpose RAG applications.

### 6.5 Semantic Chunking

Semantic chunking divides text based on meaning rather than only character or token count.

It attempts to keep semantically related sentences together.

Example:

```text
Topic 1: Artificial Intelligence

AI is a field of computer science.
It focuses on intelligent systems.

Topic 2: Machine Learning

ML allows computers to learn from data.
It uses algorithms to identify patterns.
```

**Advantages:**

- Can preserve meaningful sections.
- Helps keep related information together.

**Disadvantages:**

- More complex to implement.
- May require embedding models.
- Can increase processing time and cost.

## 7. Implementing Text Chunking Using Python

Let's start with a simple example using Python.

### Example: Fixed-Size Chunking

```python
text = """
Artificial intelligence is a field of computer science.
Machine learning is a subset of artificial intelligence.
Deep learning uses neural networks.
"""

chunk_size = 50

chunks = [
    text[i:i + chunk_size]
    for i in range(0, len(text), chunk_size)
]

for index, chunk in enumerate(chunks, start=1):
    print(f"Chunk {index}:")
    print(chunk)
    print()
```

This example divides text into sections containing up to 50 characters.

It is a basic demonstration. It does not preserve sentence boundaries.

## 8. Text Chunking Using LangChain

LangChain provides text splitters that make chunking easier.

Install the required package:

```bash
pip install langchain-text-splitters
```

Example:

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text = """
Artificial intelligence is a field of computer science.
Machine learning is a subset of artificial intelligence.
Deep learning uses neural networks.
Natural language processing helps computers understand language.
"""

splitter = RecursiveCharacterTextSplitter(
    chunk_size=100,
    chunk_overlap=20
)

chunks = splitter.split_text(text)

for index, chunk in enumerate(chunks, start=1):
    print(f"Chunk {index}:")
    print(chunk)
    print()
```

### Understanding the Parameters

**`chunk_size`**

Defines the maximum target size of each chunk. With this splitter, the default length measurement is characters.

**`chunk_overlap`**

Defines how much text should overlap between consecutive chunks.

**`split_text()`**

Divides the input text into smaller sections.

The recursive splitter tries to preserve natural text boundaries while respecting the configured size.

## 9. Chunking Documents Using LangChain

We can also split loaded document objects while preserving their metadata.

Example:

```python
from langchain_community.document_loaders import TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter

loader = TextLoader("sample.txt", encoding="utf-8")

documents = loader.load()

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50
)

chunks = splitter.split_documents(documents)

for chunk in chunks:
    print("Content:", chunk.page_content)
    print("Metadata:", chunk.metadata)
    print()
```

This example:

1. Loads a text file.
2. Creates a text splitter.
3. Divides the loaded document into chunks.
4. Preserves the original document metadata.
5. Prints each chunk and its metadata.

## 10. How to Choose the Right Chunk Size?

There is no single chunk size that works for every RAG application.

The choice depends on document structure, embedding model limits, retrieval requirements, and the type of questions users ask.

| Chunk Size | Possible Characteristics |
|---|---|
| Small | More focused information, but may lose context |
| Medium | Can balance context and retrieval precision |
| Large | More context, but may include irrelevant information |

Consider the following factors:

- Document length and structure.
- Embedding model input limits.
- User query types.
- Retrieval quality.
- LLM context window.
- Storage and processing costs.

The best approach is to test different chunk sizes using representative questions and evaluate retrieval performance.

## 11. Common Chunking Mistakes

### 1. Very Small Chunks

Small chunks may lose important context.

**Solution:** Keep enough surrounding information to understand the content.

### 2. Very Large Chunks

Large chunks may contain unrelated information and make retrieval less precise.

**Solution:** Experiment with smaller, meaningful sections.

### 3. Too Much Overlap

Excessive overlap creates duplicate information.

**Solution:** Use overlap only when it provides useful context.

### 4. Breaking Sentences

Splitting text in the middle of sentences can make chunks difficult to understand.

**Solution:** Use sentence-aware or recursive splitting when appropriate.

### 5. Losing Metadata

If metadata is removed during chunking, identifying the original source becomes difficult.

**Solution:** Preserve source, page number, and other useful metadata.

### 6. Ignoring Document Structure

Splitting a document without considering headings and sections can separate related information.

**Solution:** Use structure-aware chunking for complex documents.

## 12. Text Chunking in RAG

Chunking connects document preparation with embedding generation and retrieval.

A typical indexing pipeline:

```text
          PDF / DOCX / TXT
                  |
                  v
           Document Loading
                  |
                  v
           Document Parsing
                  |
                  v
             Text Cleaning
                  |
                  v
             Text Chunking
                  |
                  v
          Embedding Generation
                  |
                  v
           Vector Database
                  |
                  v
               Retrieval
                  |
                  v
              LLM Answer
```

### Example

Suppose a company has a 100-page employee handbook.

A user asks:

```text
How many days of annual leave are allowed?
```

Instead of sending the entire handbook to the LLM:

1. The system loads and parses the handbook.
2. It divides the content into chunks.
3. It generates embeddings for those chunks.
4. It retrieves chunks related to annual leave.
5. It sends the relevant context to the LLM.
6. The LLM generates an answer using the retrieved information.

This makes information retrieval more focused and efficient.

## 13. Interview Questions

**Q1. What is text chunking?**

Text chunking is the process of dividing large documents into smaller sections for efficient processing and retrieval.

**Q2. Why is chunking important in RAG?**

It allows the system to retrieve relevant sections instead of processing entire documents.

**Q3. What is chunk overlap?**

Chunk overlap is the repeated portion of text shared between consecutive chunks to help preserve context.

**Q4. What is fixed-size chunking?**

It divides text into sections based on a predefined size.

**Q5. What is semantic chunking?**

It divides text based on meaning and semantic relationships rather than only fixed character or token counts.

**Q6. What is recursive character chunking?**

It splits text using multiple separators, attempting to preserve natural text boundaries while respecting a target chunk size.

**Q7. What happens if chunks are too large?**

They may contain unnecessary information, increase processing costs, and reduce retrieval precision.

**Q8. What happens if chunks are too small?**

They may lose important context and become difficult to understand independently.

**Q9. Which chunking strategy is suitable for a basic RAG application?**

Recursive character chunking is a useful starting point because it is flexible and attempts to preserve natural text boundaries. The strategy should still be evaluated for the specific application.

## 14. Practice Exercises

1. Divide a text document into fixed-size chunks using Python.
2. Implement chunking with different chunk sizes.
3. Experiment with different overlap values.
4. Use LangChain's `RecursiveCharacterTextSplitter`.
5. Load a PDF and divide its extracted text into chunks.
6. Compare fixed-size and paragraph-based chunking.
7. Explain why chunking improves information retrieval in RAG.

## 15. Key Takeaways

- Text chunking divides large documents into smaller sections.
- Chunks are used for embedding generation and retrieval.
- Chunk size controls how much text each chunk contains.
- Chunk overlap helps preserve context between adjacent chunks.
- Common strategies include fixed-size, sentence-based, paragraph-based, recursive, and semantic chunking.
- LangChain provides useful text-splitting tools.
- Chunking strategy should be evaluated using real retrieval tasks.
- Good chunking helps improve the quality of a RAG system.

---

**Next Topic:** Chunking Strategies
