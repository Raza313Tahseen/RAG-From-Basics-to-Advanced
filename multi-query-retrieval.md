# Multi-Query Retrieval in RAG

## 1. What Is Multi-Query Retrieval?

Multi-query retrieval is a technique used in Retrieval-Augmented Generation (RAG) to improve document retrieval by generating multiple alternative search queries from a single user question.

Sometimes, a user's question can be understood in different ways or may not contain the exact words used in the knowledge base.

Searching with only the original question may miss useful documents.

Multi-query retrieval solves this problem by generating several variations of the original query and searching with each one.

**Simple definition:**

Multi-query retrieval generates multiple search queries from one user question and combines their retrieved results to improve information retrieval.

## 2. Why Is Multi-Query Retrieval Needed?

Imagine a user asks:

```text
How does RAG improve AI responses?
```

The knowledge base may contain information using different terms:

- Retrieval-Augmented Generation.
- External knowledge retrieval.
- Grounded language generation.
- Context-based answer generation.

A search system using only the original question may not retrieve every relevant document.

Multi-query retrieval generates alternative queries:

```text
1. How does Retrieval-Augmented Generation improve LLM responses?

2. How does retrieving external knowledge help language models?

3. How does RAG provide context to an AI model?

4. How does grounding LLM responses in documents improve accuracy?
```

Each query searches the knowledge base from a slightly different perspective.

This can help retrieve more relevant information.

## 3. How Multi-Query Retrieval Works

A typical multi-query retrieval workflow looks like this:

```text
             User Question
                   |
                   v
          Query Generation
                   |
                   v
       -------------------------
       |           |           |
       v           v           v
    Query 1     Query 2     Query 3
       |           |           |
       v           v           v
   Retrieval   Retrieval   Retrieval
       |           |           |
       v           v           v
    Results     Results     Results
       |           |           |
       -------------------------
                   |
                   v
          Result Combination
                   |
                   v
          Remove Duplicates
                   |
                   v
          Optional Reranking
                   |
                   v
            Relevant Context
                   |
                   v
              LLM Answer
```

### Step-by-step explanation

1. **User Question:** The user submits a question.
2. **Query Generation:** An LLM or another query-generation method creates multiple search variations.
3. **Parallel Retrieval:** Each query searches the document collection.
4. **Result Collection:** The system collects results from all searches.
5. **Deduplication:** Duplicate document chunks are removed.
6. **Reranking:** An optional reranker sorts the combined results by relevance.
7. **Context Preparation:** The best documents are selected.
8. **Answer Generation:** The LLM generates an answer using the retrieved context.

## 4. How Are Multiple Queries Generated?

An LLM can generate alternative questions while preserving the original intent.

### Example

**Original Query:**

```text
What are embeddings?
```

**Generated Queries:**

```text
1. What are text embeddings in machine learning?

2. How are words and sentences converted into vectors?

3. How do embeddings represent semantic meaning?

4. What is the role of embeddings in semantic search?
```

These queries cover different aspects of the original question.

The system can search using all of them and combine the results.

## 5. Multi-Query Retrieval vs Query Expansion

Both techniques improve search queries, but they are not exactly the same.

| Multi-Query Retrieval | Query Expansion |
|---|---|
| Generates multiple alternative queries. | Adds related terms to a query. |
| Searches using separate queries. | Usually searches using an expanded query. |
| Can retrieve different perspectives. | Improves keyword or semantic coverage. |
| Combines multiple result lists. | Searches with the modified query. |

**Example:**

Original query:

```text
What is RAG?
```

Query expansion:

```text
What is RAG, Retrieval-Augmented Generation,
document retrieval, and grounded generation?
```

Multi-query retrieval:

```text
1. What is Retrieval-Augmented Generation?
2. How does RAG retrieve external information?
3. How does RAG provide context to an LLM?
```

## 6. Multi-Query Retrieval vs Hybrid Search

| Multi-Query Retrieval | Hybrid Search |
|---|---|
| Generates multiple search queries. | Combines keyword and semantic search. |
| Focuses on query variations. | Focuses on different retrieval methods. |
| Searches using multiple queries. | Searches using different search techniques. |
| Combines retrieved results. | Combines keyword and semantic results. |

These techniques can also be used together.

For example, each generated query can be searched using both BM25 and vector search.

## 7. Simple Python Example

The following example demonstrates multi-query retrieval using predefined query variations and TF-IDF similarity.

It does not require an LLM or an external API.

### Step 1: Install the library

```bash
pip install scikit-learn
```

### Step 2: Python code

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

documents = [
    "RAG combines document retrieval with language generation.",
    "Embeddings convert text into numerical vectors.",
    "Vector databases store and search embeddings.",
    "Semantic search finds information based on meaning.",
    "Python is a popular programming language."
]

# Original user question
original_query = "What is RAG?"

# Alternative queries
queries = [
    original_query,
    "What is Retrieval-Augmented Generation?",
    "How does RAG retrieve external information?",
    "How does RAG provide context to language models?"
]

# Convert documents into TF-IDF vectors
vectorizer = TfidfVectorizer()
document_vectors = vectorizer.fit_transform(documents)

# Store retrieved document IDs
retrieved_ids = set()

# Search using every query
for query in queries:

    query_vector = vectorizer.transform([query])

    scores = cosine_similarity(
        query_vector,
        document_vectors
    ).flatten()

    # Retrieve the top 2 documents
    top_indices = scores.argsort()[-2:][::-1]

    for index in top_indices:
        if scores[index] > 0:
            retrieved_ids.add(index)

# Display unique retrieved documents
print("Multi-Query Retrieval Results:")

for index in retrieved_ids:
    print("-", documents[index])
```

### How the code works

1. Stores a collection of documents.
2. Creates multiple variations of the original question.
3. Converts documents into TF-IDF vectors.
4. Searches the documents using each query.
5. Collects the top matching documents.
6. Removes duplicate results using a set.
7. Displays the combined results.

**Important:** This is a simplified demonstration. TF-IDF is not a modern neural embedding model, and the query variations are predefined rather than generated dynamically by an LLM.

## 8. Generating Queries Using an LLM

In a real-world RAG application, an LLM can generate multiple search queries automatically.

Example prompt:

```text
You are a query generation assistant for a RAG system.

Generate 4 different search queries based on the user's question.

Instructions:
1. Preserve the original intent.
2. Use different wording and perspectives.
3. Include relevant technical terms.
4. Avoid unrelated questions.
5. Return only the generated queries.

User Question:
{user_query}
```

The generated queries are then passed to the retrieval system.

## 9. Combining Multi-Query Results

When multiple queries retrieve documents, the system must combine their results.

Common approaches include:

### A. Simple Result Union

Combine all retrieved documents into one collection and remove duplicates.

For example:

```text
Query 1 Results: A, B, C

Query 2 Results: B, D, E

Query 3 Results: A, E, F

Combined Results: A, B, C, D, E, F
```

### B. Reciprocal Rank Fusion (RRF)

RRF combines multiple ranked result lists using document ranking positions.

A simplified formula is:

```text
RRF Score(d) = Σ 1 / (k + rank(d))
```

A document that ranks highly across multiple queries can receive a stronger combined score.

### C. Reranking

After combining the results, a cross-encoder reranker can evaluate each document against the original user question.

This helps ensure that the final context remains relevant to the user's actual intent.

## 10. Benefits of Multi-Query Retrieval

1. **Improved Retrieval Coverage:** Finds information through different query variations.
2. **Different Perspectives:** Searches for related concepts and terminology.
3. **Better Handling of Ambiguity:** Can explore multiple interpretations of a question.
4. **Reduced Dependence on Exact Wording:** Retrieves documents that use different language.
5. **Flexible Retrieval:** Can be combined with hybrid search and reranking.

## 11. Limitations of Multi-Query Retrieval

- **Additional Latency:** Multiple retrieval operations may take more time.
- **Higher Cost:** Generating queries with an LLM can increase API usage.
- **Duplicate Results:** Different queries may retrieve the same documents.
- **Query Drift:** Generated queries may move away from the user's original intent.
- **More Processing:** Combining and ranking results requires additional work.

## 12. Best Practices

- Generate a reasonable number of alternative queries.
- Preserve the original meaning of the user's question.
- Avoid generating duplicate or unrelated queries.
- Remove duplicate document chunks.
- Use the original question during final relevance evaluation.
- Consider Reciprocal Rank Fusion for combining rankings.
- Apply reranking when the combined result set is large.
- Measure retrieval quality, latency, and cost.

## 13. How to Evaluate Multi-Query Retrieval

Use information retrieval metrics to compare single-query and multi-query approaches.

| Metric | Purpose |
|---|---|
| Precision@K | Measures the proportion of relevant retrieved documents. |
| Recall@K | Measures how many relevant documents were retrieved. |
| MRR | Measures the position of the first relevant result. |
| NDCG | Evaluates the quality of the result ranking. |

Compare:

1. Retrieval using the original query.
2. Retrieval using multiple generated queries.
3. Retrieval using multiple queries with reranking.

This helps determine whether multi-query retrieval improves the system.

## 14. Real-World Applications

Multi-query retrieval is useful in:

- Enterprise knowledge assistants.
- PDF question-answering systems.
- Research assistants.
- Technical documentation search.
- Customer support applications.
- Multi-document RAG systems.
- Conversational AI applications.

## 15. Interview Questions

**Q1. What is multi-query retrieval in RAG?**

Multi-query retrieval generates multiple alternative search queries from one user question and combines their retrieved results.

**Q2. Why is multi-query retrieval useful?**

It improves retrieval coverage by searching for information using different wording and perspectives.

**Q3. How are multiple queries generated?**

An LLM can rewrite the original question into multiple alternative queries while preserving its intent.

**Q4. What happens after multiple queries are generated?**

Each query is passed to the retrieval system. The results are collected, deduplicated, and optionally reranked.

**Q5. What is the difference between multi-query retrieval and query expansion?**

Query expansion adds related terms to a query, whereas multi-query retrieval creates multiple separate search queries.

**Q6. Can multi-query retrieval work with hybrid search?**

Yes. Each generated query can be searched using both keyword and semantic retrieval.

**Q7. What is the role of RRF in multi-query retrieval?**

Reciprocal Rank Fusion combines ranked results from multiple queries into a unified ranking.

**Q8. What is query drift?**

Query drift occurs when generated queries move away from the original user's intent and retrieve unrelated information.

## 16. Key Takeaways

- Multi-query retrieval generates multiple search queries from one question.
- Each query searches the knowledge base separately.
- Retrieved results are combined and deduplicated.
- RRF can combine multiple ranked result lists.
- Reranking can improve the final document ordering.
- Multi-query retrieval can improve coverage but may increase latency and cost.

**Remember:** A single question can be searched in multiple ways. Multi-query retrieval uses those different perspectives to find more relevant information.
