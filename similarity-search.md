# Similarity Search

## 1. What Is Similarity Search?

Similarity Search is a technique used to find the most relevant data by comparing how similar two items are.

In RAG (Retrieval-Augmented Generation), similarity search helps retrieve document chunks that are semantically related to a user's question.

Instead of searching only for exact keywords, it compares vector embeddings to understand the meaning of the query and documents.

**Example:**

Suppose a user asks:

"What are the symptoms of diabetes?"

A similarity search system may retrieve documents containing:

- Common signs of high blood sugar
- Early warning signs of diabetes
- Frequent urination and increased thirst

Even if the documents do not contain the exact words used in the question, they may still be relevant.

---

## 2. Why Is Similarity Search Important in RAG?

A RAG system needs to retrieve relevant information before generating an answer.

Similarity search helps it:

- Find relevant document chunks.
- Understand semantic relationships.
- Retrieve information even when different words are used.
- Reduce irrelevant context sent to the LLM.
- Improve the relevance of generated answers.

Without an effective retrieval process, an LLM may receive unrelated information and produce poor answers.

---

## 3. How Similarity Search Works

Similarity search uses vector embeddings to compare a query with stored document embeddings.

The basic workflow is:

1. Convert documents into smaller chunks.
2. Generate an embedding for each chunk.
3. Store the embeddings in a vector database.
4. Convert the user's query into an embedding.
5. Compare the query embedding with stored embeddings.
6. Retrieve the most similar chunks.
7. Send the retrieved chunks to the LLM.

### Example

Imagine a vector database contains three document chunks:

| Document | Content |
|---|---|
| Chunk 1 | Python is a programming language. |
| Chunk 2 | Machine learning uses data to train models. |
| Chunk 3 | Neural networks are used in deep learning. |

User query:

"What is machine learning?"

The system converts the query into an embedding and compares it with all three document embeddings.

Chunk 2 should be highly relevant because it discusses machine learning.

---

## 4. Query Embeddings and Document Embeddings

Similarity search works by comparing two types of embeddings.

### Document Embeddings

Document embeddings are numerical representations of document chunks.

They are generated during the indexing process and stored in a vector database.

### Query Embeddings

A query embedding is the numerical representation of the user's question.

It is generated when the user submits a query.

### Important Point

The query and document embeddings must be compatible.

Ideally, they should use the same embedding model and configuration, or a model specifically designed to produce compatible query and document vectors.

---

## 5. What Is Top-K Retrieval?

Top-K retrieval means selecting the K most similar results from a collection of stored vectors.

Here, K represents the number of results to retrieve.

For example:

- Top 1 retrieves the most similar result.
- Top 3 retrieves the three most similar results.
- Top 5 retrieves the five most similar results.
- Top 10 retrieves the ten most similar results.

### Example

Suppose a user asks:

"What is deep learning?"

The search system returns:

| Rank | Document | Similarity Score |
|---|---|---|
| 1 | Introduction to deep learning | 0.94 |
| 2 | Neural network fundamentals | 0.89 |
| 3 | Machine learning overview | 0.82 |

If K = 3, the system retrieves all three results.

**Note:** The best K value depends on the application. Retrieving too few chunks may miss useful information, while retrieving too many may introduce irrelevant context.

---

## 6. Similarity Metrics

Similarity metrics measure how close or related two vectors are.

Common metrics include:

1. Cosine Similarity
2. Dot Product
3. Euclidean Distance

### 6.1 Cosine Similarity

Cosine similarity measures the angle between two vectors.

Its value typically ranges from -1 to 1.

- 1 means the vectors point in the same direction.
- 0 means the vectors are perpendicular.
- -1 means the vectors point in opposite directions.

For many text embedding models, higher cosine similarity indicates greater semantic similarity.

Formula:

```text
Cosine Similarity = (A · B) / (||A|| × ||B||)
```

It is commonly used in semantic search.

Learn more in: `cosine-similarity.md`

### 6.2 Dot Product

Dot product measures the product of corresponding vector values and sums the results.

Formula:

```text
A · B = A1B1 + A2B2 + ... + AnBn
```

It is often used in vector search systems.

When vectors are normalized to unit length, dot product and cosine similarity produce the same ranking.

### 6.3 Euclidean Distance

Euclidean distance measures the straight-line distance between two vectors.

Formula:

```text
Distance = sqrt(
    (A1 - B1)^2 +
    (A2 - B2)^2 +
    ...
    (An - Bn)^2
)
```

A smaller distance indicates that the vectors are closer together.

Unlike similarity scores, lower Euclidean distance generally means a closer match.

---

## 7. Exact Search vs Approximate Search

Vector databases use different techniques to find similar vectors.

### Exact Nearest Neighbor Search

Exact search compares the query vector against every stored vector.

Advantages:

- Finds the true nearest neighbors.
- Provides accurate results.
- Useful for smaller datasets.

Disadvantages:

- Can become slow with very large datasets.
- Requires more computation as the dataset grows.

### Approximate Nearest Neighbor (ANN) Search

ANN search uses indexing and optimized algorithms to find likely nearest neighbors without comparing every vector.

Advantages:

- Faster retrieval for large datasets.
- More scalable.
- Reduces search computation.

Disadvantages:

- May not always find the exact nearest neighbors.
- Requires tuning for the balance between speed and accuracy.

### Common ANN Indexing Methods

**HNSW (Hierarchical Navigable Small World)**

- Uses a graph-based structure.
- Helps find nearby vectors efficiently.
- Commonly used for high-dimensional vector search.

**IVF (Inverted File Index)**

- Divides vectors into clusters.
- Searches selected clusters instead of the entire dataset.
- Can improve retrieval speed for large collections.

---

## 8. Simple Similarity Search Using Python

We can understand similarity search using NumPy.

The following example compares a query vector with three document vectors using cosine similarity.

### Install NumPy

```bash
pip install numpy
```

### Python Code

```python
import numpy as np

# Document embeddings
documents = np.array([
    [1, 0, 1],
    [0, 1, 0],
    [1, 1, 0]
])

# Query embedding
query = np.array([1, 0, 0])

# Calculate cosine similarity
def cosine_similarity(a, b):
    return np.dot(a, b) / (
        np.linalg.norm(a) * np.linalg.norm(b)
    )

# Compare query with every document
scores = []

for index, document in enumerate(documents):
    score = cosine_similarity(query, document)
    scores.append((index, score))

# Sort by highest similarity
scores.sort(key=lambda x: x[1], reverse=True)

# Retrieve top 2 results
top_k = 2

for index, score in scores[:top_k]:
    print(f"Document {index + 1}: Score = {score:.4f}")
```

### Expected Output

```text
Document 1: Score = 0.7071
Document 3: Score = 0.7071
```

### Explanation

1. We create three document vectors.
2. We create one query vector.
3. We calculate cosine similarity between the query and each document.
4. We sort the results by similarity score.
5. We retrieve the two highest-scoring results.

This is a simplified example. Real RAG applications generate embeddings from text using an embedding model.

---

## 9. Similarity Search with a Vector Database

In practical RAG applications, we usually do not calculate every similarity score manually.

Vector databases provide search functionality.

Common options include:

- **ChromaDB:** A vector database commonly used for local and application-level RAG projects.
- **FAISS:** A library for efficient similarity search over dense vectors.
- **Pinecone:** A managed vector database for storing and searching embeddings.

### Example: ChromaDB

```bash
pip install chromadb
```

```python
import chromadb

# Create a ChromaDB client
client = chromadb.Client()

# Create a collection
collection = client.create_collection(
    name="documents"
)

# Add documents
collection.add(
    ids=["1", "2", "3"],
    documents=[
        "Python is a programming language.",
        "Machine learning uses data to train models.",
        "Deep learning uses neural networks."
    ]
)

# Search documents
results = collection.query(
    query_texts=["What is machine learning?"],
    n_results=2
)

print(results["documents"])
```

ChromaDB can generate embeddings automatically when its default embedding function is used. You can also configure your own embedding function.

---

## 10. Similarity Search in a RAG Pipeline

Similarity search is part of the retrieval stage in RAG.

The overall process looks like this:

```text
        User Question
              |
              v
      Generate Query Embedding
              |
              v
       Similarity Search
              |
              v
       Retrieve Top-K Chunks
              |
              v
        Relevant Context
              |
              v
          LLM Model
              |
              v
        Generated Answer
```

The LLM uses the retrieved context to generate an answer related to the user's question.

---

## 11. Similarity Search vs Keyword Search

| Feature | Keyword Search | Similarity Search |
|---|---|---|
| Main approach | Matches words | Compares vectors |
| Semantic understanding | Limited | Better semantic matching |
| Exact word matching | Strong | Not required |
| Synonyms | May miss matches | Can identify related meanings |
| Typical technology | BM25, Elasticsearch | FAISS, ChromaDB, Pinecone |

### Example

User query:

"How can I create a website?"

A keyword search may prioritize documents containing the exact word "create".

Similarity search may also retrieve:

- Website development guide
- Building a web application
- Introduction to frontend development

Both approaches have advantages. Hybrid search combines keyword and vector search to improve retrieval.

Learn more in: `hybrid-search.md`

---

## 12. Challenges in Similarity Search

### 1. Poor Embeddings

If the embedding model does not represent the meaning correctly, retrieval quality can decrease.

### 2. Incorrect Chunking

Very large or very small chunks can affect retrieval relevance.

### 3. Wrong Top-K Value

Retrieving too many or too few chunks can reduce answer quality.

### 4. Similarity Threshold

A threshold can filter out results with low similarity scores.

However, thresholds must be selected carefully because score distributions vary between embedding models and datasets.

### 5. Large Datasets

Searching millions of vectors can require optimized indexes and infrastructure.

### 6. Embedding Model Mismatch

Query and document embeddings must have compatible dimensions and representations. Switching embedding models may require re-embedding stored documents.

### 7. Irrelevant Retrieved Results

A vector can be mathematically close to the query while still being unhelpful for answering it.

Reranking can help improve the ordering of retrieved results.

---

## 13. Best Practices

- Choose an embedding model suitable for your data.
- Use the same compatible embedding configuration for queries and documents.
- Select an appropriate chunking strategy.
- Experiment with different Top-K values.
- Use metadata filters when appropriate.
- Consider hybrid search for keyword-sensitive applications.
- Use reranking when initial retrieval is not sufficiently relevant.
- Monitor retrieval speed and relevance.
- Evaluate retrieval quality using representative questions.

---

## 14. Interview Questions

**Q1. What is similarity search?**

Similarity search is a technique that finds the most relevant items by comparing their numerical vector representations.

**Q2. Why is similarity search used in RAG?**

It retrieves document chunks that are semantically related to a user's query and provides relevant context to the LLM.

**Q3. What are embeddings?**

Embeddings are numerical representations of text, images, or other data that capture useful features and relationships.

**Q4. What is Top-K retrieval?**

Top-K retrieval selects the K most relevant results from a search operation.

**Q5. What is cosine similarity?**

Cosine similarity measures the angle between two vectors to estimate how similar their directions are.

**Q6. What is the difference between similarity and distance?**

Similarity generally increases as items become more alike, while distance generally decreases as items become closer.

**Q7. What is ANN search?**

Approximate Nearest Neighbor search finds likely nearest vectors efficiently without checking every stored vector.

**Q8. What is HNSW?**

HNSW is a graph-based indexing algorithm used for efficient approximate nearest neighbor search.

**Q9. What is the difference between FAISS and ChromaDB?**

FAISS is a vector similarity search library, while ChromaDB provides a vector database with document and metadata management features.

**Q10. How can we improve similarity search results?**

We can improve retrieval through better embeddings, appropriate chunking, metadata filtering, hybrid search, reranking, and retrieval evaluation.

---

## 15. Key Takeaways

- Similarity search finds relevant information by comparing vectors.
- Embeddings represent queries and documents numerically.
- Top-K retrieval selects the most similar results.
- Cosine similarity, dot product, and Euclidean distance are common comparison methods.
- Exact search checks all vectors, while ANN search improves efficiency through approximation.
- Vector databases such as ChromaDB, FAISS, and Pinecone support similarity search.
- Similarity search is a core part of the RAG retrieval pipeline.

**Next Topic:** RAG Architecture

**Next File:** `rag-architecture.md`
