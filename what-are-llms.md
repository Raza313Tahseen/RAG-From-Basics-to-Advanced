# What Are Large Language Models (LLMs)?

## 1. Introduction

LLM stands for **Large Language Model**.

A Large Language Model is an Artificial Intelligence model trained on large amounts of text data to understand and generate human-like language.

LLMs can understand user instructions, answer questions, summarize documents, translate languages, generate code, and perform many other language-related tasks.

### Real-World Examples

- ChatGPT – Uses GPT models.
- Google Gemini – Uses Gemini models.
- Claude – Uses Claude models.
- Meta AI – Uses Llama models.
- GitHub Copilot – Uses AI models to assist with coding.

**Simple Definition:**

An LLM is an AI model that learns patterns in language from large amounts of data and uses those patterns to understand and generate text.

---

## 2. Why Do We Need LLMs?

Traditional software requires developers to write explicit instructions for different tasks.

LLMs allow applications to work with natural language, making it easier for people to communicate with computers.

### Examples

| Task | How an LLM Helps |
|---|---|
| Question Answering | Answers questions in natural language |
| Text Summarization | Converts long documents into shorter summaries |
| Code Generation | Generates programming code |
| Translation | Translates text between languages |
| Text Classification | Categorizes text |
| Information Extraction | Extracts important information from documents |
| Content Generation | Creates articles, emails, and descriptions |

### Benefits

1. Understands natural-language instructions.
2. Performs multiple language-related tasks.
3. Helps developers write and understand code.
4. Summarizes large amounts of text.
5. Supports conversational AI applications.
6. Can be integrated into applications through APIs.

---

## 3. How Do LLMs Work?

Most modern LLMs use deep learning techniques. Many are based on the **Transformer architecture**.

An LLM learns patterns and relationships between words and tokens during training.

When a user provides a prompt, the model processes the input and generates a response by predicting the next token based on the previous context.

### Basic Workflow

```text
          User Prompt
               |
               v
         Tokenization
               |
               v
       Token Embeddings
               |
               v
    Transformer Architecture
               |
               v
       Next Token Prediction
               |
               v
       Generated Response
```

### Step-by-Step Explanation

**Step 1: User Prompt**

The user enters a question or instruction.

Example:

"Explain Artificial Intelligence."

**Step 2: Tokenization**

The input text is divided into smaller units called tokens.

**Step 3: Token Embeddings**

Tokens are converted into numerical representations that the model can process.

**Step 4: Transformer Processing**

The Transformer processes token representations and learns relationships between different parts of the input.

**Step 5: Next Token Prediction**

The model calculates probabilities for possible next tokens.

**Step 6: Text Generation**

The model selects a token according to its generation strategy and continues generating until the response is complete or a stopping condition is reached.

---

## 4. What Is a Token?

A token is a unit of text processed by a language model.

A token can represent:

- A complete word
- Part of a word
- A punctuation mark
- A number
- Other text or special symbols

### Example

Consider this sentence:

"Artificial Intelligence is powerful."

A tokenizer might divide it into tokens such as:

```text
["Artificial", " Intelligence", " is", " powerful", "."]
```

The exact tokenization depends on the model and its tokenizer.

**Important:** One token is not always equal to one word.

We will explore tokenization and context windows in a separate topic.

---

## 5. What Is the Transformer Architecture?

The Transformer is a neural network architecture introduced in the 2017 research paper:

**"Attention Is All You Need."**

It became the foundation of many modern language models.

The Transformer architecture uses a mechanism called **Self-Attention** to understand relationships between tokens in a sequence.

### Main Components

**1. Input Embeddings**

Convert tokens into numerical vectors.

**2. Positional Information**

Provides information about token positions in a sequence.

**3. Self-Attention**

Helps the model determine which other tokens are important when processing a particular token.

**4. Feed-Forward Networks**

Process the representations produced by the attention layers.

**5. Output Layer**

Produces scores used to predict the next token or another model output.

### Simplified Architecture

```text
          Input Text
              |
              v
          Tokenizer
              |
              v
       Token Embeddings
              |
              v
      Positional Information
              |
              v
        Self-Attention
              |
              v
       Feed-Forward Network
              |
              v
        Output Layer
              |
              v
        Next Token
```

This is a simplified illustration. Real Transformer models contain multiple layers and additional components.

---

## 6. What Is Self-Attention?

Self-Attention is a mechanism that allows a model to understand relationships between different tokens in an input sequence.

It helps the model focus on relevant information when processing a particular token.

### Example

Consider the sentence:

"The animal did not cross the road because it was tired."

To understand the word "it", the model needs to consider the surrounding words and their relationships.

Self-Attention helps the model determine which tokens are relevant to understanding other tokens.

### Query, Key, and Value

Self-Attention uses three important components:

- **Query (Q):** Represents what a token is looking for.
- **Key (K):** Represents information used to determine relevance.
- **Value (V):** Contains information that contributes to the output.

The attention mechanism calculates how strongly tokens should influence one another.

A simplified attention formula is:

\[
Attention(Q,K,V)=softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
\]

Where:

- Q = Query matrix
- K = Key matrix
- V = Value matrix
- \(d_k\) = Dimension of the key vectors

You do not need to memorize the formula immediately. First understand the concept of relationships between tokens.

---

## 7. How Are LLMs Trained?

LLMs are trained using large datasets and deep learning techniques.

The training process generally includes several stages.

### 7.1 Data Collection

Large amounts of text data are collected from suitable sources.

Examples:

- Books
- Articles
- Websites
- Documentation
- Code repositories

### 7.2 Data Preprocessing

The collected data is prepared for training.

This may include:

- Removing duplicate content
- Filtering low-quality data
- Cleaning text
- Removing unwanted content
- Preparing training examples

### 7.3 Tokenization

The text is converted into tokens that the model can process.

### 7.4 Pretraining

During pretraining, the model learns general language patterns from large datasets.

Many modern autoregressive LLMs are trained to predict the next token.

### 7.5 Fine-Tuning

A pretrained model can be further trained on task-specific or instruction-focused datasets.

Fine-tuning helps adapt a model to particular requirements.

### 7.6 Alignment and Evaluation

Additional training and evaluation methods can help improve instruction following, safety, and response quality.

### Training Workflow

```text
       Data Collection
              |
              v
       Data Preprocessing
              |
              v
         Tokenization
              |
              v
          Pretraining
              |
              v
          Fine-Tuning
              |
              v
       Alignment & Evaluation
              |
              v
       Deployed LLM
```

Not every LLM follows exactly the same training pipeline.

---

## 8. Types of Language Models

Language models can be grouped based on their architecture and generation approach.

### 8.1 Encoder-Only Models

Encoder-only models are designed to build contextual representations of input text.

They are commonly useful for language understanding tasks.

Examples:

- BERT
- RoBERTa

Applications:

- Sentiment analysis
- Text classification
- Named Entity Recognition
- Semantic understanding

### 8.2 Decoder-Only Models

Decoder-only models generate text by predicting the next token based on previous tokens.

Examples:

- GPT-style models
- Llama models
- Many modern conversational LLMs

Applications:

- Text generation
- Question answering
- Code generation
- Conversational AI

### 8.3 Encoder-Decoder Models

Encoder-decoder models use an encoder to process input and a decoder to generate output.

Examples:

- T5
- BART

Applications:

- Text summarization
- Translation
- Text transformation

### Comparison

| Architecture | Main Purpose | Examples |
|---|---|---|
| Encoder-Only | Understand input text | BERT, RoBERTa |
| Decoder-Only | Generate text | GPT-style, Llama |
| Encoder-Decoder | Transform input into output | T5, BART |

---

## 9. What Is Pretraining?

Pretraining is the initial training stage in which a model learns general patterns from a large dataset.

For example, a language model may learn:

- Grammar
- Sentence structure
- Word relationships
- Language patterns
- General knowledge represented in its training data

After pretraining, the model can be adapted for different tasks.

### Example

A pretrained language model can later be adapted for:

- Customer support
- Document summarization
- Code assistance
- Question answering

---

## 10. What Is Fine-Tuning?

Fine-tuning is the process of further training a pretrained model using additional data for a particular task or behavior.

### Example

Imagine you have a general-purpose LLM and want to adapt it to understand medical terminology.

You can fine-tune the model using a suitable medical dataset, with appropriate expert oversight and evaluation.

### Benefits of Fine-Tuning

1. Adapts a model to a specific task.
2. Can improve performance on specialized data.
3. Can teach a model particular response formats.
4. Can improve domain-specific language behavior.

### Fine-Tuning vs RAG

| Feature | Fine-Tuning | RAG |
|---|---|---|
| Main approach | Further trains model parameters | Retrieves external information |
| Knowledge updates | Usually requires additional training | Update the knowledge source or index |
| Model parameters | Modified | Not necessarily modified |
| Best suited for | Behavior, style, and task adaptation | Accessing external or changing information |
| Example | Adapting a model to a specific writing style | Answering questions from company documents |

**Important:** Fine-tuning and RAG solve different problems. They can also be used together.

---

## 11. What Is a Context Window?

A context window is the amount of information a language model can process during a particular interaction or generation.

It is generally measured in tokens.

The context may include:

- User prompts
- Previous conversation messages
- System instructions
- Retrieved documents
- Other information supplied to the model

### Example

Suppose a model supports a context window of 32,000 tokens.

The total input context and generated output must fit within the model's applicable limits.

**Important:** A larger context window does not automatically mean better reasoning or more accurate answers.

We will explore context windows in detail in the next topic.

---

## 12. What Are LLM Parameters?

Parameters are the numerical values learned by a neural network during training.

They help determine how the model processes information and produces outputs.

### Example

A model described as having 7 billion parameters has approximately 7 billion learned numerical parameters.

Parameters are not the same as training examples, tokens, or documents.

### Why Are Parameters Important?

- They are part of the model's learned representations.
- They influence the model's capacity.
- Larger parameter counts can require more computational resources.
- Parameter count alone does not determine model quality.

---

## 13. What Is Temperature in LLMs?

Temperature is a generation setting that controls the randomness of token selection.

### Low Temperature

- More predictable outputs.
- Usually more consistent responses.
- Useful for tasks requiring stable output.

### High Temperature

- More varied outputs.
- More creative possibilities.
- Can produce less predictable responses.

### Example

Prompt:

"Write a creative story about a robot."

A lower temperature may produce a more predictable story, while a higher temperature may produce more varied wording and ideas.

**Important:** Temperature does not directly change the model's knowledge or training.

---

## 14. Applications of LLMs

LLMs are used across different industries.

| Industry | Applications |
|---|---|
| Healthcare | Medical documentation assistance |
| Education | AI tutors and learning assistants |
| Finance | Document analysis and report generation |
| Software Development | Code generation and debugging |
| Customer Support | Conversational support systems |
| Research | Summarization and information extraction |
| E-commerce | Product descriptions and customer assistance |
| Legal | Document summarization and review assistance |

---

## 15. Limitations of LLMs

Despite their capabilities, LLMs have important limitations.

### 15.1 Hallucinations

LLMs can generate information that sounds correct but is false or unsupported.

### 15.2 Knowledge Cutoff

A model's training data may not include recent information.

### 15.3 Context Limitations

Models have a finite context window and may not process unlimited information at once.

### 15.4 Bias

Models may reproduce biases present in training data.

### 15.5 Privacy Risks

Sensitive information should be handled carefully when using AI applications.

### 15.6 Computational Cost

Large models can require significant computing resources.

### 15.7 Lack of Guaranteed Accuracy

LLM outputs should be checked, especially in high-impact applications.

---

## 16. How Are LLMs Used in RAG?

LLMs are a central component of many RAG applications.

However, an LLM by itself may not know the latest information or private information stored in external documents.

RAG helps solve this problem by retrieving relevant information and providing it to the LLM as context.

### Basic RAG Architecture

```text
           User Question
                 |
                 v
         Query Processing
                 |
                 v
       Retrieve Relevant Documents
                 |
                 v
          Retrieved Context
                 |
                 v
          Prompt Construction
                 |
                 v
          Large Language Model
                 |
                 v
          Generated Answer
```

### Example

Suppose a company stores employee policies in PDF documents.

An employee asks:

"What is the company's annual leave policy?"

A RAG application can:

1. Search the relevant policy documents.
2. Retrieve the sections related to annual leave.
3. Add those sections to the LLM prompt.
4. Ask the LLM to generate an answer using the retrieved context.
5. Return the answer to the employee.

This helps the LLM answer questions using information from the company's documents.

---

## 17. Important LLM Terminology

| Term | Meaning |
|---|---|
| LLM | Large Language Model |
| Token | A unit of text processed by a model |
| Tokenization | Converting text into tokens |
| Transformer | Neural network architecture used in many modern LLMs |
| Self-Attention | Mechanism for learning relationships between tokens |
| Embedding | Numerical representation of data |
| Pretraining | Initial training on broad datasets |
| Fine-Tuning | Further training a pretrained model |
| Parameter | Learned numerical value in a neural network |
| Context Window | Amount of context a model can process |
| Temperature | Setting that influences generation randomness |
| Hallucination | False or unsupported generated information |
| Prompt | Input or instruction given to a model |
| Inference | Using a trained model to produce an output |

---

## 18. LLM Interview Questions and Answers

### Q1. What is an LLM?

An LLM is a Large Language Model trained on large amounts of text data to understand and generate human-like language.

### Q2. What architecture do many modern LLMs use?

Many modern LLMs use the Transformer architecture, which uses attention mechanisms to process relationships between tokens.

### Q3. What is tokenization?

Tokenization is the process of converting text into smaller units called tokens that a model can process.

### Q4. What is self-attention?

Self-Attention is a mechanism that helps a model understand relationships between different tokens in an input sequence.

### Q5. What is the difference between pretraining and fine-tuning?

Pretraining teaches a model general patterns from broad datasets. Fine-tuning further trains the pretrained model for particular tasks or behaviors.

### Q6. What is the difference between encoder-only and decoder-only models?

Encoder-only models focus on understanding input text, while decoder-only models are commonly used to generate text by predicting the next token.

### Q7. What is a context window?

A context window is the amount of information, generally measured in tokens, that a model can process during an interaction or generation.

### Q8. What are model parameters?

Parameters are numerical values learned during training that influence how a neural network processes information and produces outputs.

### Q9. What is temperature in an LLM?

Temperature is a generation setting that controls the randomness of token selection. Lower values generally produce more predictable outputs, while higher values allow more variation.

### Q10. What is hallucination in an LLM?

Hallucination occurs when an LLM generates information that appears convincing but is false or unsupported.

### Q11. How does RAG work with LLMs?

RAG retrieves relevant information from external sources and supplies it to an LLM as context so that the generated response can be grounded in that information.

### Q12. Does RAG require fine-tuning an LLM?

No. A standard RAG application can use a pretrained LLM without fine-tuning it.

---

## 19. Practice Questions

Try answering these questions without looking at the explanations above.

1. What is a Large Language Model?
2. How do LLMs generate text?
3. What is the Transformer architecture?
4. Explain self-attention in simple words.
5. What are Query, Key, and Value?
6. What is the difference between pretraining and fine-tuning?
7. Explain encoder-only, decoder-only, and encoder-decoder architectures.
8. What are tokens and tokenization?
9. What is a context window?
10. What are model parameters?
11. What is temperature?
12. Why are LLMs used in RAG applications?

### Practical Exercise

Try these activities using an AI assistant:

**Exercise 1:** Ask an LLM to explain the Transformer architecture in simple English.

**Exercise 2:** Give the same prompt with different temperature settings, if your chosen platform exposes that setting. Compare the outputs.

**Exercise 3:** Ask an LLM to summarize a long article and compare the summary with the original.

**Exercise 4:** Ask an LLM a question about a recent event and investigate whether its answer is accurate and up to date.

---

## 20. Key Takeaways

- LLM stands for Large Language Model.
- LLMs learn language patterns from large datasets.
- Many modern LLMs use the Transformer architecture.
- Self-Attention helps models understand relationships between tokens.
- Tokenization converts text into smaller units.
- Pretraining teaches general patterns.
- Fine-tuning adapts a pretrained model to particular tasks or behaviors.
- Context windows limit how much information a model can process.
- Temperature influences the randomness of generated outputs.
- RAG connects LLMs with external information sources.

---

## 21. Next Topic

Now that you understand Large Language Models, let's learn how they process text.

**Next:** [Tokens and Context Window](tokens-and-context-window.md)
