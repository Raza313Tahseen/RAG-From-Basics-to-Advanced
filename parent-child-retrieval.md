# Parent-Child Retrieval in RAG

## 1. What Is Parent-Child Retrieval?

Parent-child retrieval is an advanced RAG technique that uses smaller document chunks for searching while retaining their relationship with larger document sections.

When documents are divided into small chunks, important context can sometimes be lost.

For example, a small chunk may contain a technical explanation without the heading or surrounding information needed to understand it.

Parent-child retrieval addresses this problem by connecting smaller child chunks to their larger parent sections.

**Simple definition:**

Parent-child retrieval searches using small child chunks but can return larger parent sections to provide more complete context to the LLM.

## 2. Why Is Parent-Child Retrieval Needed?

Imagine a document containing the following section:

```text
Machine Learning

Machine learning is a branch of artificial intelligence.

Types of Machine Learning:

1. Supervised Learning
2. Unsupervised Learning
3. Reinforcement Learning

Supervised Learning uses labeled training data
to learn relationships between inputs and outputs.
```

Suppose the document is divided into very small chunks.

One child chunk might contain only:

```text
Supervised Learning uses labeled training data
to learn relationships between inputs and outputs.
```

This chunk may be enough to answer a simple question.

However, if the user asks:

```text
Explain the different types of machine learning
and how supervised learning works.
```

The system may need information from multiple parts of the document.

Parent-child retrieval allows the system to search smaller chunks and retrieve their larger parent sections when additional context is needed.

## 3. What Are Parent Chunks and Child Chunks?

### A. Parent Chunk

A parent chunk is a larger section of a document that contains broader information.

It may include:

- A heading.
- Multiple paragraphs.
- Related explanations.
- Examples.
- Additional context.

Example:

```text
Parent Chunk:

Machine Learning

Machine learning is a branch of artificial intelligence.

Types of Machine Learning:

1. Supervised Learning
2. Unsupervised Learning
3. Reinforcement Learning

Supervised Learning uses labeled training data
to learn relationships between inputs and outputs.
```

### B. Child Chunk

A child chunk is a smaller section created from a parent chunk.

It contains a focused piece of information that can be retrieved independently.

Example:

```text
Child Chunk 1:
Machine learning is a branch of artificial intelligence.

Child Chunk 2:
The three main types of machine learning are
supervised, unsupervised, and reinforcement learning.

Child Chunk 3:
Supervised Learning uses labeled training data
to learn relationships between inputs and outputs.
```

Each child chunk maintains a reference to its parent.

## 4. How Parent-Child Retrieval Works

A typical workflow looks like this:

```text
             Original Document
                    |
                    v
              Parent Chunks
                    |
                    v
              Child Chunks
                    |
                    v
          Generate Child Embeddings
                    |
                    v
           Store in Vector Database
                    |
                    v
               User Query
                    |
                    v
             Query Embedding
                    |
                    v
          Search Child Chunks
                    |
                    v
          Find Matching Children
                    |
                    v
           Retrieve Parent Chunks
                    |
                    v
          Prepare Context for LLM
                    |
                    v
              Generate Answer
```

### Step-by-step explanation

1. **Document Loading:** Load the original document.
2. **Parent Chunking:** Divide the document into larger sections.
3. **Child Chunking:** Split parent sections into smaller chunks.
4. **Embedding Generation:** Convert child chunks into vectors.
5. **Storage:** Store child embeddings and their parent references.
6. **User Query:** The user submits a question.
7. **Child Retrieval:** Search the vector database for relevant child chunks.
8. **Parent Retrieval:** Use the child references to retrieve their parent sections.
9. **Context Preparation:** Pass the selected parent sections or relevant portions to the LLM.
10. **Answer Generation:** The LLM generates an answer using the retrieved context.

## 5. Example of Parent-Child Retrieval

Suppose a knowledge base contains three parent sections.

```text
Parent 1: Machine Learning
Parent 2: Deep Learning
Parent 3: Natural Language Processing
```

Each parent contains smaller child chunks.

```text
Machine Learning
    |
    |-- Child 1: Definition of machine learning
    |-- Child 2: Types of machine learning
    |-- Child 3: Supervised learning

Deep Learning
    |
    |-- Child 4: Neural networks
    |-- Child 5: CNN architecture
    |-- Child 6: RNN architecture

Natural Language Processing
    |
    |-- Child 7: Text preprocessing
    |-- Child 8: Tokenization
    |-- Child 9: Text embeddings
```

User question:

```text
What are the different types of machine learning?
```

The retrieval system searches the child chunks and may find:

```text
Child 2: Types of machine learning
```

The system then uses the child-to-parent reference to retrieve:

```text
Parent 1: Machine Learning
```

The larger section provides additional context for answering the question.

## 6. How Is Parent-Child Mapping Stored?

A common approach is to store child chunks in a vector database and maintain the parent documents in a separate document store or database.

Each child chunk contains metadata that identifies its parent.

Example:

```python
parent_document = {
    "parent_id": "parent_001",
    "content": """
    Machine Learning

    Machine learning is a branch of artificial intelligence.
    It includes supervised, unsupervised, and reinforcement learning.
    """
}

child_document = {
    "child_id": "child_001",
    "parent_id": "parent_001",
    "content": "Machine learning is a branch of artificial intelligence."
}
```

The `parent_id` connects the child chunk to its parent document.

When a child is retrieved, the system can use its `parent_id` to find the corresponding parent.

## 7. Simple Python Example

The following example demonstrates the basic parent-child relationship using Python dictionaries.

It does not require a vector database or an embedding model.

```python
# Store parent documents
parent_store = {
    "parent_001": {
        "title": "Machine Learning",
        "content": """
        Machine learning is a branch of artificial intelligence.

        Its main types include supervised learning,
        unsupervised learning, and reinforcement learning.

        Supervised learning uses labeled training data.
        """
    }
}

# Store child chunks with parent references
child_chunks = [
    {
        "child_id": "child_001",
        "parent_id": "parent_001",
        "content": "Machine learning is a branch of artificial intelligence."
    },
    {
        "child_id": "child_002",
        "parent_id": "parent_001",
        "content": "The main types are supervised, unsupervised, and reinforcement learning."
    },
    {
        "child_id": "child_003",
        "parent_id": "parent_001",
        "content": "Supervised learning uses labeled training data."
    }
]

# Simulated retrieved child
retrieved_child = child_chunks[2]

print("Retrieved Child:")
print(retrieved_child["content"])

# Find the corresponding parent
parent_id = retrieved_child["parent_id"]

retrieved_parent = parent_store[parent_id]

print("\nRetrieved Parent:")
print(retrieved_parent["title"])
print(retrieved_parent["content"])
```

### Output

```text
Retrieved Child:
Supervised learning uses labeled training data.

Retrieved Parent:
Machine Learning

Machine learning is a branch of artificial intelligence.

Its main types include supervised learning,
unsupervised learning, and reinforcement learning.

Supervised learning uses labeled training data.
```

### How the code works

1. Creates a parent document.
2. Divides its information into smaller child chunks.
3. Assigns each child a `parent_id`.
4. Simulates retrieving one child chunk.
5. Uses the parent ID to find the original parent.
6. Returns the larger section for additional context.

**Important:** This is a simplified demonstration of parent-child mapping. A production RAG system would use an embedding model and a retrieval mechanism to identify the relevant child chunks.

## 8. Parent-Child Retrieval vs Fixed-Size Chunking

| Feature | Fixed-Size Chunking | Parent-Child Retrieval |
|---|---|---|
| Chunk structure | Usually same-sized chunks | Smaller child chunks linked to larger parents |
| Retrieval | Searches individual chunks | Searches child chunks |
| Context | May be limited | Can retrieve larger parent sections |
| Storage | Relatively simple | Requires parent-child mapping |
| Complexity | Lower | Higher |

## 9. Parent-Child Retrieval vs Recursive Chunking

These techniques solve different problems.

**Recursive chunking** divides documents using a hierarchy of separators, such as headings, paragraphs, and sentences.

**Parent-child retrieval** creates a relationship between smaller searchable chunks and larger parent sections.

They can also be used together.

For example, recursive chunking can create parent sections, which are then divided into smaller child chunks.

## 10. Benefits of Parent-Child Retrieval

1. **Better Context Preservation:** Larger parent sections provide surrounding information.
2. **Precise Retrieval:** Smaller child chunks allow focused searches.
3. **Flexible Context:** The system can retrieve broader sections when needed.
4. **Improved Question Answering:** Additional context can help answer complex questions.
5. **Structured Documents:** Works well with documents organized into headings and sections.

## 11. Limitations of Parent-Child Retrieval

- **Additional Storage:** Parent and child information must be maintained.
- **More Complex Implementation:** Requires parent-child mapping.
- **Larger Context:** Returning complete parent sections may consume more tokens.
- **Duplicate Parents:** Multiple retrieved children may point to the same parent.
- **Context Selection:** Large parent sections may still contain irrelevant information.

## 12. Best Practices

- Choose parent and child chunk sizes based on document structure.
- Preserve document IDs and parent references.
- Use child chunks for focused retrieval.
- Retrieve only the necessary parent sections.
- Remove duplicate parent documents.
- Avoid passing unnecessarily large sections to the LLM.
- Use metadata to track document relationships.
- Evaluate retrieval quality and answer relevance.

## 13. Real-World Applications

Parent-child retrieval is useful in:

- PDF question-answering systems.
- Enterprise knowledge assistants.
- Legal document analysis.
- Medical research document search.
- Technical documentation assistants.
- Research paper retrieval.
- Multi-document RAG applications.

It is especially useful when documents contain detailed sections that need to be searched precisely while retaining their broader context.

## 14. Interview Questions

**Q1. What is parent-child retrieval in RAG?**

Parent-child retrieval is a technique that searches smaller child chunks while maintaining references to larger parent sections for additional context.

**Q2. Why is parent-child retrieval useful?**

It balances precise retrieval with broader context, helping the LLM understand the retrieved information.

**Q3. What is a parent chunk?**

A parent chunk is a larger document section containing broader information and context.

**Q4. What is a child chunk?**

A child chunk is a smaller portion of a parent document that can be independently indexed and retrieved.

**Q5. How are parent and child chunks connected?**

They are connected using identifiers such as `parent_id`, which allow the system to find the original parent section after retrieving a child.

**Q6. Where are child embeddings stored?**

They are commonly stored in a vector database, while parent documents can be stored in a document store or another database.

**Q7. What is the main advantage of parent-child retrieval?**

It enables focused searching using small chunks while allowing the system to retrieve larger sections for context.

**Q8. What is the main limitation of parent-child retrieval?**

It requires additional storage and mapping logic, and retrieving large parent sections can increase context size.

## 15. Key Takeaways

- Parent-child retrieval is an advanced RAG technique.
- Parent chunks contain broader document information.
- Child chunks contain smaller, focused information.
- Child chunks are commonly used for vector search.
- Parent IDs connect child chunks to their original sections.
- Retrieving parent sections can provide additional context.
- The technique balances retrieval precision and context completeness.

**Remember:** Search small, understand big. Parent-child retrieval uses small chunks to find relevant information and larger sections to provide context.
