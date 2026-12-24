# Contextual Retrieval in RAG

## 1. What Is Contextual Retrieval?

Contextual Retrieval is an advanced RAG technique that adds useful context to document chunks before indexing them.

When a large document is divided into smaller chunks, some chunks may lose important information about their original topic or location.

Contextual Retrieval solves this problem by adding a short description of the chunk's context before generating its embedding.

**Simple definition:**

Contextual Retrieval adds document-specific context to individual chunks to improve search and retrieval accuracy.

## 2. Why Is Contextual Retrieval Needed?

Imagine a document about a company's employee policies.

A chunk contains:

```text
Employees are eligible for 20 days of paid leave annually.
```

This chunk does not identify which company or policy it belongs to.

A contextualized version could be:

```text
This section describes the annual leave policy of ABC Company.

Employees are eligible for 20 days of paid leave annually.
```

The additional context helps the retrieval system understand what the chunk is about.

## 3. How Contextual Retrieval Works

```text
       Original Document
               |
               v
        Split into Chunks
               |
               v
      Generate Chunk Context
               |
               v
      Add Context to Chunks
               |
               v
       Generate Embeddings
               |
               v
        Store in Vector DB
               |
               v
          User Query
               |
               v
          Retrieval
               |
               v
       Relevant Chunks
               |
               v
          LLM Answer
```

### Steps

1. Load the original document.
2. Divide it into smaller chunks.
3. Generate a short contextual description for each chunk.
4. Combine the context with the original chunk.
5. Generate embeddings from the contextualized text.
6. Store the embeddings for retrieval.
7. Retrieve relevant chunks when a user asks a question.

## 4. Contextual Retrieval Example

**Original Chunk:**

```text
It increased by 15% compared to the previous year.
```

This sentence is difficult to understand without context.

**Contextualized Chunk:**

```text
This section discusses the annual revenue growth
of ABC Company.

Revenue increased by 15% compared to the previous year.
```

The added information makes the chunk more meaningful during retrieval.

## 5. Contextual Retrieval vs Traditional RAG

| Traditional RAG | Contextual Retrieval |
|---|---|
| Indexes ordinary document chunks. | Adds context before indexing chunks. |
| Chunks may lose surrounding information. | Preserves useful document context. |
| Uses original chunk embeddings. | Uses contextualized chunk embeddings. |
| May struggle with isolated information. | Can improve retrieval of context-dependent chunks. |

## 6. Benefits and Limitations

**Benefits:**
- Preserves important document context.
- Can improve retrieval accuracy.
- Helps identify isolated document chunks.
- Useful for long and complex documents.

**Limitations:**
- Requires additional processing.
- Context generation may increase cost.
- Incorrect context can reduce retrieval quality.
- Adds storage and indexing overhead.

## 7. Interview Questions

**Q1. What is Contextual Retrieval?**

It is a RAG technique that adds relevant document context to chunks before indexing them.

**Q2. Why is it useful?**

It helps document chunks retain information that may be lost during splitting.

**Q3. When is Contextual Retrieval useful?**

It is useful for long documents, technical documentation, and knowledge bases containing context-dependent information.

**Q4. Does Contextual Retrieval replace embeddings?**

No. It improves the text used for embedding generation and retrieval.

**Q5. What is one limitation?**

It requires additional processing and may increase indexing costs.

## 8. Key Takeaway

Contextual Retrieval makes document chunks more meaningful by adding relevant information from their original documents.

**Remember:** Add context before indexing so that individual chunks are easier to understand and retrieve.
