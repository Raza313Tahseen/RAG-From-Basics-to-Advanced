# Metadata and Filtering in RAG

## 1. What Is Metadata?

Metadata is additional information that describes a document or a text chunk.

In a RAG system, documents are usually divided into smaller chunks. Each chunk can have metadata that helps the system identify, organize, and retrieve relevant information.

For example, consider a document about Python programming.

**Document content:**

```text
Python is a popular programming language used for
web development, automation, and data science.
```

**Associated metadata:**

```python
metadata = {
    "source": "python_guide.pdf",
    "page": 5,
    "category": "programming",
    "language": "English"
}
```

Here:
- `source` identifies the original document.
- `page` identifies the page number.
- `category` describes the document topic.
- `language` identifies the content language.

Metadata describes the content; it is not necessarily part of the text used to generate embeddings.

## 2. Why Is Metadata Important in RAG?

Metadata helps a RAG system retrieve more relevant information.

Without metadata, a system may search through every stored chunk, even when the user is interested in a particular document or category.

With metadata filtering, the system can narrow the search to relevant documents before performing similarity search.

### Example

Suppose a knowledge base contains:

- Python documentation
- Java documentation
- SQL documentation
- Machine learning documentation

User asks:

"What are Python functions?"

The system can first filter documents where:

```python
category = "Python"
```

Then it performs semantic search within the filtered results.

This reduces irrelevant results and can improve retrieval quality.

## 3. Common Metadata Fields

Some commonly used metadata fields in RAG systems include:

| Metadata Field | Description |
|---|---|
| `source` | Original document name or URL |
| `document_id` | Unique document identifier |
| `page` | Page number |
| `section` | Document section |
| `category` | Document category |
| `author` | Document author |
| `created_at` | Document creation date |
| `language` | Document language |
| `access_level` | Access permission information |

Example:

```python
metadata = {
    "document_id": "DOC001",
    "source": "machine_learning.pdf",
    "page": 10,
    "section": "Supervised Learning",
    "category": "Machine Learning",
    "language": "English"
}
```

The metadata fields depend on the type of application and documents being processed.

## 4. How Metadata Works in a RAG Pipeline

Metadata is generally collected during document loading and preserved throughout the indexing process.

A typical workflow looks like this:

```text
Document
   |
   v
Document Loading
   |
   v
Text Extraction
   |
   v
Text Chunking
   |
   v
Metadata Assignment
   |
   v
Embedding Generation
   |
   v
Vector Database
   |
   v
Metadata Filtering
   |
   v
Similarity Search
   |
   v
Retrieved Chunks
```

Each chunk can contain:

- Text content
- Embedding vector
- Metadata

For example:

```python
chunk = {
    "text": "Python supports object-oriented programming.",
    "metadata": {
        "source": "python_guide.pdf",
        "page": 8,
        "category": "Python"
    }
}
```

When the chunk is stored in a vector database, its metadata is stored alongside its vector representation.

## 5. What Is Metadata Filtering?

Metadata filtering means selecting documents or chunks based on their metadata before or during retrieval.

Instead of searching through the entire vector database, the system searches within records that match specific conditions.

### Example

Imagine a vector database contains 1,000 chunks:

- 300 Python chunks
- 250 Java chunks
- 200 SQL chunks
- 250 Machine Learning chunks

If the user asks a Python-related question, the system can filter the database to retrieve only Python chunks.

```python
filter = {
    "category": "Python"
}
```

The vector search then operates on the matching records.

**Important:** Metadata filtering and semantic search perform different jobs:

- Metadata filtering selects eligible records.
- Semantic search ranks those records based on meaning.

They work together in a RAG retrieval pipeline.

## 6. Types of Metadata Filters

### A. Exact Match Filtering

Finds records where a metadata field exactly matches a value.

Example:

```python
filter = {
    "category": "Python"
}
```

This selects records belonging to the Python category.

### B. Range Filtering

Finds records where a numeric or date value falls within a specified range.

Example:

```python
filter = {
    "page": {
        "$gte": 5,
        "$lte": 15
    }
}
```

This represents a page range from 5 to 15 in databases that support these operators.

### C. Boolean Filtering

Uses true or false values to select records.

Example:

```python
filter = {
    "is_public": True
}
```

This selects records marked as public.

### D. Multiple Conditions

Combines multiple metadata conditions.

Example:

```python
filter = {
    "category": "Python",
    "language": "English"
}
```

This selects records matching both conditions in systems that interpret dictionary filters as AND conditions.

Filter syntax varies between vector databases.

## 7. Pre-Filtering and Post-Filtering

There are two common approaches to applying filters during retrieval.

### Pre-Filtering

Pre-filtering applies metadata conditions before vector similarity search.

```text
Query
  |
  v
Metadata Filter
  |
  v
Similarity Search
  |
  v
Retrieved Results
```

Example:

Search only documents belonging to the Python category, then rank them by semantic similarity.

**Advantages:**
- Restricts the search space.
- Helps avoid irrelevant documents.
- Can improve retrieval efficiency.

### Post-Filtering

Post-filtering applies metadata conditions after an initial similarity search.

```text
Query
  |
  v
Similarity Search
  |
  v
Metadata Filter
  |
  v
Final Results
```

Example:

First retrieve the most similar chunks, then remove chunks that do not belong to the Python category.

**Limitation:**

If many initial results are removed, the final result set may contain fewer relevant chunks than expected.

The exact behavior and availability of these approaches depend on the vector database.

## 8. Metadata Filtering with ChromaDB

ChromaDB supports metadata filtering through the `where` parameter.

First, install ChromaDB:

```bash
pip install chromadb
```

### Step 1: Create a Collection

```python
import chromadb

client = chromadb.Client()

collection = client.create_collection(
    name="rag_documents"
)
```

### Step 2: Add Documents with Metadata

```python
collection.add(
    ids=["1", "2", "3"],
    documents=[
        "Python is used for data science.",
        "Java is used for enterprise applications.",
        "Python supports machine learning."
    ],
    metadatas=[
        {
            "category": "Python",
            "source": "python.pdf"
        },
        {
            "category": "Java",
            "source": "java.pdf"
        },
        {
            "category": "Python",
            "source": "ml_python.pdf"
        }
    ]
)
```

ChromaDB generates embeddings automatically when a collection has a default embedding function configured.

### Step 3: Search with a Metadata Filter

```python
results = collection.query(
    query_texts=["Python programming"],
    n_results=5,
    where={
        "category": "Python"
    }
)

print(results)
```

The query searches within records matching the Python category.

### Step 4: Filter by Multiple Conditions

```python
results = collection.query(
    query_texts=["Python programming"],
    n_results=5,
    where={
        "$and": [
            {"category": "Python"},
            {"source": "python.pdf"}
        ]
    }
)
```

This example selects records matching both conditions.

## 9. Metadata Filtering in Real-World RAG Applications

Metadata filtering is useful in many applications.

### A. Document Question Answering

A user uploads multiple PDF files and asks a question about one particular document.

The system filters chunks using the document ID or source.

### B. Company Knowledge Assistant

A company stores documents from different departments.

Metadata can identify:

- Department
- Document type
- Access permissions
- Document owner

The system can retrieve information relevant to the user's authorized department.

### C. Customer Support Assistant

A support system contains documentation for different products.

Metadata can filter information by:

- Product name
- Product version
- Support category
- Region

### D. Research Paper Assistant

A research assistant stores academic papers.

Metadata can include:

- Author
- Publication year
- Research topic
- Journal name

A user can search for research papers from a particular year or topic.

## 10. Metadata Filtering Best Practices

Follow these practices when designing metadata for a RAG system:

1. **Use meaningful field names:** Choose clear names such as `document_id`, `source`, and `category`.

2. **Keep metadata consistent:** Use the same field names and data types across documents.

3. **Preserve metadata:** Make sure document information is not lost during text chunking.

4. **Avoid unnecessary fields:** Store metadata that supports retrieval, organization, or application requirements.

5. **Use unique document IDs:** Make it easier to identify and manage individual documents.

6. **Validate metadata:** Check values and data types before inserting records into the vector database.

7. **Enforce access control securely:** Apply authorization filters on the server using trusted user permissions. Never rely on a user-provided filter alone to protect private documents.

8. **Choose appropriate filters:** Use metadata filters that genuinely narrow the search scope.

## 11. Common Challenges

### Missing Metadata

Some documents may not contain useful information such as author, date, or category.

**Solution:** Assign available metadata during document processing and use sensible defaults where appropriate.

### Inconsistent Metadata

Different documents may use different names for the same category.

For example:

```text
Python
python
PYTHON
```

**Solution:** Normalize metadata values before storing them.

### Metadata Loss During Chunking

When a document is divided into chunks, its original metadata may not be copied to every chunk.

**Solution:** Preserve the document metadata and add chunk-specific information when creating each chunk.

### Too Many Filters

Applying too many restrictive conditions can remove useful documents.

**Solution:** Use only necessary filters and evaluate retrieval results.

## 12. Metadata vs Embeddings

Metadata and embeddings serve different purposes in a RAG system.

| Metadata | Embeddings |
|---|---|
| Describes a document or chunk | Represents semantic meaning |
| Contains fields and values | Contains numerical vectors |
| Supports filtering | Supports similarity search |
| Identifies source, page, category, etc. | Helps find semantically related content |
| Usually human-readable | Usually numerical |

Both are important for effective document retrieval.

## 13. Key Takeaways

- Metadata is additional information associated with documents and chunks.
- It helps organize and identify stored information.
- Metadata filtering narrows the search to records matching specific conditions.
- Semantic search finds relevant content based on meaning.
- Pre-filtering applies filters before similarity search.
- Post-filtering applies filters after similarity search.
- ChromaDB supports metadata filtering through the `where` parameter.
- Metadata should be preserved during document processing and chunking.
- Access-control filtering must be enforced securely on the server.

## 14. Interview Questions

**Q1. What is metadata in RAG?**

Metadata is additional information associated with documents or chunks, such as source, page number, category, and document ID.

**Q2. Why is metadata important in RAG?**

It helps organize documents and filter irrelevant chunks before retrieval.

**Q3. What is metadata filtering?**

It is the process of selecting documents or chunks based on metadata conditions.

**Q4. What is the difference between metadata filtering and semantic search?**

Metadata filtering selects records using predefined conditions, while semantic search finds records based on the meaning of a query.

**Q5. What is pre-filtering?**

Pre-filtering applies metadata conditions before similarity search.

**Q6. What is post-filtering?**

Post-filtering applies metadata conditions after similarity search.

**Q7. Can metadata improve RAG retrieval?**

Yes. It can narrow the search space and help the system retrieve more relevant information.

**Q8. How does ChromaDB support metadata filtering?**

ChromaDB supports metadata filtering through the `where` parameter in collection queries.

**Q9. Should metadata be preserved during chunking?**

Yes. Each chunk should retain the relevant document metadata so the system can identify its original source.

**Q10. Can metadata filtering replace semantic search?**

No. Metadata filtering selects eligible records, while semantic search ranks them by relevance. They are complementary techniques.

---

**Next Topic:** Vector Databases

**Next File:** `what-are-vector-databases.md`
