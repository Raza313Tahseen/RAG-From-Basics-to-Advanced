# RAG Architecture

## 1. What Is RAG Architecture?

RAG (Retrieval-Augmented Generation) architecture describes how different components work together to retrieve relevant information from external data sources and use it to generate accurate, context-aware answers.

RAG combines two main capabilities:

- **Retrieval:** Finds relevant information from documents or databases.
- **Generation:** Uses a Large Language Model (LLM) to generate an answer using the retrieved information.

Instead of depending only on the knowledge learned during training, an LLM can use external information provided at query time.

### Example

Imagine building a PDF Question Answering application.

A user uploads a PDF containing information about machine learning and asks:

"What is supervised learning?"

The RAG system:

1. Reads the PDF.
2. Extracts and splits its content into chunks.
3. Converts the chunks into embeddings.
4. Stores the embeddings in a vector database.
5. Converts the user's question into an embedding.
6. Retrieves relevant chunks.
7. Sends the retrieved information to an LLM.
8. Generates an answer based on the available context.

---

## 2. Main Components of RAG Architecture

A typical RAG system contains the following components:

| Component | Purpose |
|---|---|
| Data Sources | Provide external information |
| Document Loader | Loads documents |
| Document Parser | Extracts text from documents |
| Text Splitter | Divides documents into chunks |
| Embedding Model | Converts text into vectors |
| Vector Database | Stores embeddings and associated data |
| Retriever | Finds relevant document chunks |
| Prompt Template | Combines the question and retrieved context |
| LLM | Generates the final answer |
| Application Interface | Allows users to interact with the system |

Each component performs a specific task in the RAG pipeline.

---

## 3. Two Main Pipelines in RAG

RAG architecture is generally divided into two major pipelines:

1. Indexing Pipeline
2. Retrieval and Generation Pipeline

### 3.1 Indexing Pipeline

The indexing pipeline prepares external documents so that they can be searched efficiently.

It usually runs before users submit questions.

**Workflow:**

```text
       External Data Sources
                |
                v
         Document Loading
                |
                v
         Document Parsing
                |
                v
           Text Chunking
                |
                v
       Generate Embeddings
                |
                v
        Vector Database
```

#### Step 1: Data Sources

Information can come from:

- PDF files
- Word documents
- Text files
- Websites
- Databases
- Internal company documents
- Knowledge bases

#### Step 2: Document Loading

The system loads documents from different sources.

For example, a PDF loader reads PDF files and makes their content available for processing.

#### Step 3: Document Parsing

The system extracts useful information from the loaded documents.

For example:

- Extracting text from PDF files.
- Reading tables.
- Extracting content from HTML pages.
- Processing document structure.

#### Step 4: Text Chunking

Large documents are divided into smaller pieces called chunks.

Chunking helps the retrieval system find specific information instead of processing an entire document.

#### Step 5: Generate Embeddings

An embedding model converts each chunk into a numerical vector.

These vectors represent useful semantic information about the text.

#### Step 6: Store in Vector Database

The system stores the embeddings along with their associated text and metadata.

Examples:

- ChromaDB
- FAISS
- Pinecone

After indexing, the documents are ready for retrieval.

---

### 3.2 Retrieval and Generation Pipeline

This pipeline runs when a user submits a question.

**Workflow:**

```text
          User Question
                |
                v
       Generate Query Embedding
                |
                v
        Similarity Search
                |
                v
        Retrieve Top-K Chunks
                |
                v
       Build Contextual Prompt
                |
                v
          LLM Generation
                |
                v
         Final Answer
```

#### Step 1: User Question

The user submits a question through the application.

Example:

"What is the difference between supervised and unsupervised learning?"

#### Step 2: Generate Query Embedding

The embedding model converts the question into a vector representation.

The query embedding must be compatible with the document embeddings stored in the vector database.

#### Step 3: Similarity Search

The system compares the query embedding with stored document embeddings.

It identifies chunks that are semantically related to the question.

#### Step 4: Retrieve Top-K Chunks

The retriever selects the most relevant chunks.

For example, if K = 3, it retrieves the three highest-ranked results.

#### Step 5: Build Contextual Prompt

The retrieved chunks are combined with the user's question.

Example prompt:

```text
You are a helpful AI assistant.

Answer the question using the provided context.

Context:
Supervised learning uses labeled data.
Unsupervised learning works with unlabeled data.

Question:
What is the difference between supervised
and unsupervised learning?

Answer:
```

#### Step 6: LLM Generation

The LLM reads the question and retrieved context and generates a response.

Examples of LLMs include:

- GPT models
- Gemini
- Llama
- Claude
- Groq-hosted models

#### Step 7: Final Answer

The application displays the generated answer to the user.

A well-designed RAG application can also provide source references so users can verify the information.

---

## 4. Complete RAG Architecture Diagram

The following diagram combines both pipelines.

```text
                 INDEXING PIPELINE
                 -----------------

              External Documents
                       |
                       v
                Document Loader
                       |
                       v
                Document Parser
                       |
                       v
                  Text Chunking
                       |
                       v
                Embedding Model
                       |
                       v
                Vector Database
                       |
                       |
                       v
                 RETRIEVAL PIPELINE
                 ------------------

                   User Question
                       |
                       v
                Query Embedding
                       |
                       v
                Similarity Search
                       |
                       v
                Retrieve Top-K
                       |
                       v
                 Retrieved Chunks
                       |
                       v
                 Prompt Template
                       |
                       v
                    LLM Model
                       |
                       v
                  Final Answer
```

**Important:** The indexing pipeline generally runs when documents are added or updated. The retrieval pipeline runs whenever a user asks a question.

---

## 5. Role of Each Component in Detail

### 5.1 Document Loader

A document loader connects the application to external data sources.

Examples:

- PDF loaders
- CSV loaders
- Web loaders
- Database connectors

### 5.2 Text Splitter

A text splitter divides large documents into smaller chunks.

Common strategies include:

- Fixed-size chunking
- Recursive character splitting
- Sentence-based chunking
- Semantic chunking

### 5.3 Embedding Model

An embedding model converts text into numerical vectors.

Examples:

- Sentence Transformers
- OpenAI embedding models
- Google embedding models
- Hugging Face embedding models

### 5.4 Vector Database

A vector database stores and searches embeddings.

It may also store:

- Original text
- Document IDs
- Metadata
- Source information

### 5.5 Retriever

The retriever searches the vector database and returns relevant document chunks.

It may use:

- Similarity search
- Maximum Marginal Relevance (MMR)
- Metadata filtering
- Hybrid search

### 5.6 Prompt Template

The prompt template combines retrieved context with the user's question.

It provides instructions to the LLM about how to use the context.

### 5.7 LLM

The LLM processes the prompt and generates the final response.

The quality of the response depends on several factors, including the retrieved context, prompt instructions, and model capabilities.

---

## 6. Simple RAG Architecture Using Python

We can understand the basic RAG workflow with a simplified Python example.

This example uses:

- Python
- Sentence Transformers
- ChromaDB
- A simulated LLM response

### Install Dependencies

```bash
pip install sentence-transformers chromadb
```

### Python Code

```python
import chromadb
from sentence_transformers import SentenceTransformer

# Initialize embedding model
model = SentenceTransformer(
    "all-MiniLM-L6-v2"
)

# Create ChromaDB client
client = chromadb.Client()

# Create collection
collection = client.create_collection(
    name="rag_documents"
)

# Sample documents
documents = [
    "Python is a popular programming language.",
    "Machine learning uses algorithms to learn from data.",
    "Deep learning uses neural networks.",
    "RAG combines information retrieval with text generation."
]

# Generate document embeddings
embeddings = model.encode(documents).tolist()

# Store documents and embeddings
collection.add(
    ids=["1", "2", "3", "4"],
    documents=documents,
    embeddings=embeddings
)

# User question
query = "What is machine learning?"

# Generate query embedding
query_embedding = model.encode(query).tolist()

# Retrieve relevant documents
results = collection.query(
    query_embeddings=[query_embedding],
    n_results=2
)

# Display retrieved context
retrieved_documents = results["documents"][0]

print("Retrieved Context:")

for document in retrieved_documents:
    print("-", document)

# Simulated generation step
print("\nGenerated Answer:")
print(
    "Machine learning is a field that uses "
    "algorithms to learn from data."
)
```

**Note:** This example demonstrates document embedding and retrieval. The final answer is hardcoded to simulate the generation step. A complete RAG application would send the retrieved context and user question to an actual LLM.

---

## 7. RAG Architecture vs Traditional LLM Architecture

| Feature | Traditional LLM | RAG |
|---|---|---|
| External knowledge retrieval | Not built into the basic workflow | Yes |
| Uses retrieved documents | No | Yes |
| Knowledge updates | Often require updated training or other integration | Documents can be re-indexed |
| Private document access | Requires additional integration | Can retrieve authorized documents |
| Response context | Primarily prompt and model knowledge | Prompt, model knowledge, and retrieved context |
| Main components | Prompt and LLM | Retrieval system and LLM |

RAG does not automatically make every answer correct. It can still retrieve irrelevant information or generate unsupported responses.

---

## 8. Advantages of RAG Architecture

### 1. Access to External Knowledge

RAG allows an LLM to use information from external documents.

### 2. Updated Information

Documents can be updated and re-indexed without retraining the entire LLM.

### 3. Private Knowledge Bases

Organizations can build applications that retrieve information from authorized internal documents.

### 4. Better Context

Relevant document chunks provide additional context for answering questions.

### 5. Source References

RAG applications can provide document references to help users verify answers.

### 6. Flexible Integration

RAG can work with different embedding models, vector databases, and LLM providers.

---

## 9. Challenges in RAG Architecture

### 1. Poor Document Quality

Incorrect, outdated, or incomplete documents can lead to poor answers.

### 2. Poor Chunking Strategy

Bad chunk sizes can remove important context or make retrieval less relevant.

### 3. Retrieval Errors

The system may retrieve unrelated chunks.

### 4. Hallucinations

An LLM may generate information that is not supported by the retrieved context.

### 5. Latency

Document retrieval, embedding generation, and LLM generation can increase response time.

### 6. Security

Private documents must be protected using authentication, authorization, and appropriate access controls.

### 7. Large Document Collections

Large knowledge bases require efficient indexing, retrieval, and storage strategies.

---

## 10. Basic RAG vs Advanced RAG

### Basic RAG

Basic RAG generally follows this process:

1. Load documents.
2. Split documents into chunks.
3. Generate embeddings.
4. Store embeddings.
5. Retrieve relevant chunks.
6. Send context to the LLM.
7. Generate an answer.

### Advanced RAG

Advanced RAG introduces additional techniques to improve retrieval and generation quality.

Examples include:

- Query transformation
- Hybrid search
- Reranking
- Multi-query retrieval
- Contextual retrieval
- Parent-child retrieval
- Knowledge graph retrieval

These techniques help address limitations in basic retrieval pipelines.

---

## 11. When Should We Use RAG?

RAG is useful when an application needs to answer questions using external or domain-specific information.

Common use cases:

| Use Case | Example |
|---|---|
| PDF Question Answering | Ask questions about uploaded PDFs |
| Customer Support | Retrieve answers from product documentation |
| Company Knowledge Assistant | Search internal company documents |
| Research Assistant | Retrieve relevant research papers |
| Educational Assistant | Answer questions from study materials |
| Legal Document Search | Find relevant information in legal documents |
| Healthcare Information Assistant | Retrieve information from approved medical documents |

For sensitive applications, access controls and expert review are important.

---

## 12. Interview Questions

**Q1. What is RAG architecture?**

RAG architecture combines information retrieval and LLM-based generation to produce answers using external information.

**Q2. What are the two main pipelines in RAG?**

The two main pipelines are the indexing pipeline and the retrieval and generation pipeline.

**Q3. What happens during indexing?**

Documents are loaded, parsed, split into chunks, converted into embeddings, and stored in a vector database.

**Q4. What happens during retrieval?**

The user's query is converted into an embedding, similar document chunks are retrieved, and the results are provided to the LLM as context.

**Q5. What is the role of a vector database?**

It stores embeddings and associated information and supports efficient vector similarity search.

**Q6. What is the role of an embedding model?**

It converts text into numerical vectors that represent semantic information.

**Q7. Does RAG require fine-tuning?**

No. A basic RAG system can work with a pretrained LLM without fine-tuning.

**Q8. Can RAG reduce hallucinations?**

RAG can reduce unsupported answers by providing relevant context, but it cannot eliminate hallucinations completely.

**Q9. What is the difference between indexing and retrieval?**

Indexing prepares and stores documents for searching. Retrieval finds relevant information when a user submits a query.

**Q10. What is the role of an LLM in RAG?**

The LLM uses the retrieved context and user question to generate a natural-language response.

---

## 13. Key Takeaways

- RAG combines information retrieval with LLM-based generation.
- RAG architecture has two main pipelines: indexing and retrieval.
- The indexing pipeline prepares documents and stores embeddings.
- The retrieval pipeline finds relevant chunks for a user's question.
- Embedding models convert text into vectors.
- Vector databases store and search those vectors.
- Retrievers select relevant context.
- LLMs generate answers using the retrieved context.
- Advanced RAG techniques improve retrieval and answer quality.

**Next Topic:** RAG Indexing Pipeline

**Next File:** `rag-indexing-pipeline.md`
