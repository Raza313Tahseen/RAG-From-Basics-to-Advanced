# Reranking in RAG

## 1. What Is Reranking?

Reranking is a technique used in Retrieval-Augmented Generation (RAG) to improve the order of retrieved documents based on their relevance to the user's query.

A retrieval system may return several document chunks, but not all of them are equally useful.

Reranking evaluates the retrieved results again and moves the most relevant documents to the top.

**Simple definition:**

Reranking means evaluating and rearranging retrieved documents so that the most relevant results appear first.

## 2. Why Is Reranking Needed?

Imagine a user asks:

```text
How does RAG retrieve information from a vector database?
```

The retrieval system returns these documents:

| Document | Content | Initial Rank |
|---|---|---:|
| A | Introduction to artificial intelligence | 1 |
| B | How vector databases store embeddings | 2 |
| C | How RAG retrieves relevant document chunks | 3 |
| D | Introduction to Python programming | 4 |

Document A appears first, but Document C is more directly relevant to the question.

A reranking model evaluates the query and retrieved documents again.

The new ranking might be:

| Document | Content | New Rank |
|---|---|---:|
| C | How RAG retrieves relevant document chunks | 1 |
| B | How vector databases store embeddings | 2 |
| A | Introduction to artificial intelligence | 3 |
| D | Introduction to Python programming | 4 |

Now the most relevant information appears first.

## 3. How Reranking Works

A typical RAG retrieval and reranking workflow looks like this:

```text
              User Query
                   |
                   v
             Initial Search
                   |
                   v
          Retrieve Top 20 Chunks
                   |
                   v
              Reranking
                   |
                   v
          Relevance Evaluation
                   |
                   v
           Select Top 5 Chunks
                   |
                   v
            Context Creation
                   |
                   v
             LLM Generation
                   |
                   v
              Final Answer
```

### Step-by-step explanation

1. **User Query:** The user submits a question.
2. **Initial Retrieval:** The search system retrieves candidate document chunks.
3. **Reranking:** A reranking model evaluates each candidate against the query.
4. **Relevance Scoring:** Each candidate receives a relevance score.
5. **Final Selection:** The system selects the highest-ranked documents.
6. **Context Preparation:** The selected documents are added to the LLM context.
7. **Answer Generation:** The LLM generates an answer using the selected information.

## 4. What Is a Reranking Model?

A reranking model is a model that evaluates how relevant a document is to a particular query.

Unlike a basic vector search that often compares separately generated query and document embeddings, many reranking models evaluate the query and document together.

This helps the model consider their relationship more directly.

### Example

**User Query:**

```text
What is semantic search?
```

**Candidate Document 1:**

```text
Semantic search retrieves information based on meaning
and contextual similarity.
```

**Candidate Document 2:**

```text
Python is a popular programming language used in AI.
```

A reranking model should assign a higher relevance score to Candidate Document 1.

## 5. Types of Reranking

### A. Cross-Encoder Reranking

A cross-encoder takes the query and a document together as input and predicts their relevance.

For example:

```text
Query: What is RAG?

Document: RAG combines information retrieval
with language generation.
```

The model evaluates the relationship between both texts and produces a relevance score.

**Advantages:**

- Often provides strong relevance judgments.
- Considers interactions between query and document tokens.
- Useful for improving retrieval quality.

**Limitations:**

- More computationally expensive than simple vector similarity.
- Must evaluate candidate documents individually.
- Can increase retrieval latency.

### B. Bi-Encoder Retrieval

A bi-encoder independently converts the query and documents into embeddings.

The system compares these embeddings using a similarity metric such as cosine similarity.

```text
Query
  |
  v
Query Embedding

Document
  |
  v
Document Embedding

       |
       v
 Similarity Score
```

Bi-encoders are commonly used for initial retrieval because document embeddings can be generated and stored in advance.

**Important:** A bi-encoder is primarily an embedding-based retrieval approach, not the same as a cross-encoder reranker. Some systems use bi-encoder retrieval followed by cross-encoder reranking.

## 6. Cross-Encoder vs Bi-Encoder

| Feature | Bi-Encoder | Cross-Encoder |
|---|---|---|
| Input | Query and document separately | Query and document together |
| Embeddings | Generates separate embeddings | Usually predicts a relevance score |
| Speed | Faster for large-scale retrieval | Slower for many candidates |
| Accuracy | Good retrieval performance | Often stronger relevance evaluation |
| Common use | Initial retrieval | Reranking |

## 7. What Is a Relevance Score?

A relevance score represents how closely a retrieved document matches a user's query.

For example:

| Document | Relevance Score |
|---|---:|
| Document A | 0.95 |
| Document B | 0.87 |
| Document C | 0.42 |
| Document D | 0.18 |

The system can sort documents from highest to lowest score.

**Important:** These scores are illustrative. Their range and interpretation depend on the reranking model. A score of 0.95 should not automatically be treated as a 95% probability of relevance.

## 8. Simple Python Example

The following example demonstrates reranking using a cross-encoder from the Sentence Transformers library.

### Step 1: Install the library

```bash
pip install sentence-transformers
```

### Step 2: Python code

```python
from sentence_transformers import CrossEncoder

# Load a pretrained reranking model
model = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

query = "What is Retrieval-Augmented Generation?"

documents = [
    "Python is a programming language.",
    "RAG combines information retrieval with language generation.",
    "Embeddings represent text as numerical vectors.",
    "Vector databases store and search vector embeddings."
]

# Create query-document pairs
pairs = [[query, document] for document in documents]

# Calculate relevance scores
scores = model.predict(pairs)

# Sort documents by relevance score
ranked_results = sorted(
    zip(documents, scores),
    key=lambda item: item[1],
    reverse=True
)

# Display ranked documents
for document, score in ranked_results:
    print(f"Score: {score:.4f}")
    print(f"Document: {document}")
    print()
```

### How the code works

1. Loads a pretrained cross-encoder model.
2. Defines a user query.
3. Creates a list of candidate documents.
4. Combines the query with each document.
5. Predicts relevance scores.
6. Sorts the documents by their scores.

**Note:** The first run downloads the model, so an internet connection is required. This example demonstrates reranking only; it does not implement a complete RAG pipeline.

## 9. Reranking in a RAG Pipeline

Reranking usually happens after the initial retrieval stage.

For example:

```text
User Question
      |
      v
Query Embedding
      |
      v
Vector Database
      |
      v
Retrieve Top 20 Documents
      |
      v
Cross-Encoder Reranker
      |
      v
Select Top 5 Documents
      |
      v
LLM
      |
      v
Final Answer
```

The initial retriever focuses on finding candidate documents efficiently.

The reranker focuses on identifying which candidates are most relevant.

## 10. Popular Reranking Models and Tools

Some commonly used reranking models and tools include:

- **Sentence Transformers:** Provides cross-encoder models for relevance scoring.
- **Cohere Rerank:** Provides a reranking API for search results.
- **BGE Reranker:** A family of reranking models from BAAI.
- **Jina Reranker:** Provides reranking models and services.
- **FlashRank:** A lightweight reranking library.

The best choice depends on retrieval quality, language support, cost, latency, and deployment requirements.

## 11. Benefits of Reranking

1. **Improved Relevance:** Places more relevant documents higher in search results.
2. **Better Context Quality:** Helps the LLM receive more useful information.
3. **Reduced Irrelevant Context:** Filters out less useful candidate documents.
4. **Improved Answer Quality:** Better context can support more accurate answers.
5. **Flexible Retrieval:** Can work with vector search, keyword search, or hybrid search results.

## 12. Limitations of Reranking

- **Additional Latency:** Evaluating multiple documents requires extra computation.
- **Higher Cost:** Hosted reranking APIs may charge based on usage.
- **Candidate Dependency:** A reranker cannot select a relevant document that initial retrieval never found.
- **Model Limitations:** Reranking quality depends on the model and domain.
- **Context Limits:** Even after reranking, the final number of documents must fit the LLM's context budget.

## 13. Best Practices

- Retrieve a reasonable number of candidate documents before reranking.
- Use a reranking model suitable for your domain.
- Select only the most relevant chunks for the final context.
- Remove duplicate documents.
- Monitor retrieval latency and API costs.
- Evaluate the system before and after reranking.
- Do not assume reranking will fix poor initial retrieval.

## 14. How to Evaluate Reranking

Reranking can be evaluated using information retrieval metrics.

| Metric | Purpose |
|---|---|
| Precision@K | Measures the proportion of relevant results in the top K. |
| Recall@K | Measures how many relevant documents appear in the top K. |
| MRR | Measures the rank of the first relevant result. |
| NDCG | Measures the quality of the overall ranking. |

Compare the retrieval results before and after reranking to determine whether the ranking has improved.

## 15. Real-World Applications

Reranking is useful in:

- Enterprise document search.
- PDF question-answering applications.
- Customer support assistants.
- Research paper retrieval.
- Technical documentation search.
- Multi-document RAG systems.
- Knowledge management systems.

## 16. Interview Questions

**Q1. What is reranking in RAG?**

Reranking is the process of evaluating retrieved documents again and sorting them according to their relevance to the user's query.

**Q2. Why is reranking important?**

Initial retrieval may return irrelevant or less relevant documents. Reranking helps move the most useful documents to the top.

**Q3. What is a cross-encoder?**

A cross-encoder takes a query and document together as input and predicts how relevant the document is to the query.

**Q4. What is the difference between a bi-encoder and a cross-encoder?**

A bi-encoder independently creates query and document embeddings, while a cross-encoder evaluates the query and document together.

**Q5. Where does reranking happen in RAG?**

Reranking usually happens after initial retrieval and before the selected documents are passed to the LLM.

**Q6. Can reranking improve retrieval recall?**

Reranking mainly improves the ordering of retrieved candidates. It cannot recover relevant documents that the initial retrieval stage failed to find. Recall can therefore remain unchanged or decrease if too few candidates are selected.

**Q7. Does reranking increase latency?**

Yes. It adds an additional processing stage, especially when many candidate documents need to be evaluated.

**Q8. Can reranking work with hybrid search?**

Yes. Results from keyword search and semantic search can be combined and then passed to a reranking model.

## 17. Key Takeaways

- Reranking improves the order of retrieved documents.
- Initial retrieval finds candidate documents.
- Cross-encoders evaluate query-document relevance.
- Bi-encoders are commonly used for fast embedding-based retrieval.
- Reranking helps provide more relevant context to an LLM.
- Reranking cannot recover documents missing from the initial retrieval results.
- Evaluation is important to measure whether reranking improves the system.

**Remember:** Retrieval finds candidate documents, while reranking identifies which candidates are most relevant.
