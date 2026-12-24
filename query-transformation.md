# Query Transformation in RAG

## 1. What Is Query Transformation?

Query transformation is a technique used in Retrieval-Augmented Generation (RAG) to improve the quality of search queries before retrieving relevant documents.

Sometimes, users ask questions that are unclear, incomplete, too broad, or difficult for a search system to understand.

Query transformation modifies the original question into a better search query so that the retrieval system can find more relevant information.

**Simple definition:**

Query transformation means rewriting or modifying a user's question to improve document retrieval in a RAG system.

## 2. Why Is Query Transformation Needed?

Consider this user question:

```text
How does it work?
```

This question is unclear because we do not know what "it" refers to.

A retrieval system may struggle to find relevant information.

A better query could be:

```text
How does Retrieval-Augmented Generation work?
```

The transformed query provides more context and helps the system retrieve relevant documents.

Query transformation helps with:

- Ambiguous questions.
- Incomplete questions.
- Complex questions.
- Different ways of expressing the same idea.
- Questions that do not match the wording in the documents.

## 3. How Query Transformation Works

A typical query transformation workflow looks like this:

```text
User Question
     |
     v
Query Transformation
     |
     v
Improved Search Query
     |
     v
Query Embedding
     |
     v
Vector Database Search
     |
     v
Relevant Document Chunks
     |
     v
LLM Generates Answer
```

### Step-by-step explanation

1. **User Question:** The user submits a question.
2. **Query Transformation:** The system analyzes and improves the question.
3. **Improved Query:** A clearer search query is created.
4. **Query Embedding:** The improved query is converted into a vector.
5. **Retrieval:** The vector database searches for relevant document chunks.
6. **Generation:** The LLM uses the retrieved context to generate an answer.

## 4. Common Query Transformation Techniques

### A. Query Rewriting

Query rewriting changes the wording of a question without changing its original meaning.

**Original query:**

```text
What is RAG and how it helps AI?
```

**Rewritten query:**

```text
What is Retrieval-Augmented Generation, and how does it improve
the accuracy of AI-generated responses?
```

The rewritten question is clearer and more specific.

### B. Query Expansion

Query expansion adds related terms or keywords to the original question.

**Original query:**

```text
What are embeddings?
```

**Expanded query:**

```text
What are text embeddings, vector representations, semantic
embeddings, and how are they used in machine learning?
```

Adding related terms can help retrieve documents that use different terminology.

### C. Query Decomposition

Query decomposition breaks a complex question into smaller questions.

**Original query:**

```text
How does RAG use embeddings and vector databases to generate answers?
```

**Decomposed questions:**

1. What are embeddings?
2. How are text embeddings generated?
3. What is a vector database?
4. How does similarity search work?
5. How does RAG use retrieved documents to generate answers?

The system retrieves information for each smaller question and combines the results.

### D. Multi-Query Retrieval

Multi-query retrieval generates multiple alternative search queries from one original question.

**Original query:**

```text
What is semantic search?
```

**Generated queries:**

```text
1. What is semantic search in NLP?
2. How does semantic search understand user intent?
3. How are embeddings used in semantic search?
4. What is the difference between semantic search and keyword search?
```

The system searches using multiple queries and combines the retrieved results.

This can improve retrieval coverage.

### E. Query Contextualization

Query contextualization uses previous conversation messages to understand the user's current question.

**Conversation:**

```text
User: What is RAG?

Assistant: RAG stands for Retrieval-Augmented Generation.

User: What are its advantages?
```

The second question is incomplete without the previous context.

A contextualized query becomes:

```text
What are the advantages of Retrieval-Augmented Generation?
```

This is especially useful in conversational RAG applications.

### F. Query Normalization

Query normalization standardizes a query before searching.

It can include:

- Correcting spelling mistakes.
- Removing unnecessary whitespace.
- Standardizing abbreviations.
- Expanding commonly used acronyms.
- Normalizing text formats.

**Example:**

```text
Original:  wat is retrival augumented generation?
Normalized: What is Retrieval-Augmented Generation?
```

## 5. Query Transformation vs Query Reranking

These are two different techniques in RAG.

| Query Transformation | Query Reranking |
|---|---|
| Improves the search query. | Reorders retrieved documents. |
| Happens before or during retrieval. | Happens after initial retrieval. |
| Changes or expands the query. | Evaluates document relevance. |
| Helps retrieve better candidates. | Helps select the most relevant candidates. |

**Example:**

Query transformation improves:

```text
What is RAG?
```

Into:

```text
What is Retrieval-Augmented Generation and how does it work?
```

Reranking takes the retrieved documents and places the most relevant ones first.

## 6. Simple Python Example

The following example demonstrates basic query rewriting using predefined rules.

It does not require an LLM or an external API.

```python
def transform_query(query):
    query = query.strip()

    transformations = {
        "what is rag": "What is Retrieval-Augmented Generation?",
        "what are embeddings": "What are text embeddings in machine learning?",
        "what is vector db": "What is a vector database and how does it work?"
    }

    normalized_query = query.lower().rstrip("?.")

    return transformations.get(normalized_query, query)


user_query = "what is rag"

improved_query = transform_query(user_query)

print("Original Query:", user_query)
print("Transformed Query:", improved_query)
```

**Output:**

```text
Original Query: what is rag
Transformed Query: What is Retrieval-Augmented Generation?
```

This is a simple demonstration. Real-world RAG applications can use an LLM to rewrite complex or context-dependent queries dynamically.

## 7. Using an LLM for Query Rewriting

An LLM can understand the user's question and generate a better search query.

Example prompt:

```text
You are a query rewriting assistant.

Rewrite the user's question into a clear and specific
search query for a RAG system.

Instructions:
1. Preserve the original meaning.
2. Resolve ambiguity using the available conversation context.
3. Do not answer the question.
4. Return only the improved search query.

User Question:
{user_query}
```

The LLM returns an improved query, which can then be converted into an embedding and sent to the retrieval system.

## 8. Benefits of Query Transformation

1. **Better Retrieval:** Helps find more relevant document chunks.
2. **Improved Search Coverage:** Related terms can discover additional information.
3. **Handles Complex Questions:** Breaks large questions into smaller ones.
4. **Better Conversational Search:** Uses previous messages to understand follow-up questions.
5. **Improved Answer Quality:** Better retrieved context can help the LLM produce more relevant answers.

## 9. Limitations of Query Transformation

Query transformation is useful, but it also has limitations.

- **Meaning Changes:** An LLM may accidentally change the user's original intent.
- **Additional Latency:** Rewriting queries can require extra model calls.
- **Higher Cost:** Additional LLM calls may increase API usage.
- **Duplicate Results:** Multiple transformed queries may retrieve the same documents.
- **Incorrect Expansion:** Adding unrelated keywords may reduce retrieval quality.

A good query transformation system should preserve the user's intent and avoid unnecessary modifications.

## 10. Best Practices

- Preserve the original meaning of the question.
- Use conversation history when handling follow-up questions.
- Avoid adding unrelated keywords.
- Use query decomposition for complex questions.
- Remove duplicate results from multi-query retrieval.
- Compare retrieval quality before and after transformation.
- Monitor latency and API costs.

## 11. How to Evaluate Query Transformation

You can evaluate query transformation by comparing retrieval results before and after applying it.

Important evaluation metrics include:

| Metric | Purpose |
|---|---|
| Precision@K | Measures how many retrieved results are relevant. |
| Recall@K | Measures how many relevant documents were retrieved. |
| MRR | Measures how highly the first relevant result is ranked. |
| NDCG | Evaluates the quality of the ranking of retrieved results. |

These metrics help determine whether query transformation actually improves retrieval.

## 12. Real-World Applications

Query transformation is useful in:

- PDF question-answering systems.
- Enterprise knowledge assistants.
- Customer support systems.
- Conversational AI applications.
- Research assistants.
- Documentation search systems.
- Multi-document RAG applications.

## 13. Interview Questions

**Q1. What is query transformation in RAG?**

Query transformation is the process of rewriting, expanding, or decomposing a user's question to improve document retrieval.

**Q2. Why is query transformation important?**

It helps retrieval systems understand ambiguous or complex questions and find more relevant document chunks.

**Q3. What is query expansion?**

Query expansion adds related keywords or terms to the original query to improve search coverage.

**Q4. What is query decomposition?**

Query decomposition breaks a complex question into smaller questions that can be searched individually.

**Q5. What is multi-query retrieval?**

It generates multiple alternative search queries from one user question and combines their retrieval results.

**Q6. What is query contextualization?**

It uses conversation history to turn an incomplete follow-up question into a self-contained search query.

**Q7. What is the difference between query transformation and reranking?**

Query transformation improves the search query before retrieval, whereas reranking reorders retrieved documents based on relevance.

**Q8. Can query transformation reduce RAG latency?**

Not necessarily. It often adds processing time because rewriting may require additional LLM calls. However, better retrieval can reduce wasted downstream processing.

## 14. Key Takeaways

- Query transformation improves search queries in RAG systems.
- Query rewriting makes questions clearer.
- Query expansion adds related terms.
- Query decomposition breaks complex questions into smaller ones.
- Multi-query retrieval searches using multiple alternative queries.
- Query contextualization uses conversation history.
- Better queries can improve retrieval quality and help generate better answers.

**Remember:** Query transformation improves what the retrieval system searches for, helping it find more relevant information for the LLM.
