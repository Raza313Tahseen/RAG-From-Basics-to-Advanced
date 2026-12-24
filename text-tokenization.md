# Text Tokenization in NLP

## 1. Introduction

Tokenization is the process of breaking text into smaller units called **tokens**.

These tokens can be words, sentences, subwords, or individual characters.

Computers cannot directly understand human language. Tokenization helps prepare text so that NLP models can process it.

### Example

Input:

```text
Natural Language Processing is interesting.
```

Word-level tokens:

```python
["Natural", "Language", "Processing", "is", "interesting", "."]
```

Each token represents a smaller unit of the original text.

## 2. Why Is Tokenization Important?

Tokenization is one of the fundamental steps in NLP.

It helps:

- Break large text into smaller units.
- Prepare text for NLP models.
- Identify individual words and sentences.
- Convert text into token IDs.
- Process user queries and documents.
- Prepare text for embedding generation.
- Support LLMs and RAG applications.

For example, before an LLM processes a sentence, its tokenizer converts the text into tokens that the model can represent numerically.

## 3. What Is a Token?

A token is a unit of text recognized by a tokenizer.

Depending on the tokenizer, a token may represent:

- A complete word.
- Part of a word.
- A punctuation mark.
- A character.
- A special control token.

Example:

Sentence:

```text
I love Artificial Intelligence.
```

Possible word-level tokens:

```python
["I", "love", "Artificial", "Intelligence", "."]
```

The exact tokens depend on the tokenizer being used.

**Important:** A token is not always equal to one word.

## 4. Types of Tokenization

There are several common tokenization techniques.

### 4.1 Sentence Tokenization

Sentence tokenization divides a paragraph into individual sentences.

Example:

Input:

```text
I am learning NLP. Tokenization is important. RAG uses NLP techniques.
```

Output:

```python
[
    "I am learning NLP.",
    "Tokenization is important.",
    "RAG uses NLP techniques."
]
```

Python example using NLTK:

```python
import nltk

from nltk.tokenize import sent_tokenize

nltk.download("punkt")
nltk.download("punkt_tab")

text = "I am learning NLP. Tokenization is important."

sentences = sent_tokenize(text)

print(sentences)
```

Output:

```python
[
    "I am learning NLP.",
    "Tokenization is important."
]
```

### 4.2 Word Tokenization

Word tokenization divides sentences into individual words and punctuation tokens.

Example:

Input:

```text
I am learning Natural Language Processing.
```

Output:

```python
["I", "am", "learning", "Natural", "Language", "Processing", "."]
```

Python example:

```python
import nltk

from nltk.tokenize import word_tokenize

nltk.download("punkt")
nltk.download("punkt_tab")

text = "I am learning Natural Language Processing."

tokens = word_tokenize(text)

print(tokens)
```

Output:

```python
[
    "I",
    "am",
    "learning",
    "Natural",
    "Language",
    "Processing",
    "."
]
```

### 4.3 Character Tokenization

Character tokenization divides text into individual characters.

Example:

Input:

```text
RAG
```

Output:

```python
["R", "A", "G"]
```

Python example:

```python
text = "RAG"

tokens = list(text)

print(tokens)
```

Output:

```python
["R", "A", "G"]
```

Character tokenization can be useful in certain language-processing and character-level modelling tasks.

### 4.4 Subword Tokenization

Subword tokenization divides words into smaller units called subwords.

It is commonly used in modern Transformer-based models and Large Language Models (LLMs).

Example:

A tokenizer might divide:

```text
unhappiness
```

Into:

```python
["un", "happiness"]
```

This is only an illustrative example. Actual token boundaries depend on the tokenizer.

**Why is subword tokenization useful?**

- Handles unfamiliar words.
- Represents related word forms using shared pieces.
- Reduces dependence on a fixed word vocabulary.
- Helps models process rare words and new terms.

Common subword tokenization approaches include:

- Byte Pair Encoding (BPE)
- WordPiece
- Unigram Language Model

## 5. Common Tokenization Algorithms

### 5.1 Byte Pair Encoding (BPE)

BPE is a subword tokenization algorithm.

It starts with smaller units and repeatedly combines frequently occurring adjacent pairs.

Over time, it builds a vocabulary of commonly occurring subword units.

BPE is used in several modern language models.

### 5.2 WordPiece

WordPiece is another subword tokenization approach.

It builds a vocabulary of useful word pieces and splits unfamiliar words into smaller units.

It is associated with BERT-style tokenization.

### 5.3 Unigram Language Model

The Unigram approach starts with a large vocabulary and selects a smaller set of useful tokens based on probability.

It is used in some SentencePiece tokenizers.

## 6. What Is a Token ID?

Language models generally work with numbers rather than raw text.

A tokenizer converts tokens into numerical IDs using its vocabulary.

Example:

Text:

```text
I love NLP
```

Possible token IDs:

```python
[40, 125, 982]
```

These numbers are illustrative. Actual IDs depend on the tokenizer and its vocabulary.

The model uses these IDs as input for further processing.

### Tokenization Process

```text
Input Text
    |
    v
Tokenizer
    |
    v
Text Tokens
    |
    v
Token IDs
    |
    v
Model Processing
    |
    v
Generated Output
```

## 7. Special Tokens

Modern language models use special tokens to represent specific functions in an input sequence.

Examples include:

- Beginning-of-sequence tokens.
- End-of-sequence tokens.
- Padding tokens.
- Unknown tokens.
- Separator tokens.
- Chat role and control tokens.

Their names and meanings depend on the model and tokenizer.

For example, some models use special tokens to distinguish system, user, and assistant messages.

These tokens help models understand the structure of an input conversation.

## 8. Tokenization vs Words

A common misunderstanding is that one word always equals one token.

This is incorrect.

Consider:

```text
I love programming.
```

A tokenizer may produce:

```python
["I", " love", " programming", "."]
```

In another tokenizer, the same text may be divided differently.

Factors affecting tokenization include:

- The tokenizer's vocabulary.
- The language.
- Word frequency.
- Spelling and punctuation.
- Special characters.
- The model's tokenization algorithm.

Therefore, token counts can differ between models.

## 9. Tokenization in Large Language Models

Tokenization is an important part of the LLM input and output process.

A simplified workflow:

1. User enters a prompt.
2. The tokenizer converts the prompt into tokens.
3. Tokens are mapped to numerical IDs.
4. The model processes those IDs.
5. The model predicts output tokens.
6. The tokenizer converts the generated tokens back into readable text.

### Example

User prompt:

```text
Explain Retrieval-Augmented Generation.
```

The tokenizer converts the prompt into tokens and token IDs.

The LLM processes the numerical representation and generates an answer.

The output tokens are then converted back into human-readable text.

## 10. Tokenization and Context Window

A context window is the maximum amount of tokenized input and output a model can handle in a single context.

For example, if a model supports a context window of 8,000 tokens, its input and output must fit within the model's applicable token budget.

A token is not the same as a word.

Therefore, a document containing 8,000 words may require more than 8,000 tokens.

Tokenization is important for:

- Managing context limits.
- Estimating API usage.
- Controlling prompt length.
- Preparing documents for LLMs.
- Building efficient RAG systems.

## 11. Tokenization in RAG

Tokenization plays an important role in Retrieval-Augmented Generation.

A RAG application processes documents and user queries before retrieving relevant information.

A simplified workflow:

1. Load documents.
2. Extract text.
3. Clean the extracted text.
4. Divide documents into chunks.
5. Tokenize text when required by the model or processing tool.
6. Generate embeddings.
7. Store vectors in a vector database.
8. Retrieve relevant chunks for user queries.
9. Send the retrieved context to an LLM.

### Why Does Tokenization Matter in RAG?

**Chunk size:** Token counts help control how much text is included in each chunk.

**Context management:** Retrieved chunks must fit within the LLM's context budget.

**Embedding models:** Tokenizers prepare text for the embedding model.

**Query processing:** Tokenization helps models process user queries.

**Cost management:** Some model APIs calculate usage based on tokens.

**Important:** Tokenization and chunking are different operations.

- Tokenization breaks text into tokens.
- Chunking divides documents into larger sections for retrieval and processing.

A RAG system may use token counts to create chunks, but it does not necessarily need to split every document into individual tokens for storage.

## 12. Practical Python Example Using Hugging Face

The Hugging Face Transformers library provides tokenizers for many pretrained language models.

Install the library:

```bash
pip install transformers
```

Example:

```python
from transformers import AutoTokenizer

# Load a pretrained tokenizer
tokenizer = AutoTokenizer.from_pretrained(
    "bert-base-uncased"
)

text = "Natural Language Processing is interesting."

# Convert text into tokens
tokens = tokenizer.tokenize(text)

# Convert tokens into IDs
token_ids = tokenizer.convert_tokens_to_ids(tokens)

print("Tokens:", tokens)
print("Token IDs:", token_ids)
```

The output will contain the tokens and their corresponding vocabulary IDs.

### Encode and Decode

You can also encode text directly:

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained(
    "bert-base-uncased"
)

text = "I am learning RAG."

# Convert text into token IDs
encoded = tokenizer.encode(text)

print(encoded)

# Convert token IDs back into text
decoded = tokenizer.decode(encoded)

print(decoded)
```

This demonstrates how tokenization converts text into numerical input and how the IDs can be decoded back into text.

## 13. Tokenization vs Text Preprocessing vs Chunking

These three concepts are related but different.

| Concept | Purpose | Example |
|---|---|---|
| Text Preprocessing | Clean and prepare text | Remove unwanted spaces |
| Tokenization | Split text into tokens | Split a sentence into words |
| Chunking | Divide large text into sections | Split a document into 500-token chunks |

All three can be useful when building NLP and RAG applications.

## 14. Common Tokenization Challenges

Some common challenges include:

1. **Unknown Words:** Unfamiliar words may need to be split into smaller units.
2. **Multiple Languages:** Different languages require suitable tokenization approaches.
3. **Special Characters:** URLs, emojis, and symbols can be difficult to process consistently.
4. **Vocabulary Size:** Larger vocabularies can increase model and tokenizer complexity.
5. **Token Limits:** Long documents may exceed model context limits.
6. **Different Tokenizers:** Different models can produce different token counts for the same text.

## 15. Common Interview Questions

**Q1. What is tokenization?**

Tokenization is the process of dividing text into smaller units called tokens.

**Q2. What are the different types of tokenization?**

Common types include sentence, word, character, and subword tokenization.

**Q3. What is a token?**

A token is a unit of text recognized by a tokenizer. It can be a word, subword, punctuation mark, or special token.

**Q4. Is one word always equal to one token?**

No. A word can be represented by one or multiple tokens depending on the tokenizer.

**Q5. What is subword tokenization?**

Subword tokenization divides words into smaller meaningful or frequently occurring units.

**Q6. What is Byte Pair Encoding?**

BPE is a subword tokenization algorithm that builds vocabulary units by repeatedly combining frequently occurring adjacent pairs.

**Q7. What is a token ID?**

A token ID is a numerical representation assigned to a token in a tokenizer's vocabulary.

**Q8. What is the difference between tokenization and chunking?**

Tokenization splits text into small units, while chunking divides larger documents into sections.

**Q9. Why is tokenization important in LLMs?**

It converts text into numerical representations that language models can process.

**Q10. Why is tokenization important in RAG?**

It helps with model input preparation, token-based chunk sizing, context management, and usage estimation.

## 16. Practice Exercises

Try these exercises:

1. Perform sentence tokenization using NLTK.
2. Perform word tokenization using NLTK.
3. Convert a sentence into character tokens.
4. Explore subword tokenization using Hugging Face.
5. Convert tokens into token IDs.
6. Decode token IDs back into text.
7. Compare token counts for different sentences.
8. Compare token counts using two different model tokenizers.
9. Explain the difference between tokenization and chunking.
10. Build a small Python script that counts tokens in a document.

## 17. Key Takeaways

- Tokenization divides text into smaller units called tokens.
- Tokens can be words, subwords, characters, or special tokens.
- Sentence and word tokenization are common NLP techniques.
- BPE, WordPiece, and Unigram are common subword tokenization approaches.
- Token IDs represent tokens numerically.
- LLMs use tokenization to process text.
- Token counts matter for context windows and API usage.
- Tokenization is useful in document processing and RAG applications.

## 18. Next Topic

Continue learning:

[Next: What Are Embeddings?](what-are-embeddings.md)
