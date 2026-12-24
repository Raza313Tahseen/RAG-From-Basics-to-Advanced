# What Is RAG (Retrieval-Augmented Generation)?

## 1. Introduction to RAG

RAG stands for **Retrieval-Augmented Generation**.

It is an AI technique that combines information retrieval with Large Language Models (LLMs) to generate more relevant and knowledge-based answers.

An LLM generates responses using patterns and information learned during training. However, it may not always have access to the latest information or private company documents.

RAG addresses this limitation by retrieving relevant information from external knowledge sources and providing it to the LLM before generating a response.

**Simple explanation:**

RAG allows an LLM to search for relevant information before answering a user's question.

## 2. Why Do We Need RAG?

LLMs are powerful, but they have some limitations:

- Their training knowledge may become outdated.
- They may not know private company information.
- They may generate incorrect or unsupported answers.
- They cannot automatically access every external document.
- Retraining a model whenever information changes can be expensive and impractical.

RAG helps address these challenges by connecting an LLM to an external knowledge source.

### Example

Imagine a company has 1,000 documents containing:

- Employee policies
- Leave policies
- Company guidelines
- Project documentation
- Internal reports

An employee asks:

```text
How many annual leave days are available to employees?
```

A general LLM may not know the company's specific leave policy.

A RAG system searches the company's documents, retrieves the relevant policy, and provides it to the LLM.

The LLM then generates an answer using that information.

## 3. How Does RAG Work?

A typical RAG system has two main stages:

1. Indexing Pipeline
2. Retrieval and Generation Pipeline

### A. Indexing Pipeline

The indexing pipeline prepares documents so they can be searched efficiently.

Steps:

1. Document Collection
2. Document Loading
3. Text Extraction
4. Text Chunking
5. Embedding Generation
6. Vector Database Storage

### B. Retrieval and Generation Pipeline

This pipeline processes the user's question and generates an answer.

Steps:

1. User submits a question.
2. The question is converted into an embedding.
3. The system searches the vector database.
4. Relevant document chunks are retrieved.
5. Retrieved information is added to the prompt.
6. The LLM generates an answer.

## 4. RAG Architecture

The following diagram shows a simplified RAG workflow.

```text
              INDEXING PIPELINE

          Documents / Knowledge Base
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
             Embedding Generation
                     |
                     v
              Vector Database


          RETRIEVAL PIPELINE

                User Question
                     |
                     v
             Question Embedding
                     |
                     v
             Similarity Search
                     |
                     v
             Relevant Chunks
                     |
                     v
             Context Construction
                     |
                     v
                    LLM
                     |
                     v
               Final Answer
```

The indexing pipeline prepares the knowledge base, while the retrieval pipeline uses that knowledge to answer questions.

## 5. Main Components of a RAG System

### 1. Documents / Knowledge Sources

These are the information sources used by the RAG application.

Examples:
- PDF files
- Word documents
- Text files
- Websites
- Database records
- Company documentation

### 2. Document Loader

A document loader reads information from different file formats or data sources.

Examples:
- PDF loaders
- CSV loaders
- Web page loaders
- Text file loaders

### 3. Text Chunking

Chunking divides large documents into smaller sections.

Why is chunking needed?

- Large documents may contain too much information.
- Smaller sections are easier to retrieve.
- Relevant information can be provided without sending the entire document to the LLM.

Example:

```text
Original Document
       |
       v
  Chunk 1
  Chunk 2
  Chunk 3
  Chunk 4
```

### 4. Embedding Model

An embedding model converts text into numerical vectors.

These vectors capture semantic information about the text.

Example:

```text
Text:
"Artificial Intelligence is transforming technology."

          |
          v

Embedding Model

          |
          v

[0.21, 0.45, 0.78, 0.12, ...]
```

The vector values above are illustrative.

### 5. Vector Database

A vector database stores embeddings and associated information.

It allows the system to search for semantically similar content.

Examples:
- ChromaDB
- FAISS
- Pinecone
- Weaviate
- Qdrant

### 6. Retriever

The retriever searches the knowledge base and returns relevant document chunks for a user's question.

### 7. Large Language Model

The LLM receives the user's question and retrieved context.

It uses the supplied information to generate a natural-language response.

Examples:
- GPT
- Llama
- Gemini
- Other compatible language models

## 6. What Are Embeddings in RAG?

Embeddings are numerical representations of text.

An embedding model converts sentences, paragraphs, or other text into vectors.

These vectors help computers compare the semantic similarity of different pieces of text.

Example:

```text
Text 1:
"What is machine learning?"

Text 2:
"Explain machine learning."

Text 3:
"What is the weather today?"
```

Text 1 and Text 2 have similar meanings, even though their wording is different.

An embedding model can represent these meanings as vectors, allowing a retrieval system to identify semantically related content.

Embeddings are an important part of semantic search in RAG.

## 7. What Is Vector Search?

Vector search finds information based on the similarity between numerical vectors.

In a RAG system:

1. The user's question is converted into an embedding.
2. The system compares it with stored document embeddings.
3. It identifies the most relevant vectors.
4. The corresponding document chunks are returned.

Common similarity methods include:

- Cosine Similarity
- Dot Product
- Euclidean Distance

The selected method depends on the embedding model and vector database configuration.

## 8. What Is Retrieval-Augmented Generation?

The name itself explains the process.

**Retrieval:** Find relevant information from an external knowledge source.

**Augmented:** Add the retrieved information to the model's context.

**Generation:** Use the LLM to generate a response.

Example:

```text
User Question:
"What is the company's work-from-home policy?"

          |
          v

Retrieval:
Find the relevant company policy document.

          |
          v

Augmentation:
Add the retrieved policy to the LLM prompt.

          |
          v

Generation:
LLM creates an answer based on the provided context.
```

## 9. Simple RAG Example

Suppose you build a PDF Question Answering application.

A user uploads a PDF containing 100 pages.

The user asks:

```text
What are the main responsibilities of a project manager?
```

Without RAG:

The LLM may not have access to the information in the uploaded PDF.

With RAG:

1. The application extracts text from the PDF.
2. It splits the text into smaller chunks.
3. It generates embeddings for the chunks.
4. It stores the embeddings in a vector database.
5. It converts the user's question into an embedding.
6. It retrieves relevant chunks.
7. It sends the question and retrieved context to the LLM.
8. The LLM generates an answer using the supplied information.

This allows the application to answer questions based on the uploaded document.

## 10. Advantages of RAG

- Provides access to external knowledge.
- Supports frequently updated information.
- Can work with private documents.
- Reduces dependence on information stored only during model training.
- Can provide source references when metadata is available.
- Avoids retraining the base LLM for every knowledge update.
- Supports document-based question answering.
- Can be integrated with different LLMs.

## 11. Limitations of RAG

RAG is useful, but it also has limitations.

### 1. Poor Retrieval Quality

If the system retrieves irrelevant information, the generated answer may be incorrect.

### 2. Poor Document Processing

Incorrect text extraction or chunking can reduce retrieval quality.

### 3. Embedding Limitations

An embedding model may not capture every important meaning or domain-specific relationship.

### 4. Context Window Limitations

The LLM has a maximum context capacity. Sending too many retrieved chunks can exceed the available token budget.

### 5. Additional Complexity

A RAG application requires multiple components, including document processing, embeddings, retrieval, storage, and generation.

### 6. Hallucinations

An LLM can still generate unsupported information, even when retrieved context is provided.

Therefore, retrieval quality, prompt design, source validation, and evaluation are important.

## 12. RAG vs Traditional LLM

| Feature | Traditional LLM | RAG-Based LLM |
|---|---|---|
| Knowledge source | Primarily learned during training | Model knowledge plus retrieved context |
| External documents | Not automatically available | Can retrieve from connected sources |
| Updated information | May require updated data or tools | Knowledge base can be updated and reindexed |
| Private documents | Not automatically accessible | Can use authorized private knowledge sources |
| Retrieval | Not necessarily included | Core part of the workflow |
| Source references | Not automatically provided | Can include retrieved source information |

## 13. Real-World Applications of RAG

RAG is used in many AI applications.

### 1. PDF Question Answering

Users upload PDF documents and ask questions about their contents.

### 2. Customer Support Assistants

Retrieve information from product manuals, FAQs, and support documentation.

### 3. Enterprise Knowledge Assistants

Answer employee questions using internal company documents.

### 4. Research Assistants

Search research papers and retrieve relevant information.

### 5. Legal Document Search

Find relevant information in contracts, policies, and legal documents.

### 6. Educational Assistants

Answer student questions using textbooks and learning materials.

### 7. Website Knowledge Assistants

Retrieve information from website content and generate answers.

## 14. RAG and Fine-Tuning

RAG and Fine-Tuning solve different problems.

| RAG | Fine-Tuning |
|---|---|
| Retrieves external information | Trains a model further |
| Supplies context at query time | Updates model parameters |
| Useful for changing knowledge | Useful for specialized behavior |
| Uses retrieval infrastructure | Uses training infrastructure |
| Does not normally retrain the base LLM | Requires additional model training |

RAG can also be combined with a fine-tuned model when an application needs both specialized behavior and external knowledge.

## 15. Important RAG Terminology

| Term | Meaning |
|---|---|
| RAG | Retrieval-Augmented Generation |
| Knowledge Base | Collection of information used by a RAG system |
| Document Loader | Component that reads documents |
| Chunking | Dividing documents into smaller sections |
| Embedding | Numerical representation of text |
| Embedding Model | Model that generates embeddings |
| Vector Database | Stores and searches vector representations |
| Retriever | Finds relevant document chunks |
| Similarity Search | Finds semantically similar vectors |
| Context | Information supplied to the LLM |
| LLM | Large Language Model |
| Indexing | Preparing and storing documents for retrieval |
| Generation | Producing the final response |

## 16. Common Interview Questions

**Q1. What is RAG?**

RAG stands for Retrieval-Augmented Generation. It is a technique that retrieves relevant external information and provides it to an LLM to generate an answer.

**Q2. Why do we need RAG?**

RAG helps LLM applications access external, private, and frequently updated information that may not be available in the model's training knowledge.

**Q3. What are the main stages of RAG?**

The two main stages are indexing and retrieval-generation.

**Q4. What is the role of embeddings in RAG?**

Embeddings convert text into numerical vectors that allow the system to search for semantically similar information.

**Q5. Why do we use a vector database?**

A vector database stores embeddings and supports similarity search to retrieve relevant information.

**Q6. What is chunking?**

Chunking divides large documents into smaller sections so that relevant information can be retrieved efficiently.

**Q7. What is a retriever?**

A retriever searches a knowledge source and returns relevant information based on a user's query.

**Q8. Can RAG eliminate hallucinations?**

No. RAG can help ground answers in external information, but it cannot guarantee that every generated answer is correct.

**Q9. What is the difference between indexing and retrieval?**

Indexing prepares and stores documents for searching. Retrieval finds relevant information when a user asks a question.

**Q10. Can RAG work with different LLMs?**

Yes. A RAG system can generally be integrated with different compatible LLMs.

## 17. Practice Exercises

1. Explain RAG in your own words.
2. Why is RAG useful for private company documents?
3. Explain the two main stages of a RAG system.
4. What is the purpose of document chunking?
5. Explain embeddings with a simple example.
6. What is the role of a vector database?
7. Explain how a RAG system answers a PDF-related question.
8. What are the main limitations of RAG?
9. Compare a traditional LLM application with a RAG application.
10. Draw a complete RAG architecture diagram.

## 18. Key Takeaways

- RAG stands for Retrieval-Augmented Generation.
- It combines information retrieval with LLM-based generation.
- A RAG system usually has indexing and retrieval-generation stages.
- Documents are processed and divided into chunks.
- Embedding models convert text into numerical vectors.
- Vector databases support semantic similarity search.
- Retrievers find relevant document chunks.
- LLMs use retrieved context to generate answers.
- RAG is useful for private and frequently updated knowledge.
- Retrieval quality is important for reliable RAG applications.

## 19. What's Next?

Now that we understand the basics of RAG, the next topic is **Python for RAG**.

We will explore the Python concepts and libraries commonly used to build RAG applications.

[Next: Python for RAG](python-for-rag.md)
