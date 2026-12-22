# RAG: From Basics to Advanced

A complete beginner-to-advanced learning resource for understanding and building **Retrieval-Augmented Generation (RAG)** applications using Python, Large Language Models (LLMs), Embeddings, and Vector Databases.

This repository is designed for students, beginners, AI/ML engineers, and developers who want to learn RAG concepts step by step, with practical examples and hands-on projects.

---

## What Is RAG?

**Retrieval-Augmented Generation (RAG)** is an AI architecture that combines information retrieval with Large Language Models (LLMs).

Instead of relying only on the knowledge learned during model training, a RAG system retrieves relevant information from external knowledge sources and provides that information to an LLM as context.

The LLM then generates an answer based on the retrieved information.

### How RAG Works

```text
             User Question
                   |
                   v
          Query Processing
                   |
                   v
          Retrieve Relevant
              Documents
                   |
                   v
          Retrieved Context
                   |
                   v
           Large Language
              Model
                   |
                   v
           Generated Answer
```

---

## Learning Roadmap

This repository follows a structured learning path, starting with AI fundamentals and gradually moving toward advanced RAG systems.

### 1. AI Fundamentals

Understand the basic concepts behind Artificial Intelligence and Generative AI.

- [What Is Artificial Intelligence?](what-is-ai.md)
- [What Is Generative AI?](what-is-generative-ai.md)
- [What Are Large Language Models (LLMs)?](what-are-llms.md)
- [Tokens and Context Window](tokens-and-context-window.md)
- [What Is RAG?](what-is-rag.md)
- [RAG vs Fine-Tuning](rag-vs-fine-tuning.md)

### 2. Python and NLP Fundamentals

Learn the Python and Natural Language Processing concepts required to build RAG applications.

- Python for RAG
- Text Processing
- Natural Language Processing
- Text Tokenization
- Text Cleaning and Normalization

### 3. Embeddings

Understand how text is converted into numerical representations.

- What Are Embeddings?
- How Text Embeddings Work
- Semantic Similarity
- Cosine Similarity
- Embedding Models
- Sentence Transformers

### 4. Document Processing

Learn how documents are prepared before being stored and retrieved.

- Document Loading
- Document Parsing
- Text Splitting
- Chunking Strategies
- Metadata Extraction
- Overlapping Chunks

### 5. Vector Databases

Understand how vector databases store and retrieve embeddings.

- What Are Vector Databases?
- ChromaDB
- FAISS
- Pinecone
- Similarity Search
- Metadata Filtering

### 6. Basic RAG

Build your first RAG application.

- RAG Architecture
- Indexing Pipeline
- Retrieval Pipeline
- Connecting an LLM
- Building a Simple RAG Application

### 7. Intermediate RAG

Improve retrieval quality and response generation.

- Query Transformation
- Hybrid Search
- Reranking
- Metadata Filtering
- Multi-Query Retrieval
- Contextual Retrieval

### 8. Advanced RAG

Explore advanced retrieval and generation techniques.

- Parent-Child Retrieval
- HyDE
- Self-Query Retrieval
- Context Compression
- Advanced Chunking
- Knowledge Graph RAG

### 9. Agentic RAG

Learn how AI agents can make retrieval and reasoning more flexible.

- What Is Agentic RAG?
- AI Agents and Tools
- Agentic Retrieval
- Query Planning
- Tool Calling
- Multi-Agent RAG
- LangGraph

### 10. RAG Evaluation

Learn how to measure the quality of RAG applications.

- Retrieval Evaluation
- Generation Evaluation
- Faithfulness
- Answer Relevance
- Context Precision
- Context Recall
- RAGAS

### 11. Production RAG

Understand how to prepare RAG applications for real-world use.

- FastAPI Integration
- Database Management
- Authentication and Security
- Logging and Monitoring
- Caching
- Deployment
- Performance Optimization

### 12. RAG Projects and Interview Preparation

Apply your knowledge through projects and prepare for technical interviews.

- Basic Document Q&A System
- PDF Chat Application
- Website Knowledge Assistant
- Multi-Document RAG System
- Advanced Agentic RAG Application
- RAG Interview Questions

---

## Technologies and Tools

The repository will cover the following technologies and tools:

| Category | Technologies |
|---|---|
| Programming | Python |
| AI Models | OpenAI, Gemini, Groq |
| LLM Frameworks | LangChain, LangGraph |
| Embeddings | Sentence Transformers |
| Vector Databases | ChromaDB, FAISS, Pinecone |
| Backend | FastAPI |
| Evaluation | RAGAS |
| Development | VS Code, Git, GitHub |

*These tools are learning references; individual examples may use different technologies.*

---

## Learning Objectives

By completing this repository, you should be able to:

- Understand the fundamentals of AI, Generative AI, and LLMs.
- Explain how RAG architecture works.
- Understand embeddings and semantic search.
- Process and chunk different document types.
- Work with vector databases.
- Build basic and advanced RAG applications.
- Implement retrieval strategies and reranking.
- Understand Agentic RAG workflows.
- Evaluate RAG application performance.
- Develop practical RAG projects.

---

## How to Use This Repository

1. Start with the AI fundamentals.
2. Read each topic in the recommended order.
3. Understand the concepts before moving to the next topic.
4. Practice the examples using Python.
5. Build projects as you progress.
6. Review the interview questions to test your understanding.

Each topic is maintained in a separate Markdown file so that it is easy to read, understand, and revisit.

---

## Who Is This Repository For?

- Beginners interested in Artificial Intelligence.
- Students learning Generative AI and LLMs.
- Python developers exploring AI applications.
- AI/ML engineers learning RAG.
- Developers interested in building AI-powered applications.

---

## Contribution

This is a learning-focused repository.

Suggestions, corrections, and contributions that improve the explanations, examples, and practical implementations are welcome.

---

## Author

**Tahseen Raza**

- GitHub: [Raza313Tahseen](https://github.com/Raza313Tahseen)
- LinkedIn: [Tahseen Raza](https://linkedin.com/in/tahseen-raza-669937216)

---

**Learning Goal:** Understand RAG from the fundamentals and gradually develop the skills required to build reliable, practical, and production-oriented RAG applications.

Happy Learning! 🚀
