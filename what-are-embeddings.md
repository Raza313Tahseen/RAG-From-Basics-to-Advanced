# What Are Embeddings in AI?

## 1. Introduction

**Embeddings are numerical representations of data, such as text, images, audio, or other information, in the form of vectors.**

In Natural Language Processing (NLP), embeddings convert words, sentences, or documents into numerical vectors that machine learning models can process.

Embeddings help computers identify relationships and similarities between different pieces of information.

### Simple Example

Consider these sentences:

- "I love programming."
- "I enjoy coding."
- "The weather is sunny."

The first two sentences have similar meanings, even though they use different words.

An embedding model can convert these sentences into numerical vectors that capture aspects of their meaning.

The vectors for the first two sentences may be closer together than the vector for the third sentence.

This makes embeddings useful for semantic search and RAG applications.

## 2. Why Do We Need Embeddings?

Computers work with numerical data, but humans communicate using natural language.

For example:

```text
How can I learn Python?
```

An embedding model converts this text into a numerical vector.

Illustrative output:

```python
[0.21, -0.45, 0.78, 0.12, -0.33]
```

These numbers are only an example. Real embedding vectors usually contain many more dimensions.

Embeddings help computers:

- Represent text numerically.
- Identify semantic similarities.
- Find related documents.
- Perform semantic search.
- Group similar information.
- Retrieve relevant content.
- Support recommendation systems.
- Build RAG applications.

## 3. What Is a Vector?

A vector is an ordered collection of numerical values.

Example:

```python
vector = [0.2, 0.5, 0.8, 0.1]
```

This vector contains four numerical dimensions.

In machine learning, vectors represent data in a mathematical space.

An embedding is a vector produced by an embedding model to represent information.

### Simple Representation

<escape>
Text: "I love Python"
        |
        v
  Embedding Model
        |
        v
[0.21, 0.45, 0.78, 0.12]
</escape>

The resulting vector can be used for mathematical comparisons and retrieval.

## 4. How Do Embeddings Work?

Embeddings are generated using trained machine learning models.

A simplified workflow:

1. Provide text to an embedding model.
2. The model processes the text.
3. The model generates a numerical vector.
4. The vector represents information learned from the text.
5. Compare vectors to identify similarities or relationships.

### Example

Input sentences:

```text
Sentence 1: I love machine learning.
Sentence 2: I enjoy learning about AI.
Sentence 3: I like eating pizza.
```

An embedding model generates a vector for each sentence.

Illustrative vectors:

```python
embedding_1 = [0.2, 0.8, 0.5, 0.1]
embedding_2 = [0.3, 0.7, 0.6, 0.2]
embedding_3 = [0.9, 0.1, 0.2, 0.8]
```

The first two vectors may be more similar because their sentences discuss related topics.

**Important:** These vectors are illustrative, not actual model-generated embeddings.

## 5. Semantic Similarity

Semantic similarity measures how closely two pieces of text are related in meaning.

Consider:

**Sentence A:** "How can I purchase a laptop?"

**Sentence B:** "Where can I buy a computer?"

The words are different, but their meanings are similar.

A keyword-based search may not recognize the relationship as effectively as semantic search.

An embedding model can represent the meaning of these sentences and help identify their similarity.

### Another Example

| Sentence | Meaning |
|---|---|
| I love programming. | Enjoys coding |
| I enjoy software development. | Enjoys coding |
| I like playing football. | Sports interest |

The first two sentences are semantically related.

## 6. Types of Embeddings

Different types of embeddings are used for different kinds of data.

### 6.1 Word Embeddings

Word embeddings represent individual words as numerical vectors.

Examples of word embedding techniques:

- Word2Vec
- GloVe
- FastText

Words with related meanings can have similar vector representations.

### 6.2 Sentence Embeddings

Sentence embeddings represent complete sentences as numerical vectors.

Example:

```text
"Machine learning is interesting."
```

The entire sentence is converted into one vector.

Sentence embeddings are useful for:

- Semantic search.
- Sentence similarity.
- Text clustering.
- Question matching.

### 6.3 Document Embeddings

Document embeddings represent larger pieces of text, such as articles, reports, or documents.

They can be useful for document similarity and information retrieval.

In practical RAG systems, documents are often divided into smaller chunks before generating embeddings.

### 6.4 Image Embeddings

Image embeddings represent images as numerical vectors.

They can help identify visually similar images and connect images with related text.

### 6.5 Audio Embeddings

Audio embeddings represent audio information numerically.

They can support tasks such as:

- Audio similarity.
- Speech processing.
- Audio classification.
- Audio retrieval.

## 7. Word2Vec, GloVe, and FastText

These are popular traditional word embedding approaches.

### Word2Vec

Word2Vec learns word representations from surrounding words.

It has two main architectures:

- CBOW (Continuous Bag of Words): Predicts a target word using surrounding context words.
- Skip-gram: Predicts surrounding words using a target word.

### GloVe

GloVe stands for Global Vectors for Word Representation.

It learns word vectors using statistical information about how frequently words appear together across a collection of text.

### FastText

FastText represents words using character-level subword information.

It can help represent uncommon and previously unseen words by using their smaller character components.

### Comparison

| Technique | Main Idea |
|---|---|
| Word2Vec | Learns word representations from surrounding context |
| GloVe | Uses global word co-occurrence statistics |
| FastText | Uses character-level subword information |

These approaches generally produce static word embeddings, meaning a word has the same representation regardless of its sentence context.

## 8. Static vs Contextual Embeddings

### Static Embeddings

Static embeddings assign the same vector to a word regardless of its context.

Example:

The word "bank" can refer to:

- A financial institution.
- The side of a river.

A static word embedding generally uses one representation for both meanings.

### Contextual Embeddings

Contextual embeddings generate representations that depend on surrounding text.

Example:

Sentence 1:

```text
I deposited money in the bank.
```

Sentence 2:

```text
We sat beside the river bank.
```

A contextual model can represent the word "bank" differently in these two sentences.

### Comparison

| Static Embeddings | Contextual Embeddings |
|---|---|
| Same word representation across contexts | Representation depends on context |
| Often based on earlier embedding methods | Commonly generated by Transformer models |
| Limited handling of multiple meanings | Better handling of contextual meaning |
| Example: Word2Vec | Example: BERT-based representations |

## 9. What Is Embedding Dimension?

Embedding dimension refers to the number of numerical values in an embedding vector.

Example:

```python
embedding = [0.2, 0.4, 0.7, 0.1]
```

This vector has four dimensions.

A real embedding model may generate vectors with hundreds or thousands of dimensions.

For example, an embedding model might generate a vector with 384 dimensions.

The dimension depends on the model architecture and configuration.

### Why Does Dimension Matter?

- It determines the size of each vector.
- It affects storage requirements.
- It affects memory usage.
- It influences similarity-search performance.
- It is important when selecting a vector database configuration.

## 10. Embeddings vs One-Hot Encoding vs TF-IDF

These techniques represent text in numerical form, but they work differently.

| Technique | How It Works |
|---|---|
| One-Hot Encoding | Represents each word using a sparse binary vector |
| TF-IDF | Represents words using weighted numerical values |
| Embeddings | Represents text using learned dense vectors |

### One-Hot Encoding

Suppose the vocabulary contains:

```text
["AI", "Python", "RAG"]
```

Possible representations:

```python
AI     = [1, 0, 0]
Python = [0, 1, 0]
RAG    = [0, 0, 1]
```

Each word gets a separate binary vector.

These vectors do not directly capture semantic similarity.

### TF-IDF

TF-IDF assigns numerical weights to words based on their importance in a document relative to a document collection.

It is useful for traditional information retrieval and text classification.

### Embeddings

Embeddings capture learned relationships between words, sentences, or documents through numerical vectors.

They are especially useful for semantic search and modern RAG systems.

## 11. Similarity Between Embeddings

Once text is converted into vectors, mathematical methods can compare those vectors.

Common similarity and distance measures include:

- Cosine similarity.
- Euclidean distance.
- Dot product.

### Cosine Similarity

Cosine similarity measures the angle between two vectors.

Its formula is:

\[
\text{Cosine Similarity}(A,B)
=
\frac{A \cdot B}{\|A\|\|B\|}
\]

A higher cosine similarity generally indicates that two vectors point in a more similar direction.

The interpretation depends on the embedding model and its training.

We will study this in detail in the upcoming `cosine-similarity.md` file.

## 12. Embeddings in RAG

Embeddings are one of the most important components of Retrieval-Augmented Generation.

A RAG system uses embeddings to find document chunks related to a user's question.

### RAG Embedding Workflow

1. Load documents.
2. Extract and clean the text.
3. Divide documents into smaller chunks.
4. Send each chunk to an embedding model.
5. Generate an embedding vector for each chunk.
6. Store vectors and associated metadata in a vector database.
7. Convert the user's question into a query embedding.
8. Compare the query embedding with stored document embeddings.
9. Retrieve the most relevant chunks.
10. Send retrieved context to an LLM to generate an answer.

### Example

Suppose a document contains:

```text
Python is a popular programming language used in AI development.
```

The RAG system generates an embedding for this document chunk.

A user asks:

```text
Which programming language is commonly used for AI?
```

Even though the wording is different, the query and document may have similar semantic representations.

The retrieval system can identify the relevant chunk and provide it to the LLM.

**Important:** The embedding model does not generate the final answer. It helps represent and retrieve relevant information.

## 13. Popular Embedding Models

Some commonly used embedding models and model families include:

| Model | Provider / Source | Common Use |
|---|---|---|
| all-MiniLM-L6-v2 | Sentence Transformers | Lightweight sentence embeddings |
| all-mpnet-base-v2 | Sentence Transformers | General-purpose sentence similarity |
| BGE models | BAAI | Retrieval and semantic search |
| E5 models | Microsoft Research | Text retrieval and embeddings |
| text-embedding-3-small | OpenAI | Text embeddings |
| text-embedding-3-large | OpenAI | Higher-dimensional text embeddings |

Different models have different dimensions, performance characteristics, and usage requirements.

Always check the model documentation before selecting one for a project.

## 14. Simple Python Example Using Sentence Transformers

Sentence Transformers is a Python library for generating sentence and text embeddings.

### Step 1: Install the Library

```bash
pip install sentence-transformers
```

### Step 2: Generate Embeddings

```python
from sentence_transformers import SentenceTransformer

# Load a pretrained embedding model
model = SentenceTransformer("all-MiniLM-L6-v2")

sentences = [
    "I love machine learning.",
    "I enjoy learning about artificial intelligence.",
    "I like playing football."
]

# Generate embeddings
embeddings = model.encode(sentences)

print("Embeddings shape:", embeddings.shape)

print("First embedding:")
print(embeddings[0])
```

The output contains numerical vectors for the three sentences.

For this model, each sentence embedding has 384 dimensions.

### Step 3: Compare Sentence Similarity

```python
from sentence_transformers import SentenceTransformer
from sentence_transformers.util import cos_sim

model = SentenceTransformer("all-MiniLM-L6-v2")

sentences = [
    "I love machine learning.",
    "I enjoy learning about artificial intelligence.",
    "I like playing football."
]

embeddings = model.encode(sentences)

similarity = cos_sim(embeddings, embeddings)

print(similarity)
```

The output is a similarity matrix showing how closely the sentence embeddings relate to one another.

The exact similarity values depend on the model.

## 15. Common Challenges with Embeddings

Some common challenges include:

1. **Model Selection:** Different models perform differently across tasks.
2. **Embedding Dimensions:** Larger vectors require more storage.
3. **Domain-Specific Language:** General-purpose models may struggle with specialized terminology.
4. **Semantic Ambiguity:** Some words and sentences have multiple meanings.
5. **Retrieval Quality:** Poor embeddings can lead to irrelevant search results.
6. **Computational Cost:** Generating embeddings for large document collections can require significant resources.
7. **Model Compatibility:** Query and document embeddings should be generated using compatible embedding models and configurations.

## 16. Common Interview Questions

**Q1. What are embeddings?**

Embeddings are numerical vector representations of data such as words, sentences, documents, images, and audio.

**Q2. Why are embeddings used in NLP?**

They help represent language numerically and capture useful semantic relationships.

**Q3. What is a vector?**

A vector is an ordered collection of numerical values.

**Q4. What is semantic similarity?**

Semantic similarity measures how closely two pieces of text are related in meaning.

**Q5. What is the difference between Word2Vec and BERT embeddings?**

Word2Vec generally produces static word embeddings, while BERT can produce contextual representations based on surrounding text.

**Q6. What is embedding dimension?**

It is the number of numerical values in an embedding vector.

**Q7. What is the difference between TF-IDF and embeddings?**

TF-IDF uses statistical word importance, while embeddings use learned numerical representations that can capture semantic relationships.

**Q8. What is cosine similarity?**

Cosine similarity measures the similarity between two vectors based on the angle between them.

**Q9. Why are embeddings important in RAG?**

They help convert documents and queries into vectors so that relevant information can be retrieved using similarity search.

**Q10. What is the difference between word embeddings and sentence embeddings?**

Word embeddings represent individual words, while sentence embeddings represent complete sentences as vectors.

## 17. Practice Exercises

Try these exercises:

1. Explain embeddings in your own words.
2. Generate embeddings for five sentences using Sentence Transformers.
3. Print the dimensions of generated embeddings.
4. Compare two sentences using cosine similarity.
5. Explore Word2Vec and GloVe.
6. Compare static and contextual embeddings.
7. Explain why embeddings are useful for semantic search.
8. Generate embeddings for document chunks.
9. Explain how embeddings are used in a RAG pipeline.
10. Explore two different embedding models and compare their output dimensions.

## 18. Key Takeaways

- Embeddings convert information into numerical vectors.
- They help represent semantic relationships between text.
- Word, sentence, and document embeddings serve different purposes.
- Word2Vec, GloVe, and FastText are traditional embedding approaches.
- Contextual embeddings use surrounding information.
- Embedding dimensions determine the length of a vector.
- Cosine similarity and other mathematical measures compare embeddings.
- Embeddings are essential for semantic search and RAG applications.

## 19. Next Topic

Continue learning:

[Next: How Text Embeddings Work](how-text-embeddings-work.md)
