# Semantic Search in AI

## 1. Introduction

**Semantic Search is a search technique that finds information based on meaning and context rather than relying only on exact keyword matches.**

Traditional search systems look for matching words or phrases.

Semantic search uses techniques such as text embeddings and similarity comparison to understand the relationship between a user's query and available information.

It helps users find relevant results even when they use different words to express the same idea.

### Example

User query:

```text
How can I purchase a laptop?
```

Stored document:

```text
Where can I buy a computer?
```

Although the words are different, their meanings are similar.

A semantic search system can identify this relationship and retrieve the relevant document.

## 2. Why Do We Need Semantic Search?

Traditional keyword search has limitations.

Consider this query:

```text
How can I fix my computer?
```

A document contains:

```text
Troubleshooting steps for a laptop.
```

A keyword-based system may not find the document because the words are different.

Semantic search can identify that:

- Computer and laptop are related.
- Fix and troubleshooting are related.

This helps retrieve relevant information based on meaning.

### Benefits of Semantic Search

- Understands the meaning of queries.
- Finds related information even without exact keyword matches.
- Improves document discovery.
- Supports natural-language questions.
- Helps build intelligent search applications.
- Improves information retrieval in RAG systems.

## 3. How Does Semantic Search Work?

Semantic search commonly uses embedding models to represent queries and documents as numerical vectors.

A simplified workflow:

1. Collect documents.
2. Extract and prepare the text.
3. Divide large documents into smaller chunks when appropriate.
4. Generate embeddings for document chunks.
5. Store the embeddings in a vector database or search index.
6. Receive a user's query.
7. Generate an embedding for the query.
8. Compare the query vector with stored vectors.
9. Retrieve the most relevant results.
10. Return the results to the user or an LLM.

### Semantic Search Architecture

```text
             Documents
                 |
                 v
          Text Processing
                 |
                 v
          Document Chunking
                 |
                 v
          Embedding Model
                 |
                 v
          Document Vectors
                 |
                 v
          Vector Database
                 |
                 |
User Query      |
    |           |
    v           |
Embedding Model |
    |           |
    v           |
 Query Vector   |
    |           |
    v           v
       Similarity Search
                 |
                 v
          Relevant Results
```

## 4. Role of Embeddings in Semantic Search

Embeddings are one of the most important components of semantic search.

An embedding model converts text into numerical vectors.

Example:

Sentence 1:

```text
I enjoy learning Python.
```

Sentence 2:

```text
I like studying programming.
```

Sentence 3:

```text
The weather is very cold.
```

The embedding model generates a vector for each sentence.

Illustrative vectors:

```python
embedding_1 = [0.2, 0.8, 0.5, 0.1]
embedding_2 = [0.3, 0.7, 0.6, 0.2]
embedding_3 = [0.9, 0.1, 0.2, 0.8]
```

The first two vectors may be more similar because their sentences discuss related topics.

These vectors are only illustrative examples, not actual model outputs.

## 5. Semantic Search vs Keyword Search

Both techniques help users find information, but they work differently.

| Keyword Search | Semantic Search |
|---|---|
| Matches words or phrases | Searches based on meaning |
| Relies heavily on exact terms | Uses vector representations |
| May miss related terms | Can identify related wording |
| Often uses inverted indexes | Often uses vector indexes |
| Useful for exact matches | Useful for conceptual searches |

### Example

User query:

```text
What is the cost of a vehicle?
```

Document:

```text
The price of the car is ₹8 lakh.
```

**Keyword search:** May not find the document if the query and document do not share the relevant search terms.

**Semantic search:** Can identify that cost and price are related, and vehicle and car are related.

The quality of retrieval depends on the search system, model, and data.

## 6. What Is Similarity Search?

Similarity search compares numerical vectors to find the closest or most related vectors.

Once text is converted into embeddings, a search system can compare the query vector with document vectors.

Common comparison methods include:

- Cosine similarity.
- Euclidean distance.
- Dot product.

For example, cosine similarity compares the angle between two vectors.

\[
\text{Cosine Similarity}(A,B)
=
\frac{A \cdot B}{\|A\|\|B\|}
\]

A higher cosine similarity generally indicates more similar vector directions.

We will explore this concept in detail in `cosine-similarity.md`.

## 7. What Is a Vector Database?

A vector database stores and retrieves numerical vector representations.

In semantic search, it stores document embeddings and associated information.

Examples of vector databases and vector search tools:

- ChromaDB
- FAISS
- Pinecone
- Weaviate
- Qdrant
- Milvus

### What Does a Vector Database Store?

A typical record may contain:

- Document or chunk ID.
- Embedding vector.
- Original text or a reference to it.
- Metadata such as source, title, and page number.

Example:

```python
{
    "id": "document_001",
    "text": "Python is a programming language.",
    "embedding": [0.21, 0.45, 0.78, 0.12],
    "metadata": {
        "source": "python-guide.pdf",
        "page": 1
    }
}
```

The vector values are illustrative.

## 8. Types of Semantic Search

### 8.1 Dense Retrieval

Dense retrieval uses embedding models to convert queries and documents into dense numerical vectors.

It retrieves information based on vector similarity.

This is commonly used in RAG systems.

### 8.2 Sparse Retrieval

Sparse retrieval represents text using sparse numerical features.

A common example is TF-IDF.

Sparse retrieval is often useful when exact terms and keywords are important.

### 8.3 Hybrid Search

Hybrid search combines dense retrieval and sparse retrieval.

It uses both:

- Semantic similarity.
- Keyword matching.

For example, a search system may combine vector search with BM25 keyword retrieval.

Hybrid search can improve results when both meaning and exact terminology matter.

## 9. Practical Python Example Using Sentence Transformers

Let's build a simple semantic search example using Python.

### Step 1: Install the Library

```bash
pip install sentence-transformers
```

### Step 2: Load an Embedding Model

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
```

### Step 3: Create Documents

```python
documents = [
    "Python is widely used for artificial intelligence.",
    "Machine learning helps computers learn from data.",
    "Football is a popular international sport.",
    "Deep learning is a part of machine learning.",
    "The weather is sunny today."
]
```

### Step 4: Generate Document Embeddings

```python
document_embeddings = model.encode(documents)
```

Each document is converted into a numerical vector.

### Step 5: Create a Search Query

```python
query = "Which programming language is useful for AI?"
```

### Step 6: Generate the Query Embedding

```python
query_embedding = model.encode(query)
```

### Step 7: Calculate Similarity

```python
from sentence_transformers.util import cos_sim

similarities = cos_sim(
    query_embedding,
    document_embeddings
)

print(similarities)
```

### Step 8: Retrieve the Most Relevant Document

```python
import torch

best_match_index = torch.argmax(similarities).item()

print("Query:", query)

print("Most relevant document:")
print(documents[best_match_index])
```

Possible result:

```text
Most relevant document:
Python is widely used for artificial intelligence.
```

The exact results depend on the embedding model and similarity scores.

This example compares vectors directly in memory. A production application may use a vector database or search index.

## 10. Semantic Search Using ChromaDB

ChromaDB is a vector database that can store embeddings and perform similarity searches.

### Step 1: Install ChromaDB

```bash
pip install chromadb
```

### Step 2: Create a Collection

```python
import chromadb

client = chromadb.Client()

collection = client.create_collection(
    name="semantic_search_demo"
)
```

### Step 3: Add Documents

```python
documents = [
    "Python is a popular programming language.",
    "Machine learning is a branch of artificial intelligence.",
    "Football is played by two teams.",
    "Deep learning uses neural networks."
]

collection.add(
    documents=documents,
    ids=["doc1", "doc2", "doc3", "doc4"]
)
```

ChromaDB can generate embeddings using its configured embedding function.

### Step 4: Search Documents

```python
results = collection.query(
    query_texts=["Tell me about AI and machine learning"],
    n_results=2
)

print(results["documents"])
```

The query returns documents that are most similar according to the configured embedding function and distance metric.

**Note:** For consistent results, configure and use an embedding function that is appropriate for your application.

## 11. Semantic Search in RAG

Semantic search is a key part of many Retrieval-Augmented Generation systems.

RAG uses semantic search to retrieve document chunks relevant to a user's question.

### RAG Workflow

1. Load documents.
2. Extract text.
3. Clean the text.
4. Divide documents into chunks.
5. Generate embeddings for each chunk.
6. Store vectors in a vector database.
7. Receive a user query.
8. Generate an embedding for the query.
9. Search for similar document vectors.
10. Retrieve relevant chunks.
11. Send retrieved context to an LLM.
12. Generate a response.

### Example

Stored document:

```text
Machine learning enables computers to learn patterns from data.
```

User query:

```text
How do computers learn using data?
```

The query embedding is compared with stored document embeddings.

The system retrieves the relevant document chunk and passes it to the LLM.

The LLM uses the retrieved information to generate an answer.

**Important:** Semantic search retrieves relevant information. The LLM generates the final response.

## 12. Challenges of Semantic Search

Semantic search is powerful, but it has some limitations.

### 1. Incorrect Retrieval

An embedding model may retrieve a related document that does not directly answer the question.

### 2. Domain-Specific Language

General-purpose embedding models may struggle with technical, medical, or legal terminology.

### 3. Similarity Is Not the Same as Relevance

Two sentences can have similar meanings but provide different answers to a user's question.

### 4. Data Quality

Poorly extracted or incomplete documents can reduce search quality.

### 5. Computational Requirements

Large document collections may require efficient vector indexing and search infrastructure.

### 6. Exact Keyword Matching

Semantic search may not always be ideal for exact product codes, names, IDs, or technical terms.

Combining semantic and keyword retrieval can help address some of these limitations.

## 13. Common Interview Questions

**Q1. What is semantic search?**

Semantic search retrieves information based on meaning and context rather than relying only on exact keyword matches.

**Q2. How does semantic search work?**

It converts queries and documents into embeddings and compares their vectors to find relevant information.

**Q3. What is the role of embeddings in semantic search?**

Embeddings represent text as numerical vectors that can be compared using similarity measures.

**Q4. What is the difference between semantic search and keyword search?**

Keyword search focuses on matching terms, while semantic search focuses on meaning and context.

**Q5. What is dense retrieval?**

Dense retrieval uses numerical embeddings to retrieve semantically related documents.

**Q6. What is sparse retrieval?**

Sparse retrieval uses sparse numerical representations, such as TF-IDF or BM25, to retrieve documents based on matching terms.

**Q7. What is hybrid search?**

Hybrid search combines dense vector retrieval and sparse keyword retrieval.

**Q8. What is the role of a vector database?**

A vector database stores embeddings and supports efficient similarity search.

**Q9. Why is semantic search important in RAG?**

It helps retrieve document chunks that are relevant to a user's question, even when the wording differs.

**Q10. Does semantic search generate answers?**

No. Semantic search retrieves relevant information. An LLM can use the retrieved information to generate answers.

## 14. Practice Exercises

Try these exercises:

1. Explain semantic search in your own words.
2. Compare semantic search with keyword search.
3. Generate embeddings for five documents.
4. Create a query embedding.
5. Calculate cosine similarity between query and document vectors.
6. Retrieve the top three relevant documents.
7. Build a simple semantic search application using Sentence Transformers.
8. Store embeddings in ChromaDB.
9. Experiment with different embedding models.
10. Explain how semantic search works inside a RAG pipeline.

## 15. Key Takeaways

- Semantic search finds information based on meaning and context.
- Embedding models convert text into numerical vectors.
- Similarity search compares query and document embeddings.
- Vector databases store and retrieve embeddings.
- Dense retrieval uses embeddings.
- Sparse retrieval uses keyword-based representations.
- Hybrid search combines dense and sparse retrieval.
- Semantic search is an important component of RAG applications.

## 16. Next Topic

Continue learning:

[Next: Cosine Similarity](cosine-similarity.md)
