# Transformer Architecture

## 1. What Is Transformer Architecture?

The Transformer is a deep learning architecture designed to process sequential data, especially text.

It was introduced in the 2017 research paper **"Attention Is All You Need"** by researchers at Google.

Before Transformers, many language-processing systems used architectures such as RNNs (Recurrent Neural Networks) and LSTMs (Long Short-Term Memory networks).

Transformers introduced a powerful mechanism called **Self-Attention**, which helps models understand relationships between different tokens in a sequence.

Today, Transformer architecture is the foundation of many modern Large Language Models (LLMs).

Examples include:
- GPT models
- BERT
- T5
- Llama
- Gemini

## 2. Why Were Transformers Introduced?

Earlier sequence-processing architectures had some limitations.

### Problems with RNNs

RNNs process text one step at a time.

For example:

```text
The → student → is → learning → AI
```

Each word is processed sequentially, using information from previous steps.

This creates some challenges:

- Processing long sequences can be slow.
- Information from earlier words can become difficult to preserve.
- Training can be difficult to parallelize.
- Long-range relationships can be challenging to learn.

Transformers address many of these problems through attention mechanisms and parallel processing during training.

## 3. Main Idea Behind Transformers

The main idea of a Transformer is to understand how different tokens in a sequence relate to one another.

Consider this sentence:

```text
The animal did not cross the road because it was tired.
```

To understand the word "it", the model needs to identify which earlier word it refers to.

Self-attention helps the model calculate relationships between tokens and determine which other tokens are useful for understanding each token.

Instead of processing each word only through its immediate predecessor, a Transformer can consider relationships across the sequence.

## 4. High-Level Transformer Architecture

The original Transformer contains two main parts:

1. Encoder
2. Decoder

<figure>
  <img alt="Transformer encoder decoder architecture" />
</figure>

### Encoder

The encoder reads the input sequence and builds contextual representations of its tokens.

It contains:
- Multi-Head Self-Attention
- Feed-Forward Neural Network
- Residual Connections
- Layer Normalization

### Decoder

The decoder generates the output sequence.

It contains:
- Masked Multi-Head Self-Attention
- Encoder-Decoder Attention
- Feed-Forward Neural Network
- Residual Connections
- Layer Normalization

The original Transformer uses both encoder and decoder stacks.

Modern models may use only an encoder, only a decoder, or an encoder-decoder architecture.

## 5. How Does a Transformer Work?

A simplified Transformer workflow looks like this:

```text
Input Text
    |
    v
Tokenization
    |
    v
Token Embeddings
    |
    v
Positional Information
    |
    v
Transformer Layers
    |
    v
Contextual Representations
    |
    v
Output Layer
    |
    v
Predicted Tokens
```

Let's understand each step.

### Step 1: Tokenization

The input sentence is divided into tokens.

Example:

```text
Input:
I love Artificial Intelligence.

Tokens:
["I", " love", " Artificial", " Intelligence", "."]
```

The exact tokenization depends on the tokenizer.

### Step 2: Token Embeddings

Each token is converted into a numerical vector called an embedding.

These vectors represent information about the tokens in a numerical format that the model can process.

### Step 3: Positional Information

Transformers need information about token order.

For example:

```text
Dog bites man.
Man bites dog.
```

The same words appear in both sentences, but their order changes the meaning.

Positional information helps the model understand where tokens occur in the sequence.

The original Transformer uses positional encodings added to token embeddings.

Modern architectures may use other positional techniques, such as Rotary Position Embeddings (RoPE).

### Step 4: Attention Mechanism

The model calculates relationships between tokens using attention.

This is one of the most important components of Transformer architecture.

### Step 5: Feed-Forward Network

The attention output passes through a neural network that transforms each token's representation.

### Step 6: Output Generation

Depending on the architecture, the model produces contextual representations or predicts the next token.

## 6. What Is Self-Attention?

Self-attention is a mechanism that allows each token to consider other tokens in the same sequence.

It helps a model identify which tokens are important for understanding a particular token.

**Example:**

```text
The student opened the book because it was interesting.
```

When processing "it", the model can assign attention to relevant earlier tokens, such as "book".

This helps the model understand relationships within the sentence.

Self-attention does not simply select one word. It calculates weighted relationships between tokens.

## 7. Query, Key, and Value (Q, K, V)

Self-attention uses three important components:

- Query (Q)
- Key (K)
- Value (V)

### Query

Represents what a token is looking for in other tokens.

### Key

Represents the information that a token makes available for matching.

### Value

Contains the information that can be combined to create the output representation.

A simple way to remember:

| Component | Purpose |
|---|---|
| Query | What information am I looking for? |
| Key | What information do I contain for matching? |
| Value | What information should be passed forward? |

### How Q, K, and V Work Together

1. The model creates Query, Key, and Value vectors from token representations.
2. It compares queries with keys.
3. It calculates attention scores.
4. It applies softmax to convert scores into weights.
5. It uses those weights to combine value vectors.

The attention formula is:

\[
Attention(Q,K,V) =
softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
\]

Where:

- Q = Query matrix
- K = Key matrix
- V = Value matrix
- \(K^T\) = Transpose of the Key matrix
- \(d_k\) = Dimension of the key vectors
- Softmax = Converts scores into normalized weights

The formula calculates how much attention each token should give to other tokens.

## 8. What Is Multi-Head Attention?

Multi-Head Attention allows the Transformer to use multiple attention mechanisms in parallel.

Each attention head can learn different relationships between tokens.

For example, different heads may learn to focus on:
- Grammatical relationships
- Subject and object relationships
- Nearby tokens
- Long-distance dependencies

The outputs of the attention heads are combined and transformed to produce the final representation.

**Why is it useful?**

A single attention head may not capture every useful relationship. Multiple heads allow the model to learn different patterns simultaneously.

## 9. What Is Feed-Forward Neural Network?

After the attention operation, each token representation passes through a Feed-Forward Neural Network (FFN).

It applies learned transformations to the representation.

In a typical Transformer block, the same feed-forward network is applied independently to each token position.

Its purpose is to process and transform the information produced by the attention layer.

## 10. What Are Residual Connections and Layer Normalization?

These components help make deep Transformer networks easier to train.

### Residual Connections

Residual connections allow information from an earlier layer to bypass a sub-layer and combine with its output.

They help improve information flow through deep networks.

### Layer Normalization

Layer normalization helps stabilize the values within the network during training.

Together, these techniques support the training of deep Transformer architectures.

## 11. Encoder vs Decoder

| Feature | Encoder | Decoder |
|---|---|---|
| Main purpose | Understand input | Generate output |
| Attention | Bidirectional self-attention in the original architecture | Causal masked self-attention |
| Output | Contextual representations | Next-token predictions |
| Example model | BERT | GPT |

In the original Transformer, the decoder also uses encoder-decoder attention to access information from the encoder.

## 12. Types of Transformer Models

Transformer-based models are commonly grouped into three categories.

### 1. Encoder-Only Models

These models focus on understanding input text.

Examples:
- BERT
- RoBERTa

Common applications:
- Text classification
- Sentiment analysis
- Named Entity Recognition
- Semantic understanding

### 2. Decoder-Only Models

These models generate text by predicting the next token based on previous context.

Examples:
- GPT
- Llama
- Many modern generative language models

Common applications:
- Text generation
- Question answering
- Code generation
- AI assistants

### 3. Encoder-Decoder Models

These models use an encoder to understand input and a decoder to generate output.

Examples:
- T5
- Original Transformer

Common applications:
- Translation
- Text summarization
- Text transformation

## 13. What Is Causal Masking?

Causal masking prevents a decoder from looking at future tokens while predicting the next token.

For example, when generating:

```text
I love learning AI
```

The model predicts one token at a time.

When predicting "learning", it can use the earlier context:

```text
I love
```

It cannot use the future token "AI" to predict "learning".

This ensures that next-token generation follows the correct sequence.

## 14. Why Are Transformers Important for LLMs?

Transformers made it possible to train powerful language models on large amounts of text.

They provide:

- Effective learning of relationships between tokens.
- Parallel processing during training.
- Support for large-scale model training.
- Better handling of long-range relationships than traditional RNN-based approaches.
- Flexible architectures for text understanding and generation.

Most modern LLMs are based on Transformer architectures or closely related designs.

## 15. How Are Transformers Connected to RAG?

Transformers are important in RAG systems because several major components use Transformer-based models.

For example:

### Embedding Models

Transformer-based embedding models convert text into numerical vectors.

These vectors help a RAG system find semantically similar documents.

### Reranking Models

Transformer-based rerankers can evaluate the relevance of retrieved document chunks to a user's question.

### LLMs

Transformer-based LLMs receive the user's question and retrieved context to generate an answer.

### RAG Workflow

```text
Documents
    |
    v
Text Processing
    |
    v
Embedding Model
    |
    v
Vector Database
    |
    v
Relevant Retrieval
    |
    v
Transformer-Based LLM
    |
    v
Generated Answer
```

Understanding Transformer architecture helps explain how embedding models and LLMs work inside a RAG application.

## 16. Important Terms

| Term | Meaning |
|---|---|
| Transformer | Neural network architecture based on attention mechanisms |
| Encoder | Processes input and creates contextual representations |
| Decoder | Generates output tokens |
| Self-Attention | Calculates relationships between tokens |
| Query | Vector representing what a token is looking for |
| Key | Vector used to match against queries |
| Value | Vector containing information to be combined |
| Multi-Head Attention | Multiple attention operations running in parallel |
| Positional Encoding | Adds information about token positions |
| Feed-Forward Network | Neural network that transforms token representations |
| Causal Masking | Prevents access to future tokens during generation |
| Embedding | Numerical vector representation of a token or text |

## 17. Common Interview Questions

**Q1. What is Transformer architecture?**

Transformer is a deep learning architecture that uses attention mechanisms to process sequential data. It is the foundation of many modern LLMs.

**Q2. Who introduced the Transformer architecture?**

Google researchers introduced it in the 2017 research paper "Attention
