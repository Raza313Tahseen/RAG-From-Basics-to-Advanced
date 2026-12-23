# Tokens and Context Window

## 1. What Are Tokens?

Tokens are the smaller units of text that a Large Language Model (LLM) processes.

An LLM does not understand text exactly as humans read it. Before processing text, it converts the text into tokens using a process called **tokenization**.

A token can represent:
- A complete word
- Part of a word
- A punctuation mark
- A number
- A space or other text unit

**Example:**

The sentence:

```text
I love learning Artificial Intelligence.
```

A tokenizer might split it into units similar to:

```text
["I", " love", " learning", " Artificial", " Intelligence", "."]
```

The exact token boundaries depend on the tokenizer used by the model.

## 2. What Is Tokenization?

Tokenization is the process of breaking text into smaller units called tokens.

It is one of the first steps in processing text with an LLM.

### How Tokenization Works

1. The user enters a sentence.
2. The tokenizer splits the sentence into tokens.
3. Each token is converted into a numerical ID.
4. The model processes these IDs.
5. The model generates output tokens.
6. The tokenizer converts the output tokens back into readable text.

**Example:**

```text
Input:
What is Artificial Intelligence?

Tokenization:
["What", " is", " Artificial", " Intelligence", "?"]

Token IDs:
[Example numerical IDs assigned by a tokenizer]
```

Token IDs are specific to the tokenizer. The example above does not represent actual IDs.

## 3. Token vs Word

A token and a word are not always the same thing.

| Word | Token |
|---|---|
| A unit of language as humans understand it | A unit processed by an LLM |
| Usually separated by spaces | Can represent a word or part of a word |
| Defined by language rules | Defined by a tokenizer |

For example, a long or uncommon word may be split into multiple tokens.

**Important:** One word does not always equal one token.

## 4. Why Are Tokens Important?

Tokens are important because LLMs process text through tokens rather than directly processing ordinary sentences.

They affect:

- **Cost:** Many LLM APIs charge based on input and output tokens.
- **Speed:** The number of tokens can affect processing time.
- **Context window:** Models have limits on how much information they can process at once.
- **Output length:** Generated responses also consume tokens.
- **RAG applications:** Retrieved documents and user questions use part of the available context.

## 5. What Is a Context Window?

A context window is the maximum amount of tokenized information a model can consider in a single interaction or request.

It determines how much information the model can work with at one time.

The context window can include:
- System instructions
- Developer instructions
- User messages
- Conversation history
- Retrieved documents
- Tool results
- The space reserved for the model's response

The exact limits and accounting rules depend on the model and API.

**Example:**

Imagine a model has a context window of 8,000 tokens.

A request might use:

| Content | Tokens |
|---|---:|
| Instructions | 500 |
| Conversation history | 1,000 |
| User question | 500 |
| Retrieved documents | 4,000 |
| Available space for response | 2,000 |
| **Total** | **8,000** |

This is an illustrative example, not a specification for a particular model.

## 6. What Happens When the Context Window Is Full?

When a request exceeds the model's context limit, the application or API must handle the excess information.

Depending on the system, it may:
- Remove older conversation messages.
- Truncate some input text.
- Reduce the amount of retrieved content.
- Summarize previous conversation history.
- Return an error if the request exceeds the allowed limit.

This is why managing context is important when building LLM applications.

## 7. What Is a Maximum Output Token Limit?

A maximum output token limit controls how many tokens a model can generate in its response.

For example, an application might request a response with a maximum of 500 output tokens.

This does not mean the model will always generate 500 tokens. It may produce a shorter response if the task is complete.

The output limit is separate from the overall context window, although both affect the request.

## 8. Context Window vs Maximum Output Tokens

| Context Window | Maximum Output Tokens |
|---|---|
| Limits the information available in a request | Limits the length of generated output |
| Includes input and other context | Applies to generated tokens |
| Used to manage the total request size | Used to control response length |

## 9. Why Is Context Management Important in RAG?

RAG stands for Retrieval-Augmented Generation.

A RAG system retrieves relevant information from external documents and provides it to an LLM to generate an answer.

However, retrieved documents consume tokens.

Imagine a user asks:

```text
What is the refund policy?
```

The RAG system retrieves 20 documents, but only 3 contain useful information.

Sending all 20 documents to the LLM can:
- Waste tokens.
- Increase API costs.
- Increase latency.
- Add irrelevant information.
- Make it harder for the model to focus on the answer.

A better approach is to retrieve only the most relevant document chunks.

### How RAG Manages Context

1. Receive the user's question.
2. Convert the question into an embedding.
3. Search the vector database.
4. Retrieve relevant document chunks.
5. Select the most useful chunks.
6. Fit the selected context within the model's token budget.
7. Send the question and context to the LLM.
8. Generate the final answer.

**Example:**

```text
User Question
      |
      v
Embedding Generation
      |
      v
Vector Database Search
      |
      v
Relevant Document Chunks
      |
      v
Context Selection
      |
      v
LLM
      |
      v
Final Answer
```

## 10. Techniques for Managing Context

Some common techniques include:

### 1. Chunking

Divide large documents into smaller pieces called chunks.

This makes it easier to retrieve relevant sections instead of sending entire documents.

### 2. Top-K Retrieval

Retrieve a limited number of the most relevant document chunks.

For example, retrieve the top 5 relevant chunks instead of sending every document.

### 3. Metadata Filtering

Filter documents using metadata such as:
- Document type
- Category
- Date
- Department

This can reduce irrelevant retrieval results.

### 4. Conversation Summarization

Summarize older conversation history to preserve important information while reducing token usage.

### 5. Context Compression

Remove redundant or less useful information while preserving the important details needed to answer the question.

## 11. What Is the Relationship Between Tokens, Context Windows, and RAG?

These three concepts are closely connected.

- **Tokens:** The units of text processed by an LLM.
- **Context window:** The model's limit on the amount of tokenized information it can
