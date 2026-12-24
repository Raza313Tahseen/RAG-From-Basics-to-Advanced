# Embedding Models

## 1. What Are Embedding Models?

Embedding models are machine learning models that convert text, images, or other data into numerical vectors called **embeddings**.

These vectors represent the meaning and relationships of the input data.

In Natural Language Processing (NLP), embedding models are commonly used to convert sentences, paragraphs, and documents into numerical representations.

For example:

```text
Input:
"Machine learning is a branch of artificial intelligence."

        |
        v

Embedding Model

        |
        v

Output:
[0.21, -0.45, 0.78, 0.12, ...]
```

The output is a numerical vector that captures information about the input text.

## 2. Why Do We Need Embedding Models?

Computers work with numerical data, but human language consists of words and sentences.

Embedding models help convert language into a format that machine learning systems can process.

They are useful for:

- Semantic search.
- Document retrieval.
- Text similarity.
- Recommendation systems.
- Question-answering applications.
- Retrieval-Augmented Generation (RAG).
- Clustering and classification.

For example, consider these sentences:

```text
Sentence 1: I love learning artificial intelligence.

Sentence 2: I enjoy studying AI.
```

Although the words are different, their meanings are similar.

A good embedding model can generate vectors that are close together in the embedding space.

## 3. How Do Embedding Models Work?

An embedding model takes text as input and produces a numerical vector.

A simplified workflow:

```text
Input Text
    |
    v
Tokenization
    |
    v
Token IDs
    |
    v
Embedding Model
    |
    v
Numerical Vector
    |
    v
Embedding Output
```

### Step 1: Input Text

The model receives a sentence or document.

```text
Artificial intelligence is changing technology.
```

### Step 2: Tokenization

The text is divided into smaller units called tokens.

### Step 3: Token IDs

Tokens are converted into numerical IDs that the model can process.

### Step 4: Model Processing

The embedding model processes the token representations and captures contextual and semantic information.

### Step 5: Embedding Output

The model produces a numerical vector representing the input text.

The vector can then be stored and compared with other vectors.

## 4. Types of Embedding Models

Embedding models can be grouped into different categories based on their architecture and purpose.

### 4.1 Word Embedding Models

Word embedding models generate numerical representations of individual words.

Popular examples include:

- Word2Vec
- GloVe
- FastText

Example:

```text
king  → [0.21, 0.45, 0.67]
queen → [0.19, 0.43, 0.65]
apple → [0.82, 0.14, 0.31]
```

Similar words may have similar vector representations.

### 4.2 Sentence Embedding Models

Sentence embedding models convert complete sentences into vectors.

Example:

```text
"I enjoy programming."

        |
        v

Sentence Embedding Model

        |
        v

[0.23, 0.45, 0.67, ...]
```

They are useful for:

- Sentence similarity.
- Semantic search.
- Question matching.
- Document retrieval.

### 4.3 Document Embedding Models

Document embedding models generate vector representations for larger text inputs, such as paragraphs or documents.

They are useful for:

- Document search.
- Knowledge retrieval.
- Document classification.
- RAG applications.

Long documents may need to be divided into smaller chunks before embedding.

### 4.4 Multimodal Embedding Models

Multimodal embedding models can represent different types of data, such as text and images, in compatible embedding spaces.

For example, some models can generate embeddings for an image and its textual description that can be compared.

They are useful for:

- Image search.
- Text-to-image retrieval.
- Cross-modal search.
- Multimodal AI applications.

## 5. Popular Embedding Models

Several embedding models are available for NLP and semantic search.

| Model | Provider / Organization | Common Use |
|---|---|---|
| all-MiniLM-L6-v2 | Sentence Transformers | Sentence similarity |
| all-mpnet-base-v2 | Sentence Transformers | Semantic search |
| BGE | BAAI | Retrieval and search |
| E5 | Microsoft Research | Text embeddings |
| GTE | Alibaba | Text representation and retrieval |
| text-embedding-3-small | OpenAI | Text embeddings |
| text-embedding-3-large | OpenAI | High-quality text embeddings |

The best model depends on the application, quality requirements, speed, cost, and deployment constraints.

## 6. What Is Sentence Transformers?

Sentence Transformers is a Python library used to generate sentence and text embeddings.

It provides pretrained models that can convert text into vectors.

It is commonly used for:

- Semantic search.
- Sentence similarity.
- Clustering.
- Information retrieval.
- RAG applications.

Install the library:

```bash
pip install sentence-transformers
```

### Example: Generate Text Embeddings

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

sentences = [
    "I love machine learning.",
    "Artificial intelligence is interesting.",
    "I enjoy playing football."
]

embeddings = model.encode(sentences)

print(embeddings.shape)
```

The model generates one embedding for each sentence.

The exact vector dimensions depend on the selected model.

## 7. Comparing Embeddings

After generating embeddings, we can compare them using cosine similarity.

Example:

```python
from sentence_transformers import SentenceTransformer
from sentence_transformers.util import cos_sim

model = SentenceTransformer("all-MiniLM-L6-v2")

sentences = [
    "I love machine learning.",
    "I enjoy studying artificial intelligence."
]

embeddings = model.encode(sentences)

similarity = cos_sim(
    embeddings[0],
    embeddings[1]
)

print("Similarity:", similarity.item())
```

The result is a similarity score indicating how closely the two vectors point in the same direction.

## 8. How to Choose an Embedding Model?

Choosing the correct embedding model is important for building an effective search or RAG system.

Consider the following factors:

### 1. Accuracy

The model should retrieve relevant information for your specific task.

### 2. Speed

A smaller model may generate embeddings faster and require fewer resources.

### 3. Cost

Hosted embedding APIs may charge based on usage. Local models may reduce API costs but require computing resources.

### 4. Vector Dimensions

Different models produce vectors with different dimensions.

For example, a model may generate 384-dimensional or 768-dimensional embeddings.

The vector database must support the selected dimension.

### 5. Language Support

Choose a model that supports the languages used in your documents and queries.

### 6. Context Length

Check how much text the model can process in one input.

Long documents may need chunking before embedding.

### 7. Retrieval Performance

Evaluate models using representative queries and documents. Compare retrieval metrics such as Recall@K and ranking quality.

## 9. Embedding Models in RAG

Embedding models are an important component of a RAG pipeline.

They convert document chunks and user queries into numerical vectors.

A simplified workflow:

```text
          DOCUMENTS
              |
              v
        Text Chunking
              |
              v
       Embedding Model
              |
              v
      Document Embeddings
              |
              v
        Vector Database
              |
              |
USER QUERY   |
    |        |
    v        |
Embedding Model
    |
    v
Query Embedding
    |
    v
Vector Similarity Search
    |
    v
Retrieve Relevant Chunks
    |
    v
Send Context to LLM
    |
    v
Generate Answer
```

### Example

Suppose a user asks:

```text
What is supervised learning?
```

The RAG system:

1. Converts the question into an embedding.
2. Searches document embeddings in the vector database.
3. Retrieves relevant document chunks.
4. Sends the retrieved context to the LLM.
5. Generates an answer based on the available context.

Without an embedding model, a typical dense-vector semantic retrieval pipeline cannot perform this embedding-based search.

## 10. Embedding Models vs LLMs

Embedding models and Large Language Models (LLMs) serve different purposes.

| Embedding Models | LLMs |
|---|---|
| Convert data into vectors | Generate and process language |
| Used for semantic search | Used for text generation |
| Produce numerical embeddings | Produce text or other outputs |
| Help retrieve relevant information | Help answer questions |
| Commonly used in RAG retrieval | Commonly used in RAG generation |

In a RAG application, an embedding model retrieves relevant information, while an LLM uses that information to generate a response.

## 11. Common Challenges

### 1. Poor Embedding Quality

An embedding model may not understand domain-specific language well.

### 2. Wrong Model Selection

A model designed for general sentence similarity may not perform best for a specialized retrieval task.

### 3. Different Vector Dimensions

Vectors generated by models with different dimensions cannot be directly stored together in a fixed-dimension vector collection.

### 4. Long Documents

Some models have input-length limits. Large documents need suitable chunking.

### 5. Retrieval Errors

Similar vectors do not always represent relevant information.

Retrieval quality should be evaluated using real queries and documents.

## 12. Interview Questions

**Q1. What is an embedding model?**

An embedding model converts text or other data into numerical vectors that represent semantic or contextual information.

**Q2. Why are embedding models used in RAG?**

They convert document chunks and user queries into vectors so that relevant information can be retrieved using similarity search.

**Q3. What is Sentence Transformers?**

Sentence Transformers is a Python library that provides pretrained models for generating sentence and text embeddings.

**Q4. Name some popular embedding models.**

Examples include BGE, E5, GTE, all-MiniLM-L6-v2, and OpenAI text embedding models.

**Q5. What is the difference between word embeddings and sentence embeddings?**

Word embeddings represent individual words, while sentence embeddings represent complete sentences.

**Q6. What is a multimodal embedding model?**

It creates compatible vector representations for different data types, such as text and images.

**Q7. How do you choose an embedding model?**

Consider accuracy, speed, cost, language support, vector dimensions, context length, and retrieval performance.

**Q8. Can we use different embedding models for documents and queries?**

Generally, documents and queries should use the same compatible embedding model and embedding space. Some retrieval systems support specially trained query and document encoders, but they must be designed to work together.

## 13. Practice Exercises

1. Explain what an embedding model does.
2. What is the difference between word and sentence embeddings?
3. Research Word2Vec, GloVe, and FastText.
4. Install Sentence Transformers and generate embeddings for three sentences.
5. Compare two sentence embeddings using cosine similarity.
6. Research BGE and E5 embedding models.
7. Explain how embedding models work in a RAG system.

## 14. Key Takeaways

- Embedding models convert text and other data into numerical vectors.
- They help machines work with semantic information.
- Word, sentence, document, and multimodal embeddings serve different purposes.
- Sentence Transformers provides pretrained embedding models.
- BGE, E5, GTE, and OpenAI provide popular embedding options.
- Embedding models are essential to dense-vector retrieval in many RAG systems.
- Model selection should be based on actual retrieval performance and application requirements.

---

**Next Topic:** Document Loading
