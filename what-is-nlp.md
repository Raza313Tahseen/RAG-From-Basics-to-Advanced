# What Is Natural Language Processing (NLP)?

## 1. Introduction

**Natural Language Processing (NLP)** is a branch of Artificial Intelligence (AI) that helps computers understand, interpret, process, and generate human language.

Humans communicate using languages such as English, Hindi, and Urdu. Computers, however, work with numerical data.

NLP helps bridge this gap by allowing machines to work with human language.

### Examples of NLP

- Chatbots that understand user questions.
- Google Translate converting one language into another.
- Email spam detection.
- Sentiment analysis of customer reviews.
- Voice assistants understanding spoken commands.
- Search engines finding relevant information.
- Text summarization tools.

## 2. Why Is NLP Important?

A huge amount of information is available in unstructured text, such as:

- Documents and PDFs
- Emails and messages
- Customer reviews
- Social media posts
- Websites and articles
- Research papers

NLP helps computers extract useful information from this text.

For example:

A company receives thousands of customer reviews. Manually reading every review takes time.

Using NLP, the company can automatically identify whether reviews express positive, negative, or neutral opinions.

## 3. How Does NLP Work?

A typical NLP workflow includes the following steps:

1. **Text Collection:** Collect text from documents, websites, messages, or other sources.
2. **Text Preprocessing:** Clean and prepare the text.
3. **Tokenization:** Split text into smaller units called tokens.
4. **Text Representation:** Convert text into numerical representations.
5. **Model Processing:** Use an NLP algorithm or model to understand the text.
6. **Output Generation:** Produce a result such as a classification, summary, or answer.

Example:

Input:

"RAG makes information retrieval easier."

Possible processing:

- Tokenization: `["RAG", "makes", "information", "retrieval", "easier"]`
- Text representation: Convert tokens into numerical vectors.
- Model processing: Analyze the meaning of the sentence.
- Output: Identify its topic or retrieve related information.

## 4. Common NLP Tasks

### 4.1 Text Classification

Assigning predefined categories to text.

Example:

- "The product is excellent." → Positive
- "The product is terrible." → Negative

### 4.2 Sentiment Analysis

Identifying the emotion or opinion expressed in text.

Common categories:

- Positive
- Negative
- Neutral

### 4.3 Named Entity Recognition (NER)

Identifying important entities in text.

Example:

"OpenAI was founded in San Francisco."

Entities:

- OpenAI → Organization
- San Francisco → Location

### 4.4 Machine Translation

Converting text from one language into another.

Example:

English: "How are you?"

Hindi: "आप कैसे हैं?"

### 4.5 Text Summarization

Creating a shorter version of a longer document while preserving important information.

Example:

A 20-page research paper can be summarized into a few paragraphs.

### 4.6 Question Answering

Finding or generating answers based on a question.

Example:

Question: "What is NLP?"

Answer: "NLP is a branch of AI that helps computers process human language."

### 4.7 Information Extraction

Extracting useful information from unstructured text.

Example:

From a job description, an NLP system might identify:

- Job title
- Required skills
- Company name
- Location
- Experience requirements

### 4.8 Part-of-Speech Tagging

Identifying the grammatical role of each word.

Example:

"The dog runs."

- The → Determiner
- dog → Noun
- runs → Verb

## 5. Text Preprocessing

Text preprocessing is the process of cleaning and preparing raw text before using it in an NLP system.

Common preprocessing techniques include:

### Lowercasing

Converting text into lowercase when case distinctions are not important.

Before:

`NATURAL LANGUAGE PROCESSING`

After:

`natural language processing`

### Removing Unnecessary Punctuation

Before:

`Hello!!! How are you???`

After:

`Hello How are you`

Punctuation should only be removed when it is not important for the task.

### Stop Word Removal

Stop words are common words such as:

- is
- the
- a
- an
- and

These words may be removed in some NLP tasks, but not always. They can be important for understanding meaning.

### Stemming

Reducing words to their root-like form by removing prefixes or suffixes.

Examples:

- playing → play
- studies → studi

Stemming does not always produce a valid dictionary word.

### Lemmatization

Converting words into their meaningful dictionary base form.

Examples:

- running → run
- better → good
- studies → study

Lemmatization considers the meaning and grammatical context of words.

## 6. Tokenization

Tokenization is the process of splitting text into smaller units called tokens.

Example:

Sentence:

`Natural Language Processing is interesting.`

Word-level tokens:

`["Natural", "Language", "Processing", "is", "interesting"]`

Common types:

- Sentence tokenization
- Word tokenization
- Subword tokenization

Modern language models often use subword tokenization to handle unfamiliar words and different word forms.

We will explore this topic in detail in the upcoming `text-tokenization.md` file.

## 7. Text Representation

Machine learning models generally require numerical input. Therefore, text must be converted into numerical representations.

Common techniques include:

### Bag of Words (BoW)

Represents text using word occurrence counts.

It focuses on how frequently words appear rather than their meaning or order.

### TF-IDF

TF-IDF stands for **Term Frequency–Inverse Document Frequency**.

It measures how important a word is in a document compared with a collection of documents.

### Word Embeddings

Word embeddings represent words as numerical vectors.

Words with similar meanings can have similar vector representations.

### Contextual Embeddings

Contextual embeddings represent words based on their surrounding context.

For example, the word "bank" can have different meanings:

- River bank
- Financial bank

Contextual models can use surrounding words to understand which meaning is intended.

## 8. Traditional NLP vs Modern NLP

NLP techniques have evolved over time.

| Traditional NLP | Modern NLP |
|---|---|
| Rule-based systems | Deep learning models |
| Handcrafted features | Learned representations |
| Bag of Words and TF-IDF | Contextual embeddings |
| Statistical ML algorithms | Transformers and LLMs |
| Often task-specific | Can support multiple tasks |

Traditional NLP techniques are still useful for many practical applications.

Modern NLP models are especially powerful for understanding context and handling complex language tasks.

## 9. NLP Libraries and Frameworks

Several Python libraries are commonly used for NLP development.

| Library | Purpose |
|---|---|
| NLTK | Text processing and linguistic analysis |
| spaCy | Fast NLP pipelines and entity recognition |
| scikit-learn | Traditional machine learning for text |
| Hugging Face Transformers | Pretrained Transformer models |
| Sentence Transformers | Generating sentence embeddings |
| Gensim | Topic modelling and word embeddings |

### Important Libraries for RAG

For RAG development, some particularly useful tools are:

- **spaCy:** Text processing and linguistic analysis.
- **Hugging Face:** Accessing pretrained NLP models.
- **Sentence Transformers:** Generating text embeddings.
- **NLTK:** Basic text preprocessing.

## 10. NLP vs NLU vs NLG

These three terms are related but have different meanings.

| Term | Full Form | Purpose |
|---|---|---|
| NLP | Natural Language Processing | Processing human language |
| NLU | Natural Language Understanding | Understanding the meaning and intent of language |
| NLG | Natural Language Generation | Generating human-readable language |

Example:

User: "Find information about RAG."

- NLP: Processes the user's text.
- NLU: Identifies that the user wants information about RAG.
- NLG: Generates a natural-language response.

NLU and NLG are commonly considered areas within the broader field of NLP.

## 11. Role of NLP in RAG

NLP plays an important role in Retrieval-Augmented Generation (RAG).

A RAG system works with documents and user queries. NLP techniques help prepare and process this information.

### NLP in the RAG Pipeline

1. **Document Processing:** Extract text from PDFs, websites, and other documents.
2. **Text Cleaning:** Remove unnecessary noise and formatting.
3. **Chunking:** Divide large documents into smaller text sections.
4. **Query Processing:** Understand and prepare user questions.
5. **Embedding Generation:** Convert text into numerical vectors.
6. **Information Retrieval:** Find relevant document chunks.
7. **Answer Generation:** Provide retrieved context to an LLM to generate an answer.

Without effective text processing, a RAG system may retrieve irrelevant or incomplete information.

## 12. Limitations of NLP

Despite its capabilities, NLP has some challenges:

- **Ambiguity:** A word can have multiple meanings.
- **Context Understanding:** Understanding long or complex conversations can be difficult.
- **Sarcasm:** Detecting sarcasm and implied meaning is challenging.
- **Language Diversity:** Different languages have different grammar and structures.
- **Noisy Text:** Spelling mistakes, abbreviations, and informal language can affect results.
- **Bias:** Models can learn biases from their training data.

## 13. Simple Python Example

The following example demonstrates basic text preprocessing using Python.

```python
import re

text = "Natural Language Processing is AMAZING!!!"

# Convert text to lowercase
text = text.lower()

# Remove punctuation
text = re.sub(r"[^a-zA-Z\s]", "", text)

# Split text into words
tokens = text.split()

print(tokens)
```

Output:

```text
['natural', 'language', 'processing', 'is', 'amazing']
```

This is a simple example of text cleaning and tokenization.

Real NLP applications may require more advanced preprocessing and language models.

## 14. Common NLP Interview Questions

**Q1. What is NLP?**

NLP is a branch of AI that enables computers to process, understand, and generate human language.

**Q2. What is tokenization?**

Tokenization is the process of splitting text into smaller units called tokens.

**Q3. What is stemming?**

Stemming reduces words to their root-like form by removing prefixes or suffixes.

**Q4. What is lemmatization?**

Lemmatization converts words into their meaningful dictionary base form.

**Q5. What is sentiment analysis?**

Sentiment analysis identifies the opinion or emotional tone expressed in text.

**Q6. What is Named Entity Recognition?**

NER identifies entities such as people, organizations, locations, and dates in text.

**Q7. What is TF-IDF?**

TF-IDF is a numerical technique that measures the importance of a word in a document relative to a collection of documents.

**Q8. What is the difference between NLP and NLU?**

NLP covers the processing of human language, while NLU focuses on understanding its meaning and intent.

**Q9. How is NLP used in RAG?**

NLP helps with document processing, text cleaning, chunking, query processing, and information retrieval.

**Q10. What are word embeddings?**

Word embeddings are numerical vector representations of words that help machine learning models work with text.

## 15. Practice Exercises

Try these exercises to strengthen your understanding:

1. Explain NLP in your own words.
2. Identify five real-world applications of NLP.
3. Explain the difference between stemming and lemmatization.
4. Perform basic text cleaning using Python.
5. Identify named entities in a sentence.
6. Explain how NLP supports a RAG system.
7. Compare TF-IDF and word embeddings.

## 16. Key Takeaways

- NLP is a branch of Artificial Intelligence.
- It helps computers process and understand human language.
- Common NLP tasks include classification, sentiment analysis, NER, translation, and summarization.
- Text preprocessing prepares raw text for further processing.
- Tokenization divides text into smaller units.
- Text representation converts language into numerical data.
- Modern NLP uses deep learning and Transformer-based models.
- NLP is an important foundation for building RAG applications.

## 17. Next Topic

Continue learning:

[Next: Text Preprocessing](text-preprocessing.md)
