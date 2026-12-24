# Connecting an LLM with RAG

## 1. Introduction

RAG (Retrieval-Augmented Generation) combines information retrieval with Large Language Model (LLM) generation.

A vector database retrieves relevant information from documents, while an LLM uses that information to generate a natural-language answer.

Connecting an LLM with RAG means integrating the retrieval system with an LLM so that the model can answer questions using external knowledge.

**In simple words:**

- The retriever finds relevant information.
- The LLM understands the retrieved information.
- The LLM generates an answer using the available context.

### Example

Imagine building a PDF Question Answering application.

A user uploads a PDF containing information about Python and asks:

"What are the main features of Python?"

The RAG application:

1. Retrieves relevant chunks from the PDF.
2. Combines those chunks with the user's question.
3. Sends the prompt to an LLM.
4. Receives the generated response.
5. Displays the answer to the user.

---

## 2. Why Connect an LLM with RAG?

An LLM has knowledge learned during its training, but it does not automatically know the contents of every private document or database.

RAG allows an LLM to use external information at query time.

Benefits include:

- Answering questions from private documents.
- Accessing updated information from a knowledge base.
- Providing context-specific answers.
- Supporting document-based question answering.
- Providing source references for generated answers.
- Reducing reliance on information stored only in model parameters.

RAG does not guarantee that every answer will be correct. The quality of the answer depends on retrieval, context, prompt design, and the LLM.

---

## 3. Architecture: Connecting an LLM with RAG

The LLM is connected to the retrieval pipeline through a prompt.

### Complete Workflow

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
          Retrieve Relevant Chunks
                   |
                   v
             Retrieved Context
                   |
                   v
           Build Prompt Template
                   |
                   v
                LLM API
                   |
                   v
            Generated Answer
                   |
                   v
              User Interface
```

### Role of Each Component

| Component | Responsibility |
|---|---|
| User Query | Provides the question |
| Embedding Model | Converts the query into a vector |
| Vector Database | Stores and searches document embeddings |
| Retriever | Finds relevant document chunks |
| Prompt Template | Combines context and question |
| LLM | Generates the response |
| User Interface | Displays the answer |

---

## 4. What Is a Prompt Template in RAG?

A prompt template is a predefined structure used to send instructions, retrieved context, and the user's question to an LLM.

It tells the LLM how to use the retrieved information.

### Example Prompt Template

```text
You are a helpful AI assistant.

Answer the question using only the provided context.

If the answer is not available in the context,
say that you do not have enough information.

Context:
{context}

Question:
{question}

Answer:
```

Here:

- `{context}` represents retrieved document chunks.
- `{question}` represents the user's original question.

The application replaces these placeholders with actual values before sending the prompt to the LLM.

### Why Is Prompt Design Important?

Good prompt instructions can help:

- Keep answers relevant to retrieved information.
- Reduce unsupported claims.
- Encourage clear responses.
- Improve consistency.
- Control the answer format.

However, prompt instructions alone cannot guarantee that an LLM will always follow the retrieved context.

---

## 5. What Is an LLM API?

An API (Application Programming Interface) allows an application to communicate with an external service.

An LLM API allows a Python application to send prompts to a language model and receive generated responses.

Common LLM providers include:

- OpenAI
- Google Gemini
- Anthropic Claude
- Groq

The general process is:

1. Obtain an API key.
2. Install the provider's Python SDK.
3. Configure the API key securely.
4. Send the prompt to the model.
5. Receive the generated response.

**Important:** API keys should be stored in environment variables, not directly inside source code or public GitHub repositories.

---

## 6. Connecting an LLM with RAG Using Python

Let's build a simple example using:

- Python
- Sentence Transformers
- ChromaDB
- Groq API
- An LLM hosted by Groq

The application will:

1. Store sample documents in ChromaDB.
2. Generate document embeddings.
3. Accept a user's question.
4. Retrieve relevant document chunks.
5. Build a prompt.
6. Send the prompt to an LLM.
7. Display the generated answer.

### Step 1: Install Dependencies

```bash
pip install chromadb sentence-transformers groq python-dotenv
```

### Step 2: Create a Project Structure

```text
rag-project/
|
|-- main.py
|-- .env
|-- .gitignore
```

### Step 3: Configure the API Key

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholder with your actual API key.

Create a `.gitignore` file:

```gitignore
.env
__pycache__/
```

Never commit your `.env` file to GitHub.

### Step 4: Create the RAG Application

Create `main.py`:

```python
import os
import chromadb

from dotenv import load_dotenv
from groq import Groq
from sentence_transformers import SentenceTransformer

# Load environment variables
load_dotenv()

# Initialize Groq client
client = Groq(
    api_key=os.getenv("GROQ_API_KEY")
)

# Initialize embedding model
embedding_model = SentenceTransformer(
    "all-MiniLM-L6-v2"
)

# Create ChromaDB client
db_client = chromadb.Client()

# Create collection
collection = db_client.create_collection(
    name="rag_collection"
)

# Sample documents
documents = [
    "Python is a popular programming language.",
    "Machine learning uses algorithms to learn from data.",
    "Deep learning uses neural networks.",
    "RAG combines information retrieval with language generation."
]

# Generate document embeddings
document_embeddings = embedding_model.encode(
    documents
).tolist()

# Store documents
collection.add(
    ids=["1", "2", "3", "4"],
    documents=documents,
    embeddings=document_embeddings
)

# Function to retrieve relevant documents
def retrieve_documents(query):

    query_embedding = embedding_model.encode(
        query
    ).tolist()

    results = collection.query(
        query_embeddings=[query_embedding],
        n_results=2
    )

    return results["documents"][0]


# Function to generate an answer
def generate_answer(query, context):

    prompt = f"""
    You are a helpful AI assistant.

    Answer the question using the provided context.

    If the answer is not available in the context,
    say that you do not have enough information.

    Context:
    {context}

    Question:
    {query}

    Answer:
    """

    response = client.chat.completions.create(
        model="llama-3.3-70b-versatile",
        messages=[
            {
                "role": "user",
                "content": prompt
            }
        ],
        temperature=0.2
    )

    return response.choices[0].message.content


# Main RAG function
def rag_pipeline(query):

    # Retrieve relevant documents
    context = retrieve_documents(query)

    # Generate answer using LLM
    answer = generate_answer(
        query,
        "\n".join(context)
    )

    return answer


# Run application
if not os.getenv("GROQ_API_KEY"):
    raise ValueError("GROQ_API_KEY is missing.")

user_query = input("Ask a question: ")

answer = rag_pipeline(user_query)

print("\nGenerated Answer:")
print(answer)
```

**Note:** The example uses an in-memory ChromaDB collection, so the documents are indexed again whenever the script starts. The Groq model identifier is an example; check the provider's current model availability before running it.

---

## 7. Understanding the Code

Let's understand the important functions.

### 7.1 Loading the API Key

```python
load_dotenv()

client = Groq(
    api_key=os.getenv("GROQ_API_KEY")
)
```

This loads the API key from the `.env` file and initializes the Groq client.

### 7.2 Generating Document Embeddings

```python
document_embeddings = embedding_model.encode(
    documents
).tolist()
```

The embedding model converts each document into a numerical vector.

### 7.3 Storing Documents

```python
collection.add(
    ids=["1", "2", "3", "4"],
    documents=documents,
    embeddings=document_embeddings
)
```

ChromaDB stores the documents and their embeddings.

### 7.4 Retrieving Documents

```python
results = collection.query(
    query_embeddings=[query_embedding],
    n_results=2
)
```

This searches the vector database and returns the two most relevant documents.

### 7.5 Building the Prompt

```python
prompt = f"""
Context:
{context}

Question:
{query}
"""
```

This combines the retrieved information and user's question.

### 7.6 Calling the LLM

```python
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[
        {
            "role": "user",
            "content": prompt
        }
    ]
)
```

The application sends the prompt to the LLM API and receives a generated response.

### 7.7 Returning the Answer

```python
return response.choices[0].message.content
```

This extracts the generated text from the API response.

---

## 8. What Happens When a User Asks a Question?

Suppose the user enters:

```text
What is machine learning?
```

The application performs the following operations:

**Step 1: Query Embedding**

The question is converted into a vector.

**Step 2: Retrieval**

ChromaDB searches the stored embeddings.

**Step 3: Context Selection**

The most relevant document chunks are selected.

**Step 4: Prompt Creation**

The application combines the retrieved chunks with the original question.

**Step 5: LLM Request**

The prompt is sent to the Groq-hosted LLM.

**Step 6: Answer Generation**

The LLM generates a natural-language answer.

**Step 7: Display**

The application prints the generated answer.

This complete process is called a RAG pipeline.

---

## 9. RAG Without an LLM vs RAG With an LLM

| Feature | Retrieval Only | Retrieval + LLM |
|---|---|---|
| Document search | Yes | Yes |
| Embedding generation | Yes | Yes |
| Vector database | Yes | Yes |
| Natural-language answer | No, not by itself | Yes |
| Context-based generation | No | Yes |
| User-friendly responses | Limited | Yes |

Retrieval identifies useful information, while the LLM turns that information into a natural-language response.

---

## 10. Common Challenges

### 1. API Key Problems

An incorrect or missing API key can prevent the application from connecting to the LLM provider.

**Solution:** Check environment variables and provider authentication settings.

### 2. Model Availability

A model identifier may become unavailable or change over time.

**Solution:** Verify the currently supported model identifier in the provider's documentation.

### 3. Irrelevant Retrieved Context

The retriever may return chunks that do not answer the question.

**Solution:** Improve chunking, embeddings, retrieval settings, and reranking.

### 4. Hallucinations

An LLM may generate unsupported information even when context is provided.

**Solution:** Use clear grounding instructions, evaluate responses, and validate important outputs.

### 5. Large Context

Sending too many chunks can increase token usage and latency.

**Solution:** Select relevant chunks and manage the context size.

### 6. API Rate Limits

An LLM provider may limit the number of requests or tokens.

**Solution:** Implement retries, backoff, and appropriate request handling.

### 7. Sensitive Information

Retrieved documents may contain private information.

**Solution:** Enforce authentication, authorization, and access controls before retrieval and generation.

---

## 11. Best Practices

- Store API keys in environment variables.
- Use an appropriate embedding model.
- Keep document and query embeddings compatible.
- Retrieve relevant chunks before calling the LLM.
- Use clear prompt instructions.
- Avoid sending unnecessary context.
- Handle API errors and rate limits.
- Validate model responses.
- Preserve document source information.
- Monitor token usage and response latency.
- Protect private documents with access controls.

---

## 12. Interview Questions

**Q1. How do you connect an LLM with RAG?**

Retrieve relevant document chunks, combine them with the user's question in a prompt, and send that prompt to an LLM.

**Q2. What is the role of an LLM in RAG?**

The LLM generates a natural-language response using the retrieved context and the user's question.

**Q3. What is a prompt template?**

A prompt template is a predefined structure containing instructions and placeholders for retrieved context and user questions.

**Q4. Why do we need an LLM API?**

An LLM API allows an application to communicate with a hosted language model and receive generated responses.

**Q5. What is the difference between a retriever and an LLM?**

A retriever searches the knowledge base for relevant information, while an LLM generates a response using that information.

**Q6. Does the LLM store the retrieved documents permanently?**

Not necessarily. In a typical RAG request, retrieved information is included in the prompt for that request. Persistent storage is handled separately.

**Q7. Can RAG work without an LLM?**

A retrieval system can work without an LLM, but it will not perform LLM-based answer generation.

**Q8. How can we reduce hallucinations in RAG?**

Use relevant context, clear grounding instructions, retrieval evaluation, and answer validation. These measures reduce risk but cannot eliminate hallucinations.

**Q9. Why should API keys not be stored in source code?**

Hardcoded API keys can be exposed when code is shared or uploaded publicly. Environment variables and secret-management systems help protect them.

**Q10. What happens if the retriever returns irrelevant documents?**

The LLM may generate an incorrect or irrelevant response. Retrieval quality should be improved before generation.

---

## 13. Key Takeaways

- RAG connects external knowledge with an LLM.
- The retriever finds relevant document chunks.
- A prompt template combines the retrieved context and user question.
- An LLM API sends the prompt to a language model.
- The LLM generates a natural-language answer.
- API keys must be protected.
- Retrieval quality directly affects answer quality.
- Prompt instructions help ground responses but do not guarantee correctness.
- Error handling, security, and evaluation are important in real applications.

**Next Topic:** Building a Basic RAG Application

**Next File:** `building-basic-rag.md`
