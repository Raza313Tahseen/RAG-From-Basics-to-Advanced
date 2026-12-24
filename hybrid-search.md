# Hybrid Search in RAG

## 1. What Is Hybrid Search?

Hybrid search is a search technique that combines **keyword search** and **semantic search** to retrieve relevant information.

In a RAG system, users can ask questions using different words, phrases, or technical terms. A single search method may not always find the best matching documents.

Hybrid search combines two approaches:

1. **Keyword Search:** Finds documents based on matching words and terms.
2. **Semantic Search:** Finds documents based on meaning and context.

By combining both approaches, hybrid search can improve the relevance and coverage of retrieved documents.

**Simple definition:**

Hybrid search combines keyword-based and semantic search to find relevant documents more effectively.

## 2. Why Is Hybrid Search Needed?

Imagine a user asks:

```text
What is the ROC-AUC score of the fraud detection model?
```

Suppose a document contains:

```text
The model achieved an Area Under the Receiver Operating
Characteristic Curve of 0.978.
```

Keyword search may struggle because the document uses a different phrase.

Semantic search may understand that both phrases refer to the same concept.

Now consider a query:

```text
Find document ID FRAUD-2026-001.
```

Keyword search is particularly useful here because the exact identifier matters.

Each search method has strengths and limitations. Hybrid search uses both to improve retrieval.

## 3. Types of Search

### A. Keyword Search

Keyword search finds documents based on matching words or terms.

For example:

```text
Query: Python programming
```

A keyword search system looks for documents containing terms such as:

- Python
- Programming

One popular keyword search algorithm is **BM25**.

BM25 considers factors such as:

- Term frequency.
- Document length.
- How common or rare a term is across documents.

**Advantages:**

- Effective for exact keyword matching.
- Useful for names, IDs, and technical terms.
- Does not require embedding models.

**Limitations:**

- May struggle with synonyms.
- Does not naturally understand semantic meaning.
- Different wording can produce poor matches.

### B. Semantic Search

Semantic search retrieves documents based on meaning rather than requiring exact keyword matches.

It uses embeddings to represent queries and documents as numerical vectors.

For example:

```text
Query: How can I prevent unauthorized access?
```

A semantic search system may retrieve a document containing:

```text
Security measures for protecting systems against
unauthorized users.
```

Even though the wording is different, the meaning is similar.

**Advantages:**

- Understands semantic similarity.
- Handles different wording.
- Useful for natural-language questions.

**Limitations:**

- May miss exact identifiers or specific terms.
- Depends on embedding model quality.
- Can retrieve semantically related but incorrect documents.

## 4. How Hybrid Search Works

A typical hybrid search workflow looks like this:

```text
             User Query
                 |
          ---------------
          |             |
          v             v
    Keyword Search  Semantic Search
          |             |
          v             v
     BM25 Results   Vector Results
          |             |
          ------ -------
                 |
                 v
          Result Fusion
                 |
                 v
          Combined Results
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

1. **User Query:** The user submits a question.
2. **Keyword Search:** The system finds documents using exact or related keyword matches.
3. **Semantic Search:** The query is converted into an embedding and compared with document embeddings.
4. **Result Fusion:** Results from both searches are combined.
5. **Reranking:** An optional reranking model improves the ordering of results.
6. **Context Preparation:** The best document chunks are passed to the LLM.
7. **Answer Generation:** The LLM generates an answer using the retrieved context.

## 5. What Is BM25?

BM25 stands for **Best Matching 25**.

It is a ranking algorithm commonly used in information retrieval and search engines.

BM25 ranks documents based on how well their words match a search query.

It considers:

- How frequently a query term appears in a document.
- How rare the term is across the document collection.
- The length of the document.

A term that appears frequently in one document but rarely across the entire collection may receive a higher importance score.

BM25 is especially useful for exact keyword-based retrieval.

## 6. What Is Result Fusion?

Result fusion combines the results returned by keyword search and semantic search.

One common technique is **Reciprocal Rank Fusion (RRF)**.

RRF combines rankings from multiple search systems without requiring their raw scores to be on the same scale.

A simplified formula is:

```text
RRF Score(d) = Σ 1 / (k + rank(d))
```

Where:

- `d` = A document.
- `k` = A constant used to reduce the impact of high rankings.
- `rank(d)` = The document's position in a search result list.
- `Σ` = Sum across all ranking lists.

A document that appears near the top in multiple search results receives a stronger combined score.

### Example

Suppose two search systems return these rankings:

**Keyword Search:**

| Document | Rank |
|---|---:|
| Document A | 1 |
| Document B | 2 |
| Document C | 3 |

**Semantic Search:**

| Document | Rank |
|---|---:|
| Document C | 1 |
| Document A | 2 |
| Document D | 3 |

Document A and Document C appear in both result lists.

RRF combines their rankings to produce a unified result list.

## 7. Hybrid Search vs Keyword Search vs Semantic Search

| Feature | Keyword Search | Semantic Search | Hybrid Search |
|---|---|---|---|
| Exact matching | Strong | Not always | Strong |
| Meaning understanding | Limited | Strong | Strong |
| Uses embeddings | No | Yes | Yes |
| Uses BM25 | Commonly | No | Commonly |
| Handles synonyms | Limited | Better | Better |
| Combines search methods | No | No | Yes |

## 8. Simple Python Example

The following example demonstrates keyword search using BM25 and semantic search using TF-IDF vectors.

It combines both rankings using Reciprocal Rank Fusion.

**Install the required libraries:**

```bash
pip install rank-bm25 scikit-learn
```

**Python code:**

```python
from rank_bm25 import BM25Okapi
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

documents = [
    "Python is a programming language.",
    "Machine learning uses algorithms to learn from data.",
    "RAG combines retrieval with language generation.",
    "Embeddings represent text as numerical vectors.",
    "Vector databases store and search embeddings."
]

query = "How does RAG retrieve information?"

# 1. Keyword Search using BM25
tokenized_docs = [doc.lower().split() for doc in documents]

bm25 = BM25Okapi(tokenized_docs)

keyword_scores = bm25.get_scores(query.lower().split())

keyword_ranking = sorted(
    range(len(documents)),
    key=lambda i: keyword_scores[i],
    reverse=True
)

# 2. Semantic-style Search using TF-IDF
vectorizer = TfidfVectorizer()

document_vectors = vectorizer.fit_transform(documents)
query_vector = vectorizer.transform([query])

semantic_scores = cosine_similarity(
    query_vector,
    document_vectors
).flatten()

semantic_ranking = sorted(
    range(len(documents)),
    key=lambda i: semantic_scores[i],
    reverse=True
)

# 3. Reciprocal Rank Fusion
def reciprocal_rank_fusion(rankings, k=60):
    scores = {}

    for ranking in rankings:
        for rank, doc_id in enumerate(ranking, start=1):
            scores[doc_id] = scores.get(doc_id, 0) + 1 / (k + rank)

    return sorted(
        scores,
        key=lambda doc_id: scores[doc_id],
        reverse=True
    )

hybrid_ranking = reciprocal_rank_fusion([
    keyword_ranking,
    semantic_ranking
])

# 4. Display Results
print("Hybrid Search Results:")

for doc_id in hybrid_ranking:
    print(documents[doc_id])
```

**Important:** TF-IDF is used here only as a simple demonstration of vector-based retrieval. It is not a modern neural embedding model and does not provide the same semantic understanding as transformer-based embeddings.

## 9. Hybrid Search in Real-World RAG Applications

Hybrid search is useful when a knowledge base contains different types of information.

Examples include:

### Enterprise Knowledge Assistants

Search internal company documents using both exact terms and semantic meaning.

### PDF Question-Answering Systems

Retrieve relevant information from large collections of PDF documents.

### Technical Documentation Search

Find documentation using exact API names, function names, and natural-language questions.

### Customer Support Systems

Retrieve relevant support articles even when customers use different wording.

### Research Assistants

Search research papers using technical keywords and semantic meaning.

## 10. Benefits of Hybrid Search

1. **Better Retrieval Coverage:** Combines different search approaches.
2. **Exact Matching:** Keyword search can find specific names, IDs, and technical terms.
3. **Semantic Understanding:** Semantic search finds conceptually related documents.
4. **Improved Relevance:** Combining rankings can produce better search results.
5. **Flexible Retrieval:** Works well with different types of documents and queries.

## 11. Limitations of Hybrid Search

- **Higher Complexity:** Requires maintaining multiple search methods.
- **Additional Processing:** Runs more than one retrieval process.
- **Resource Usage:** May require additional memory and computation.
- **Score Combination:** Raw keyword and vector scores may use different scales.
- **Configuration:** Poor weighting or fusion settings can reduce retrieval quality.

## 12. Best Practices

- Use BM25 or another suitable keyword retrieval method.
- Choose a good embedding model for semantic retrieval.
- Use result fusion methods such as RRF.
- Remove duplicate retrieved chunks.
- Apply metadata filters when necessary.
- Consider reranking when retrieval quality needs further improvement.
- Evaluate keyword, semantic, and hybrid retrieval separately.
- Measure latency and resource usage.

## 13. How to Evaluate Hybrid Search

Use retrieval metrics to compare different search approaches.

| Metric | Purpose |
|---|---|
| Precision@K | Measures the proportion of relevant retrieved results. |
| Recall@K | Measures how many relevant documents were retrieved. |
| MRR | Measures the position of the first relevant result. |
| NDCG | Evaluates the quality of the ranking. |

Compare the results of:

1. Keyword search alone.
2. Semantic search alone.
3. Hybrid search.

This helps determine whether combining the methods actually improves retrieval performance.

## 14. Interview Questions

**Q1. What is hybrid search in RAG?**

Hybrid search combines keyword-based retrieval and semantic retrieval to find relevant documents.

**Q2. What is BM25?**

BM25 is a keyword-based ranking algorithm that ranks documents according to their relevance to a search query.

**Q3. What is the difference between keyword search and semantic search?**

Keyword search focuses on matching terms, whereas semantic search focuses on understanding the meaning of the query and documents.

**Q4. Why is hybrid search useful?**

It combines the strengths of keyword and semantic search, improving retrieval coverage and relevance.

**Q5. What is Reciprocal Rank Fusion?**

RRF is a ranking technique that combines results from multiple search systems using their ranking positions.

**Q6. Does hybrid search require an embedding model?**

A typical hybrid search system uses an embedding model for semantic retrieval, along with a keyword search method such as BM25.

**Q7. Is hybrid search always better than semantic search?**

No. Its effectiveness depends on the dataset, query type, retrieval configuration, and evaluation results.

**Q8. What is the role of reranking in hybrid search?**

Reranking can reorder the combined search results so that the most relevant documents appear first.

## 15. Key Takeaways

- Hybrid search combines keyword and semantic search.
- BM25 is a popular keyword retrieval algorithm.
- Semantic search uses embeddings to understand meaning.
- Reciprocal Rank Fusion combines rankings from multiple retrieval systems.
- Hybrid search can improve retrieval coverage and relevance.
- Reranking can further improve the ordering of retrieved documents.

**Remember:** Keyword search finds matching terms, semantic search finds matching meaning, and hybrid search combines both approaches.
