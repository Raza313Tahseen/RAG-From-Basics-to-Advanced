# RAG Retrieval Pipeline

## 1. What Is a RAG Retrieval Pipeline?

The RAG Retrieval Pipeline is the process of finding relevant information from indexed documents when a user submits a question.

It is one of the most important parts of a Retrieval-Augmented Generation (RAG) system.

The indexing pipeline prepares and stores documents, while the retrieval pipeline searches those documents and returns useful information to the LLM.

**In simple words:**

The retrieval pipeline finds the knowledge needed to answer a user's question.

### Example

Imagine a user uploads a PDF about Python and asks:

"What are the advantages of Python?"

The retrieval pipeline:

1. Receives the user's question.
2. Converts the question into an embedding.
3. Searches the vector database.
4. Finds relevant document chunks.
5. Selects the most useful results.
6. Sends the retrieved context to the LLM.

The LLM then uses that context to generate an answer.

---

## 2. Why Is the Retrieval Pipeline Important?

An LLM cannot automatically access every document stored in an application's knowledge base.

The retrieval pipeline connects the user's question with relevant external information.

It helps:

- Find relevant document chunks.
- Retrieve information from large knowledge bases.
- Provide context to an LLM.
- Reduce irrelevant information in prompts.
- Support question answering over private documents.
- Improve the relevance of generated responses.

A poor retrieval pipeline can return unrelated information, which may lead to incorrect answers.

---

## 3. Steps in the RAG Retrieval Pipeline

A basic retrieval pipeline contains these steps:

1. User Query
2. Query Processing
3. Query Embedding
4. Similarity Search
5. Metadata Filtering
6. Top-K Retrieval
7. Reranking (Optional)
8. Context Preparation
9. Send Context to LLM

### Complete Workflow

```text
           User Question
                 |
                 v
          Query Processing
                 |
                 v
          Query Embedding
                 |
                 v
          Similarity Search
                 |
                 v
          Metadata Filtering
                 |
                 v
           Top-K Retrieval
                 |
                 v
             Reranking
              (Optional)
                 |
                 v
          Context Preparation
                 |
                 v
              LLM Model
                 |
                 v
           Generated Answer
```

Let's understand each step.

---

## 4. Step 1: User Query

The retrieval process starts when a user submits a question.

Example:

```text
What is machine learning?
```

The system receives this question and prepares it for retrieval.

Other examples:

- How does deep learning work?
- What is the difference between Python and Java?
- Explain supervised learning.
- What are vector databases?

The query should be understood before searching the knowledge base.

---

## 5. Step 2: Query Processing

Query processing prepares the user's question for better retrieval.

Depending on the application, it may involve:

- Removing unnecessary whitespace.
- Detecting the query language.
- Correcting spelling mistakes.
- Identifying important keywords.
- Rewriting unclear questions.
- Expanding the query with related terms.

### Example

Original query:

```text
tell me abt ml
```

Processed query:

```text
What is machine learning?
```

Query processing can also include more advanced techniques such as query rewriting and query expansion.

**Important:** Query processing is not always necessary. Simple applications may send the original question directly to the embedding model.

---

## 6. Step 3: Query Embedding

After query processing, the system converts the question into a numerical vector.

This process is called query embedding.

The embedding model represents the meaning of the question in vector form.

### Example

Query:

```text
What is machine learning?
```

Simplified vector representation:

```python
[0.21, -0.45, 0.67, 0.12, ...]
```

The actual embedding may contain hundreds or thousands of dimensions, depending on the model.

### Python Example

Install Sentence Transformers:

```bash
pip install sentence-transformers
```

Generate a query embedding:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

query = "What is machine learning?"

query_embedding = model.encode(query)

print(query_embedding)
print("Vector dimensions:", len(query_embedding))
```

The resulting vector is used to search for similar document embeddings.

**Important:** The query embedding must be compatible with the document embeddings created during indexing.

---

## 7. Step 4: Similarity Search

Similarity search compares the query embedding with embeddings stored in the vector database.

It identifies document chunks that are semantically related to the user's question.

### Example

Suppose the vector database contains these documents:

| ID | Document |
|---|---|
| 1 | Python is a programming language. |
| 2 | Machine learning uses algorithms to learn from data. |
| 3 | Deep learning uses neural networks. |
| 4 | RAG combines retrieval with language generation. |

User query:

```text
What is machine learning?
```

The system searches the document embeddings and identifies relevant results.

Common similarity metrics include:

- Cosine similarity
- Dot product
- Euclidean distance

Learn more in:

- `similarity-search.md`
- `cosine-similarity.md`

---

## 8. Step 5: Metadata Filtering

Metadata filtering restricts search results based on document attributes.

Metadata may include:

- Document name
- Category
- Page number
- Date
- Author
- Document ID
- Access permissions

### Example

Suppose the database contains documents from different categories:

| Document | Category |
|---|---|
| Python Guide | Programming |
| ML Handbook | Machine Learning |
| Deep Learning Notes | Deep Learning |

A user asks:

"Find information about machine learning."

The system can apply a category filter to search only documents belonging to the Machine Learning category.

### Why Is Metadata Filtering Useful?

- Reduces irrelevant results.
- Supports category-based retrieval.
- Helps retrieve information from specific documents.
- Supports document-level access restrictions when properly enforced.

**Important:** Metadata filters must be applied according to the user's permissions. They should not be treated as a replacement for proper authorization checks.

Learn more in: `metadata-and-filtering.md`

---

## 9. Step 6: Top-K Retrieval

Top-K retrieval selects the K most relevant document chunks from the search results.

K represents the number of results returned.

### Example

If K = 3, the system retrieves the three highest-ranked results.

| Rank | Document | Similarity Score |
|---|---|---|
| 1 | Introduction to Machine Learning | 0.95 |
| 2 | Machine Learning Algorithms | 0.89 |
| 3 | Supervised Learning | 0.84 |

These three chunks are passed to the next stage.

### How Do We Choose K?

The best K value depends on:

- Document size
- Query complexity
- LLM context window
- Retrieval quality
- Application requirements

A small K may miss useful information.

A large K may introduce irrelevant context and increase prompt size.

---

## 10. Step 7: Reranking

Reranking is an optional step that improves the ordering of initially retrieved results.

The initial retriever may return several relevant-looking chunks, but some may not be useful for answering the exact question.

A reranker evaluates the query and retrieved chunks together and assigns a new relevance score.

### Example

Initial retrieval:

| Document | Initial Rank |
|---|---|
| Machine Learning Overview | 1 |
| Python Programming Guide | 2 |
| Supervised Learning | 3 |

After reranking:

| Document | New Rank |
|---|---|
| Supervised Learning | 1 |
| Machine Learning Overview | 2 |
| Python Programming Guide | 3 |

The reranker moves the most useful information to the top.

### Why Use Reranking?

- Improves relevance.
- Reduces weak retrieval results.
- Helps select better context.
- Can improve answer quality.

Reranking is particularly useful when the initial search retrieves a large candidate set.

Learn more in: `reranking.md`

---

## 11. Step 8: Context Preparation

After retrieval and optional reranking, the system prepares the final context for the LLM.

It combines the selected document chunks with the user's original question.

### Example

Retrieved context:

```text
Machine learning is a branch of artificial intelligence.
It uses algorithms to identify patterns in data.

Supervised learning uses labeled training data.
```

User question:

```text
What is machine learning?
```

Prepared prompt:

```text
You are a helpful AI assistant.

Answer the question using the provided context.
If the answer is not available in the context,
say that you do not have enough information.

Context:
Machine learning is a branch of artificial intelligence.
It uses algorithms to identify patterns in data.

Supervised learning uses labeled training data.

Question:
What is machine learning?

Answer:
```

The context provides the LLM with information retrieved from the knowledge base.

---

## 12. Step 9: Send Context to the LLM

The prepared prompt is sent to an LLM.

The LLM uses:

- The user's question
- Retrieved document chunks
- Prompt instructions

It generates a natural-language response.

Examples of LLM providers and models include:

- OpenAI GPT models
- Google Gemini
- Anthropic Claude
- Llama models
- Groq-hosted models

The model should be instructed to use the retrieved context and avoid making unsupported claims.

---

## 13. Step 10: Generated Answer

The final answer is returned to the user.

Example:

**User Question:**

"What is machine learning?"

**Retrieved Context:**

"Machine learning is a branch of artificial intelligence that uses algorithms to identify patterns in data."

**Generated Answer:**

"Machine learning is a branch of artificial intelligence that enables computers to learn patterns from data and make predictions or decisions without being explicitly programmed for every task."

A RAG application can also display the source document and page number used to generate the answer.

---

## 14. Complete Retrieval Pipeline Using Python

Let's build a simple retrieval pipeline using:

- Python
- Sentence Transformers
- ChromaDB

This example assumes that documents have already been indexed.

### Install Dependencies

```bash
pip install chromadb sentence-transformers
```

### Python Code

```python
import chromadb
from sentence_transformers import SentenceTransformer

# Step 1: Load embedding model
model = SentenceTransformer("all-MiniLM-L6-v2")

# Step 2: Create ChromaDB client
client = chromadb.Client()

# Step 3: Create collection
collection = client.create_collection(
    name="rag_retrieval"
)

# Step 4: Add sample documents
documents = [
    "Python is a popular programming language.",
    "Machine learning uses algorithms to learn from data.",
    "Deep learning uses neural networks.",
    "RAG combines information retrieval with text generation."
]

# Step 5: Generate document embeddings
document_embeddings = model.encode(documents).tolist()

# Step 6: Store documents
collection.add(
    ids=["1", "2", "3", "4"],
    documents=documents,
    embeddings=document_embeddings
)

# Step 7: Receive user query
query = "What is machine learning?"

# Step 8: Generate query embedding
query_embedding = model.encode(query).tolist()

# Step 9: Retrieve relevant documents
results = collection.query(
    query_embeddings=[query_embedding],
    n_results=2
)

# Step 10: Display retrieved context
print("Retrieved Documents:")

for document in results["documents"][0]:
    print("-", document)
```

### Expected Output

```text
Retrieved Documents:
- Machine learning uses algorithms to learn from data.
- [Another relevant document, depending on retrieval ranking]
```

The exact ranking depends on the embedding model and similarity search implementation.

**Note:** This example demonstrates retrieval only. It does not include reranking, metadata filtering, or LLM generation. It also uses an in-memory ChromaDB client for learning purposes.

---

## 15. Retrieval Pipeline vs Indexing Pipeline

Both pipelines are important, but they perform different tasks.

| Feature | Indexing Pipeline | Retrieval Pipeline |
|---|---|---|
| Purpose | Prepare documents | Find relevant information |
| Input | External documents | User question |
| Main process | Loading, parsing, chunking | Query embedding, search, ranking |
| Embeddings | Document embeddings | Query embedding |
| Storage | Adds information to vector database | Searches stored information |
| Output | Searchable document collection | Relevant document chunks |

**Simple explanation:**

- Indexing prepares the knowledge base.
- Retrieval searches the knowledge base.

---

## 16. Common Challenges in Retrieval

### 1. Irrelevant Results

The retriever may return chunks that are semantically similar but do not answer the question.

### 2. Poor Query Understanding

Unclear or incomplete questions can reduce retrieval quality.

### 3. Incorrect Top-K Value

Too few results may miss important context, while too many may introduce noise.

### 4. Missing Metadata

Without useful metadata, filtering and source tracking become difficult.

### 5. Embedding Mismatch

Incompatible query and document embeddings can cause incorrect retrieval.

### 6. Large Knowledge Bases

Large collections require efficient indexes and retrieval strategies.

### 7. Context Window Limitations

The retrieved chunks must fit within the LLM's available context window along with the prompt and other input.

### 8. Retrieval Latency

Searching large collections and reranking results can increase response time.

---

## 17. Best Practices

- Use an embedding model suitable for your documents.
- Keep query and document embeddings compatible.
- Write clear query-processing instructions.
- Select an appropriate Top-K value.
- Apply metadata filters where useful.
- Use reranking when initial retrieval quality is insufficient.
- Remove duplicate and irrelevant chunks.
- Keep retrieved context within the model's context limits.
- Preserve source information for citations.
- Evaluate retrieval quality using representative questions.
- Apply authorization checks before returning private documents.

---

## 18. Interview Questions

**Q1. What is a RAG retrieval pipeline?**

It is the process of searching indexed documents and retrieving relevant information based on a user's question.

**Q2. What is query embedding?**

Query embedding converts the user's question into a numerical vector that can be compared with stored document embeddings.

**Q3. What is similarity search?**

Similarity search compares vectors to identify document chunks that are semantically related to a query.

**Q4. What is Top-K retrieval?**

Top-K retrieval selects the K highest-ranked results from a search operation.

**Q5. What is metadata filtering?**

Metadata filtering restricts search results using document attributes such as category, source, date, or permissions.

**Q6. What is reranking?**

Reranking is the process of evaluating and reordering initially retrieved results based on their relevance to the query.

**Q7. Is reranking mandatory in RAG?**

No. Basic RAG can work without reranking, but it can improve retrieval quality in more advanced applications.

**Q8. What happens after retrieval?**

The selected document chunks are combined with the user's question and sent to an LLM for answer generation.

**Q9. What is the difference between a retriever and an LLM?**

A retriever finds relevant information from a knowledge base, while an LLM generates natural-language responses.

**Q10. How can retrieval quality be improved?**

It can be improved through better embeddings, query transformation, metadata filtering, hybrid search, reranking, and retrieval evaluation.

---

## 19. Key Takeaways

- The retrieval pipeline finds relevant information from indexed documents.
- It starts with the user's question.
- Query embedding converts the question into a vector.
- Similarity search identifies related document chunks.
- Metadata filtering can narrow the search.
- Top-K retrieval selects the most relevant results.
- Reranking can improve the order of retrieved chunks.
- Context preparation combines retrieved information with the question.
- The LLM uses this context to generate the final answer.
- Retrieval quality plays an important role in overall RAG performance.

**Next Topic:** Connecting an LLM with RAG

**Next File:** `connecting-llm-with-rag.md`
