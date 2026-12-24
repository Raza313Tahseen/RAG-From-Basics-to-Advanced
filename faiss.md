# FAISS (Facebook AI Similarity Search)

## 1. What Is FAISS?

FAISS stands for **Facebook AI Similarity Search**.

It is an open-source library developed by Meta for efficient similarity search and clustering of dense vectors.

FAISS helps developers search through large collections of vector embeddings and find the vectors most similar to a given query.

It is commonly used in:

- Retrieval-Augmented Generation (RAG)
- Semantic search
- Recommendation systems
- Image similarity search
- Document retrieval
- Machine learning applications

GitHub: https://github.com/facebookresearch/faiss

Documentation: https://faiss.ai/

## 2. Why Do We Need FAISS?

In AI applications, embedding models convert text, images, and other data into numerical vectors.

For example:

```python
embedding = [0.12, 0.45, 0.78, 0.23]
```

Suppose we have 100,000 document embeddings.

When a user asks a question, we need to find the documents whose embeddings are most similar to the query embedding.

Comparing every vector manually can become computationally expensive.

FAISS provides efficient indexing and search methods to solve this problem.

**Example:**

User query:

"What is machine learning?"

FAISS searches through stored document vectors and identifies the closest matches.

This helps a RAG system retrieve relevant information.

## 3. How Does FAISS Work?

A basic FAISS workflow looks like this:

```text
       Documents
           |
           v
      Text Chunking
           |
           v
     Embedding Model
           |
           v
     Vector Embeddings
           |
           v
        FAISS Index
           |
           v
      Similarity Search
           |
           v
     Relevant Documents
```

### Step 1: Prepare Data

Collect documents and divide them into smaller chunks.

### Step 2: Generate Embeddings

Use an embedding model to convert each chunk into a numerical vector.

### Step 3: Create a FAISS Index

Create an index that stores and organizes the vectors.

### Step 4: Add Vectors

Insert the document embeddings into the index.

### Step 5: Search

Convert the user query into an embedding and search for similar vectors.

### Step 6: Retrieve Results

FAISS returns the closest vector IDs and their distances.

The application uses those IDs to retrieve the original document chunks.

## 4. Important FAISS Concepts

### A. Vector

A vector is an ordered collection of numerical values.

Example:

```python
vector = [0.12, 0.45, 0.78, 0.23]
```

Embedding models generate vectors representing the semantic meaning or features of data.

### B. Dimension

The dimension of a vector is the number of values it contains.

Example:

```python
vector = [0.12, 0.45, 0.78, 0.23]

dimension = len(vector)

print(dimension)
```

Output:

```text
4
```

The vector has four dimensions.

In real applications, embedding dimensions are usually much larger.

### C. Index

An index is a data structure used to organize vectors for efficient searching.

FAISS provides different index types depending on performance and accuracy requirements.

### D. Distance

Distance measures how close two vectors are.

FAISS supports different search metrics, including:

- L2 distance
- Inner product

### E. Nearest Neighbors

Nearest neighbors are the vectors closest to a given query vector according to the selected search metric.

FAISS finds these neighbors efficiently.

## 5. Installing FAISS

FAISS provides CPU and GPU packages.

For a typical Python learning project, install the CPU version:

```bash
pip install faiss-cpu
```

For applications requiring supported GPU acceleration, FAISS also provides GPU capabilities, but installation depends on the platform and compatible dependencies.

Import FAISS:

```python
import faiss

print("FAISS installed successfully!")
```

## 6. Understanding FAISS Index Types

FAISS provides multiple index types.

Different indexes offer different trade-offs between search speed, accuracy, and memory usage.

### A. IndexFlatL2

`IndexFlatL2` performs exhaustive search using squared Euclidean (L2) distance.

It compares the query against every stored vector.

Example:

```python
index = faiss.IndexFlatL2(384)
```

Advantages:

- Exact nearest-neighbor results.
- Simple to use.
- No training required.

Limitation:

- Search can become expensive for very large datasets.

### B. IndexFlatIP

`IndexFlatIP` performs exhaustive search using inner product.

Example:

```python
index = faiss.IndexFlatIP(384)
```

It can be used for cosine similarity when vectors are normalized before insertion and querying.

### C. IndexIVFFlat

IVF stands for Inverted File Index.

`IndexIVFFlat` divides vectors into groups called clusters.

During search, it examines selected clusters rather than the entire dataset.

Advantages:

- Faster search for large datasets.
- Allows control over the number of clusters searched.

Limitation:

- Requires training.
- Approximate search may miss some nearest neighbors.

### D. IndexHNSWFlat

HNSW stands for Hierarchical Navigable Small World.

It uses a graph-based structure to find nearest neighbors efficiently.

Advantages:

- Fast approximate search.
- Useful for large vector collections.

Limitation:

- Requires additional memory for the graph structure.
- Search results may not always be exact.

## 7. Creating a Basic FAISS Index

Let's create a simple index using Python.

### Step 1: Import Libraries

```python
import faiss
import numpy as np
```

### Step 2: Create Sample Vectors

```python
vectors = np.array([
    [0.1, 0.2, 0.3],
    [0.4, 0.5, 0.6],
    [0.7, 0.8, 0.9],
    [0.2, 0.3, 0.4]
], dtype="float32")
```

FAISS expects vectors in a compatible numerical format. Here, we use NumPy arrays with `float32` values.

### Step 3: Get Vector Dimensions

```python
dimension = vectors.shape[1]

print(dimension)
```

Output:

```text
3
```

### Step 4: Create the Index

```python
index = faiss.IndexFlatL2(dimension)
```

This creates an exact L2 search index.

### Step 5: Add Vectors

```python
index.add(vectors)
```

### Step 6: Check the Number of Vectors

```python
print(index.ntotal)
```

Output:

```text
4
```

Four vectors are stored in the index.

## 8. Performing Similarity Search

Now let's search for the nearest vectors.

Example:

```python
query = np.array([
    [0.1, 0.2, 0.3]
], dtype="float32")

distances, indices = index.search(
    query,
    k=2
)

print("Distances:", distances)
print("Indices:", indices)
```

Here:

- `query` is the vector we want to search for.
- `k=2` requests the two nearest vectors.
- `distances` contains the squared L2 distances.
- `indices` contains the positions of the nearest vectors in the index.

Since the query exactly matches the first stored vector, its distance should be zero.

**Important:** FAISS returns vector positions, not the original document text. Your application must maintain a mapping between vector IDs and document chunks.

## 9. Understanding Cosine Similarity with FAISS

Cosine similarity measures the angle-based similarity between two vectors.

FAISS supports inner-product search through `IndexFlatIP`.

To use inner product as cosine similarity, normalize both stored vectors and query vectors.

Example:

```python
import faiss
import numpy as np

vectors = np.array([
    [1.0, 2.0, 3.0],
    [2.0, 3.0, 4.0],
    [5.0, 6.0, 7.0]
], dtype="float32")

# Normalize stored vectors
faiss.normalize_L2(vectors)

# Create an inner-product index
index = faiss.IndexFlatIP(3)

# Add normalized vectors
index.add(vectors)

# Create a query vector
query = np.array([
    [1.0, 2.0, 3.0]
], dtype="float32")

# Normalize the query
faiss.normalize_L2(query)

# Search
scores, indices = index.search(query, k=2)

print("Similarity scores:", scores)
print("Indices:", indices)
```

For normalized vectors, the inner product equals cosine similarity.

Higher scores indicate greater similarity.

## 10. Mapping FAISS Results to Documents

FAISS stores vectors and returns their positions or IDs.

To retrieve original documents, we need to maintain a mapping.

Example:

```python
documents = [
    "Python is a programming language.",
    "Machine learning is a branch of AI.",
    "RAG combines retrieval with language models."
]
```

Suppose FAISS returns:

```python
indices = [[1, 2]]
```

We can retrieve the corresponding documents:

```python
for idx in indices[0]:
    print(documents[idx])
```

Output:

```text
Machine learning is a branch of AI.
RAG combines retrieval with language models.
```

For larger applications, use a persistent document store or a mapping between FAISS IDs and document records.

## 11. Building a Small Semantic Search Project

Let's build a basic semantic search system using FAISS and Sentence Transformers.

### Step 1: Install Dependencies

```bash
pip install faiss-cpu sentence-transformers numpy
```

### Step 2: Create a Python File

Create:

```text
faiss_search.py
```

### Step 3: Add the Code

```python
import faiss
import numpy as np

from sentence_transformers import SentenceTransformer

# Load embedding model
model = SentenceTransformer(
    "all-MiniLM-L6-v2"
)

# Sample documents
documents = [
    "Python is a popular programming language.",
    "Machine learning is a branch of artificial intelligence.",
    "RAG combines information retrieval with language models.",
    "Vector databases store and search embeddings.",
    "Deep learning uses neural networks."
]

# Generate document embeddings
embeddings = model.encode(
    documents,
    convert_to_numpy=True
).astype("float32")

# Get embedding dimensions
dimension = embeddings.shape[1]

# Create FAISS index
index = faiss.IndexFlatL2(dimension)

# Add embeddings
index.add(embeddings)

print("Documents indexed:", index.ntotal)

# Get user query
query = input("Enter your question: ")

# Generate query embedding
query_embedding = model.encode(
    [query],
    convert_to_numpy=True
).astype("float32")

# Search for nearest documents
distances, indices = index.search(
    query_embedding,
    k=3
)

# Display results
print("\nRelevant Documents:")

for idx, distance in zip(indices[0], distances[0]):
    if idx != -1:
        print(f"\nDocument: {documents[idx]}")
        print(f"Squared L2 Distance: {distance:.4f}")
```

### Step 4: Run the Program

```bash
python faiss_search.py
```

Example input:

```text
Enter your question: What is retrieval augmented generation?
```

The application returns the three closest documents based on vector distance.

The exact ranking depends on the embedding model and the selected distance metric.

## 12. Saving and Loading FAISS Indexes

FAISS supports saving indexes to disk.

This allows us to reuse an index without rebuilding it every time.

### Save an Index

```python
faiss.write_index(
    index,
    "documents.index"
)
```

### Load an Index

```python
loaded_index = faiss.read_index(
    "documents.index"
)
```

Now we can search using the loaded index:

```python
distances, indices = loaded_index.search(
    query_embedding,
    k=3
)
```

**Important:** Saving a FAISS index does not automatically save your original documents or document metadata. Store those separately and maintain a reliable mapping to the index IDs.

Only load FAISS index files from trusted sources.

## 13. FAISS in RAG Architecture

FAISS can act as the vector search component in a RAG application.

A typical workflow:

```text
             PDF Documents
                    |
                    v
              Document Loader
                    |
                    v
               Text Chunking
                    |
                    v
              Embedding Model
                    |
                    v
               FAISS Index
                    |
                    |
User Question       |
      |             |
      v             |
Embedding Model     |
      |             |
      v             v
             Vector Search
                    |
                    v
             Relevant Chunks
                    |
                    v
                   LLM
                    |
                    v
              Final Answer
```

FAISS retrieves the most similar vectors.

The application uses the returned IDs to find the original chunks.

The LLM then uses the retrieved context to generate an answer.

## 14. FAISS vs ChromaDB

| FAISS | ChromaDB |
|---|---|
| Vector similarity search library | Vector database |
| Focuses on indexing and searching vectors | Provides collections and record management |
| Requires separate document storage and mapping | Stores documents and metadata with embeddings |
| Provides multiple index types | Provides vector retrieval and filtering features |
| Useful for custom vector search systems | Convenient for many RAG prototypes |

Both can be used for RAG applications.

The right choice depends on storage, filtering, deployment, and search requirements.

## 15. Advantages of FAISS

1. **High Performance:** Supports efficient similarity search.
2. **Multiple Index Types:** Offers different approaches for vector indexing.
3. **CPU and GPU Support:** Supports CPU search and GPU acceleration in compatible environments.
4. **Scalability:** Provides techniques for working with large vector collections.
5. **Open Source:** Freely available under its license.
6. **Flexible Search:** Supports different distance and similarity metrics.

## 16. Limitations of FAISS

1. **Not a Complete Database:** FAISS primarily handles vector indexing and search.
2. **Metadata Management:** Document metadata and filtering usually require additional application logic.
3. **Document Storage:** Original text and document information need separate storage or mapping.
4. **Index Configuration:** Choosing the right index requires understanding performance trade-offs.
5. **Persistence:** Index files and associated document data must be managed separately.

## 17. Best Practices

1. Use `float32` vectors for standard FAISS workflows.
2. Ensure all vectors have the same dimension.
3. Use the same embedding model for stored documents and queries.
4. Normalize vectors when using inner product for cosine similarity.
5. Select an appropriate index based on dataset size and performance requirements.
6. Maintain a mapping between FAISS IDs and original documents.
7. Save indexes and document metadata separately.
8. Evaluate retrieval quality with realistic queries.
9. Rebuild or update indexes when embeddings change.
10. Secure index files and associated document storage.

## 18. Key Takeaways

- FAISS stands for Facebook AI Similarity Search.
- It is an open-source library developed by Meta.
- It supports efficient vector similarity search.
- FAISS indexes organize vectors for searching.
- `IndexFlatL2` performs exact search using squared L2 distance.
- `IndexFlatIP` performs search using inner product.
- IVF and HNSW support approximate nearest-neighbor search.
- FAISS returns vector IDs or positions, not original document text.
- Original documents and metadata need separate management.
- FAISS can be used as the vector search component in RAG applications.

## 19. Interview Questions

**Q1. What is FAISS?**

FAISS is an open-source library developed by Meta for efficient similarity search and clustering of dense vectors.

**Q2. What is the full form of FAISS?**

Facebook AI Similarity Search.

**Q3. Why is FAISS used in RAG?**

It searches document embeddings and helps retrieve relevant text chunks for an LLM.

**Q4. Is FAISS a vector database?**

FAISS is primarily a vector similarity search library. Unlike a full vector database, it does not provide complete document and metadata management by itself.

**Q5. What is an index in FAISS?**

An index is a data structure that stores and organizes vectors for efficient similarity search.

**Q6. What is IndexFlatL2?**

It performs exhaustive nearest-neighbor search using squared Euclidean distance.

**Q7. What is IndexFlatIP?**

It performs exhaustive search using inner product.

**Q8. How can FAISS perform cosine similarity search?**

Normalize both stored vectors and query vectors, then use an inner-product index.

**Q9. What is the difference between exact and approximate search?**

Exact search finds the true nearest neighbors, while approximate search prioritizes speed and may return slightly different results.

**Q10. Does FAISS store original documents?**

FAISS stores vectors in its indexes. Applications generally store original documents separately and map search results back to them.

**Q11. How can we save a FAISS index?**

Use `faiss.write_index()` to save an index and `faiss.read_index()` to load it.

**Q12. What is the difference between FAISS and ChromaDB?**

FAISS focuses on vector indexing and similarity search, while ChromaDB provides additional database features such as collections, document storage, and metadata management.

---

**Next Topic:** Pinecone

**Next File:** `pinecone.md`
