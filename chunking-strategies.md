# Chunking Strategies in RAG

## 1. What Are Chunking Strategies?

Chunking strategies are different methods used to divide large documents into smaller, meaningful sections called chunks.

In a RAG (Retrieval-Augmented Generation) system, documents need to be divided into manageable sections before generating embeddings and storing them in a vector database.

Choosing the right chunking strategy is important because it affects:

- Retrieval accuracy.
- Context preservation.
- Search performance.
- Embedding quality.
- LLM response quality.

Different documents require different chunking approaches.

For example, a research paper, a PDF table, and a source code file may need different chunking strategies.

## 2. Why Do We Need Different Chunking Strategies?

Not all documents have the same structure.

Consider these examples:

- A simple text document contains paragraphs.
- A research paper contains headings, sections, and references.
- A PDF report contains tables and images.
- A programming file contains functions and classes.

Using the same chunking method for every document may produce poor results.

A suitable strategy helps keep related information together and improves retrieval.

## 3. Fixed-Size Chunking

Fixed-size chunking divides text into sections based on a predefined size.

The size can be measured in characters, words, or tokens.

### Example

Suppose we have a document containing 1,000 words.

We divide it into chunks of approximately 200 words.

```text
Original Document: 1,000 Words

        |
        v

Chunk 1: 200 Words
Chunk 2: 200 Words
Chunk 3: 200 Words
Chunk 4: 200 Words
Chunk 5: 200 Words
```

### Python Example

```python
text = """
Artificial intelligence is changing technology.
Machine learning helps computers learn from data.
Deep learning uses neural networks.
Natural language processing works with human language.
"""

chunk_size = 100

chunks = [
    text[i:i + chunk_size]
    for i in range(0, len(text), chunk_size)
]

for index, chunk in enumerate(chunks, start=1):
    print(f"Chunk {index}:")
    print(chunk)
```

### Advantages

- Simple to implement.
- Easy to control chunk size.
- Suitable for basic documents.

### Disadvantages

- May split sentences.
- May separate related information.
- Does not understand semantic meaning.

## 4. Recursive Character Chunking

Recursive character chunking divides text using a sequence of separators.

It attempts to split text at natural boundaries before using smaller separators.

Common separators include:

1. Paragraph breaks.
2. Line breaks.
3. Sentence boundaries.
4. Spaces.
5. Individual characters.

### Example

```text
Original Document
       |
       v
Try Paragraph Boundaries
       |
       v
Try Line Breaks
       |
       v
Try Sentence Boundaries
       |
       v
Try Smaller Separators
       |
       v
Final Chunks
```

### Python Example Using LangChain

Install the required package:

```bash
pip install langchain-text-splitters
```

Code:

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text = """
Artificial intelligence is a field of computer science.

Machine learning is a subset of artificial intelligence.

Deep learning uses neural networks to learn patterns.
"""

splitter = RecursiveCharacterTextSplitter(
    chunk_size=100,
    chunk_overlap=20
)

chunks = splitter.split_text(text)

for index, chunk in enumerate(chunks, start=1):
    print(f"Chunk {index}:")
    print(chunk)
```

### Advantages

- Attempts to preserve natural text boundaries.
- Flexible for different document types.
- Useful as a general-purpose starting point.

### Disadvantages

- Does not fully understand semantic relationships.
- May still separate related information.
- Results depend on the selected separators and chunk size.

## 5. Sentence-Based Chunking

Sentence-based chunking divides text using sentence boundaries.

Instead of splitting text at an arbitrary character position, it attempts to keep complete sentences together.

### Example

Original text:

```text
Artificial intelligence is changing technology.
Machine learning is a part of AI.
Deep learning uses neural networks.
```

After sentence-based chunking:

```text
Chunk 1:
Artificial intelligence is changing technology.

Chunk 2:
Machine learning is a part of AI.

Chunk 3:
Deep learning uses neural networks.
```

Sentences can also be grouped into larger chunks based on a target size.

### Advantages

- Preserves complete sentences.
- Reduces incomplete text.
- Useful for sentence-level retrieval.

### Disadvantages

- Sentence lengths can vary.
- Individual sentences may lack context.
- Large documents may require additional grouping.

## 6. Paragraph-Based Chunking

Paragraph-based chunking divides documents according to paragraph boundaries.

Each paragraph can become a chunk, or multiple related paragraphs can be combined.

### Example

```text
Paragraph 1:

Artificial intelligence is a field of computer science
that focuses on building intelligent systems.

Paragraph 2:

Machine learning is a subset of artificial intelligence
that allows computers to learn from data.
```

Each paragraph can be processed as a separate chunk.

### Advantages

- Preserves natural document structure.
- Keeps related sentences together.
- Easy to understand and implement.

### Disadvantages

- Paragraph lengths vary.
- Some paragraphs may be too large.
- Some paragraphs may contain too little information.

## 7. Semantic Chunking

Semantic chunking divides text based on meaning rather than only character or token count.

It attempts to keep semantically related sentences together.

A semantic chunking approach may use embeddings to identify changes in meaning between consecutive sentences.

### Example

Consider the following text:

```text
AI is a field of computer science.

Machine learning is a subset of AI.

Deep learning uses neural networks.

Python is a popular programming language.

JavaScript is commonly used for web development.
```

A semantic chunking system may group the first three sentences together because they discuss AI and machine learning.

It may group the remaining sentences separately because they discuss programming languages.

### Advantages

- Can preserve meaningful sections.
- Helps maintain topic consistency.
- Useful for documents containing multiple subjects.

### Disadvantages

- More complex to implement.
- May require embedding models.
- Can increase processing time and computational cost.
- Results depend on the embedding model and splitting rules.

## 8. Recursive vs Semantic Chunking

These strategies solve the same general problem using different approaches.

| Recursive Chunking | Semantic Chunking |
|---|---|
| Uses text separators | Uses semantic relationships |
| Focuses on text structure | Focuses on meaning |
| Usually simpler | Usually more complex |
| Does not require embeddings | Often uses embeddings |
| Good general-purpose starting point | Useful when topic boundaries matter |

Recursive chunking is often a practical starting point for basic RAG systems.

Semantic chunking can be useful when preserving topic boundaries is especially important.

Neither strategy is automatically better for every application.

## 9. Document Structure-Based Chunking

Document structure-based chunking divides content using the organization of the original document.

It can use:

- Headings.
- Subheadings.
- Sections.
- Chapters.
- Paragraphs.
- Tables.

### Example

Consider a technical document:

```text
Chapter 1: Introduction

    Section 1.1: Artificial Intelligence

    Section 1.2: Machine Learning

Chapter 2: Deep Learning

    Section 2.1: Neural Networks

    Section 2.2: Training Models
```

A structure-aware chunking system can preserve section titles with their related content.

For example:

```text
Chunk 1:

Heading: Artificial Intelligence

Content:
Artificial intelligence is a field of computer science...
```

### Advantages

- Preserves document hierarchy.
- Maintains section context.
- Useful for manuals, reports, and research papers.

### Disadvantages

- Requires reliable document parsing.
- Document structures may be inconsistent.
- Complex layouts can be difficult to process.

## 10. Overlapping Chunking

Overlapping chunking creates chunks that share a portion of text with neighboring chunks.

It can be combined with fixed-size or recursive chunking.

### Example

```text
Chunk 1:
A B C D E F

Chunk 2:
E F G H I J

Chunk 3:
I J K L M N
```

Here, neighboring chunks share some content.

### Advantages

- Helps preserve context across boundaries.
- Reduces information loss between adjacent chunks.
- Can improve retrieval for content spanning chunk boundaries.

### Disadvantages

- Creates duplicate content.
- Increases the number of chunks.
- Requires additional storage and processing.

The amount of overlap should be selected based on the document and retrieval requirements.

## 11. Code-Aware Chunking

Code-aware chunking divides source code using programming structures rather than arbitrary character positions.

For example:

- Functions.
- Classes.
- Methods.
- Modules.
- Code blocks.

### Example

```python
class Calculator:

    def add(self, a, b):
        return a + b

    def subtract(self, a, b):
        return a - b
```

A code-aware chunker may keep the class or individual methods together instead of splitting them in the middle.

### Advantages

- Preserves code structure.
- Keeps functions and classes understandable.
- Useful for code search and coding assistants.

### Disadvantages

- Requires language-aware parsing.
- Different programming languages have different structures.
- Large functions may still need additional splitting.

## 12. Comparing Chunking Strategies

| Strategy | Main Idea | Suitable For |
|---|---|---|
| Fixed-size | Split by predefined size | Simple text |
| Recursive | Split using multiple separators | General documents |
| Sentence-based | Split at sentence boundaries | Sentence-level content |
| Paragraph-based | Split at paragraph boundaries | Articles and reports |
| Semantic | Split by meaning | Topic-based documents |
| Structure-based | Split using headings and sections | Manuals and research papers |
| Overlapping | Share text between chunks | Context preservation |
| Code-aware | Split by code structures | Source code repositories |

## 13. How to Choose the Right Chunking Strategy?

There is no universal chunking strategy for every RAG application.

The selection depends on:

### 1. Document Type

Different formats have different structures.

For example:

- Articles may work well with paragraph-based chunking.
- Research papers may benefit from structure-aware chunking.
- Source code may require code-aware chunking.

### 2. Document Length

Large documents may require recursive or hierarchical splitting.

### 3. Retrieval Requirements

If users ask specific questions, smaller and focused chunks may help.

If questions require broader context, larger chunks may be more useful.

### 4. Embedding Model Limits

The chunk size must fit within the embedding model's supported input length.

### 5. Evaluation Results

Test different strategies using representative questions.

Compare retrieval metrics such as:

- Recall@K.
- Precision@K.
- Mean Reciprocal Rank (MRR).
- Context relevance.

Choose the strategy that provides the best results for the application.

## 14. Chunking Strategies in RAG

Chunking strategies are part of the RAG indexing pipeline.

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
          Text Processing
                 |
                 v
          Chunking Strategy
                 |
                 v
           Text Chunks
                 |
                 v
         Embedding Model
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

Imagine building a RAG application for company documentation.

The documents include:

- Employee policies.
- Technical manuals.
- Project reports.
- Frequently asked questions.

A possible approach:

1. Load all documents.
2. Parse their content and structure.
3. Use paragraph or structure-based chunking for policies.
4. Use recursive chunking for general text.
5. Preserve headings and metadata.
6. Generate embeddings.
7. Store chunks in a vector database.
8. Retrieve relevant chunks when users ask questions.

Different document types may benefit from different strategies within the same application.

## 15. Common Mistakes

1. **Using one strategy for every document:** Different document types may require different splitting methods.
2. **Ignoring document structure:** Headings and sections provide useful context.
3. **Using excessive overlap:** Too much overlap creates unnecessary duplication.
4. **Choosing chunk size without testing:** Chunk size should be evaluated using real queries.
5. **Ignoring embedding limits:** Chunks must fit the embedding model's supported input length.
6. **Losing metadata:** Preserve source information and section details.
7. **Assuming semantic chunking is always better:** Its additional complexity should be justified by retrieval improvements.

## 16. Interview Questions

**Q1. What are chunking strategies?**

Chunking strategies are methods used to divide large documents into smaller sections for efficient processing and retrieval.

**Q2. What is fixed-size chunking?**

It divides text into sections using a predefined size.

**Q3. What is recursive character chunking?**

It uses multiple separators to divide text while attempting to preserve natural text boundaries.

**Q4. What is semantic chunking?**

It divides text based on semantic meaning and relationships between sections.

**Q5. What is the difference between recursive and semantic chunking?**

Recursive chunking focuses on text structure and separators, while semantic chunking focuses on meaning.

**Q6. What is structure-based chunking?**

It divides documents using headings, sections, chapters, and other structural elements.

**Q7. What is code-aware chunking?**

It divides source code using programming structures such as functions, classes, and methods.

**Q8. Which chunking strategy is best for RAG?**

There is no universally best strategy. The choice depends on document structure, query requirements, and retrieval evaluation.

**Q9. Why is chunk overlap useful?**

It helps preserve context between consecutive chunks when information spans a chunk boundary.

## 17. Practice Exercises

1. Implement fixed-size chunking using Python.
2. Implement recursive chunking using LangChain.
3. Compare sentence-based and paragraph-based chunking.
4. Research how semantic chunking uses embeddings.
5. Experiment with different chunk sizes and overlap values.
6. Design a chunking approach for a research paper.
7. Explain why code-aware chunking is useful for coding assistants.
8. Compare retrieval quality using two different chunking strategies.

## 18. Key Takeaways

- Chunking strategies determine how documents are divided into smaller sections.
- Fixed-size chunking is simple and easy to implement.
- Recursive chunking is a useful general-purpose approach.
- Sentence and paragraph chunking preserve natural text boundaries.
- Semantic chunking focuses on meaning.
- Structure-based chunking preserves document hierarchy.
- Overlapping chunks can help maintain context.
- Code-aware chunking preserves programming structures.
- The best strategy should be selected through retrieval evaluation.

---

**Next Topic:** Metadata and Filtering
