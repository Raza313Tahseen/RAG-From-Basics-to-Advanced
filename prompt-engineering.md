# Prompt Engineering

## 1. What Is Prompt Engineering?

Prompt Engineering is the process of designing and improving instructions given to an AI model to get useful, accurate, and relevant responses.

A prompt is the input or instruction provided to an AI model.

Prompt engineering helps us communicate clearly with LLMs so they can understand what we want them to do.

**Example:**

Weak prompt:

```text
Explain Python.
```

Improved prompt:

```text
Act as a Python instructor.
Explain Python to a beginner in simple English.
Include:
1. What Python is
2. Its main features
3. Three real-world applications
4. A simple code example
```

The second prompt provides more direction and context.

## 2. Why Is Prompt Engineering Important?

LLMs generate responses based on the instructions and context they receive.

A poorly written prompt may produce:
- Unclear answers
- Irrelevant information
- Incomplete responses
- Incorrect assumptions
- Unwanted output formats

A well-designed prompt can improve:
- Response relevance
- Clarity
- Consistency
- Output structure
- Task completion

Prompt engineering is especially important when building AI applications, agents, and RAG systems.

## 3. Main Components of a Good Prompt

A well-structured prompt can contain the following components:

### 1. Role

Defines the role the model should perform.

Example:

```text
You are an experienced Python developer.
```

### 2. Task

Explains what the model needs to do.

Example:

```text
Explain how Python decorators work.
```

### 3. Context

Provides background information that helps the model understand the task.

Example:

```text
The explanation is for someone who knows basic Python but is new to advanced concepts.
```

### 4. Constraints

Defines rules or limitations.

Example:

```text
Use simple English.
Keep the explanation under 300 words.
Avoid unnecessary technical terminology.
```

### 5. Output Format

Defines how the response should be structured.

Example:

```text
Return the answer using:
- Definition
- Explanation
- Code example
- Key takeaways
```

## 4. Basic Prompt Structure

A simple prompt structure looks like this:

```text
Role:
[Define the role]

Task:
[Explain what the model should do]

Context:
[Provide relevant background information]

Constraints:
[Define limitations and rules]

Output Format:
[Specify the expected response format]
```

Not every prompt needs all these components. Use the parts that are relevant to the task.

## 5. Types of Prompting Techniques

Several prompting techniques are commonly used with LLMs.

### 1. Zero-Shot Prompting

Zero-shot prompting means asking a model to perform a task without providing examples.

**Example:**

```text
Classify the following review as Positive, Negative, or Neutral.

Review:
"The product quality is excellent."
```

The model performs the task using its existing learned capabilities.

**Use cases:**
- Text classification
- Summarization
- Translation
- Question answering

### 2. One-Shot Prompting

One-shot prompting provides one example to guide the model.

**Example:**

```text
Classify the sentiment of the review.

Example:
Review: "I love this product."
Sentiment: Positive

Now classify:
Review: "The service was terrible."
Sentiment:
```

The example helps the model understand the expected task and output.

### 3. Few-Shot Prompting

Few-shot prompting provides multiple examples before asking the model to perform a task.

**Example:**

```text
Classify each review as Positive or Negative.

Review: "Excellent customer service."
Sentiment: Positive

Review: "The delivery was very slow."
Sentiment: Negative

Review: "I am happy with my purchase."
Sentiment: Positive

Now classify:
Review: "The product stopped working."
Sentiment:
```

The model uses the examples as guidance.

**When is it useful?**

Few-shot prompting is useful when:
- A task has a specific output pattern.
- You need consistent formatting.
- The task is difficult to explain using instructions alone.

### 4. Chain-of-Thought Prompting

Chain-of-thought prompting encourages a model to work through intermediate reasoning steps for a task.

It is often discussed in the context of mathematical and logical problem-solving.

**Example:**

```text
Solve this problem carefully.

A shop has 20 apples.
It sells 8 apples and then buys 5 more.

What is the final number of apples?

Provide the answer with a brief explanation.
```

The expected answer is 17 apples.

For applications, it is often better to request a concise explanation or verifiable steps rather than rely on an unverified reasoning narrative.

### 5. Role-Based Prompting

Role-based prompting gives the model a specific role or perspective.

**Example:**

```text
You are an AI/ML engineer.

Explain the difference between supervised learning
and unsupervised learning to a beginner.
```

It helps establish the style and perspective of the response.

### 6. Structured Output Prompting

Structured output prompting asks the model to return information in a defined format.

**Example:**

```text
Extract the following information from the text.

Return JSON with these fields:
{
  "name": "",
  "email": "",
  "skills": []
}

Text:
"John is a Python developer.
His email is john@example.com.
He knows Python, SQL, and FastAPI."
```

The model is instructed to return structured information.

For production applications, use supported structured-output features or schema validation when available instead of relying only on prompt instructions.

## 6. What Is Prompt Chaining?

Prompt chaining means dividing a complex task into multiple smaller prompts.

The output of one prompt becomes the input to another prompt.

**Example:**

Suppose you want to create a summary of a research paper.

```text
Prompt 1:
Extract the main points from the research paper.

        |
        v

Prompt 2:
Identify the important findings and limitations.

        |
        v

Prompt 3:
Create a concise summary using the extracted information.
```

**Benefits:**
- Breaks complex tasks into smaller steps.
- Makes workflows easier to manage.
- Allows intermediate outputs to be checked.
- Helps isolate errors.

## 7. What Is Prompt Template?

A prompt template is a reusable prompt containing placeholders for dynamic information.

Instead of writing a new prompt every time, an application fills in the required values.

**Example:**

```text
You are an AI assistant.

Answer the following question using the provided context.

Context:
{context}

Question:
{question}

Provide a clear and concise answer.
```

Here:
- `{context}` contains retrieved information.
- `{question}` contains the user's question.

Prompt templates are commonly used in LangChain and other LLM application frameworks.

## 8. What Is System Prompt and User Prompt?

LLM applications often use different message roles.

### System Prompt

Provides high-level instructions about the model's behavior.

Example:

```text
You are a helpful AI assistant.
Answer clearly and use simple English.
```

### User Prompt

Contains the user's actual request.

Example:

```text
Explain what Retrieval-Augmented Generation is.
```

### Assistant Response

Contains the response generated by the model.

Example:

```text
RAG is a technique that retrieves relevant external
information and uses it to generate an answer.
```

These roles help organize conversations and instructions. Exact role behavior depends on the model and API.

## 9. What Is Context in Prompt Engineering?

Context is the information provided to the model to help it complete a task.

Context can include:
- Previous conversation messages
- User-provided information
- Retrieved documents
- Instructions
- Examples
- Structured data

**Example:**

Without context:

```text
What is its refund policy?
```

The model may not know what "its" refers to.

With context:

```text
Company: ABC Store

Refund Policy:
Customers can request a refund within 30 days
of purchase if the product is unused.

Question:
What is the refund policy?
```

The model now has relevant information to answer the question.

## 10. What Is Prompt Engineering in RAG?

Prompt engineering plays an important role in Retrieval-Augmented Generation.

In RAG, the system retrieves relevant information from external documents and passes it to the LLM.

The prompt combines:
- System instructions
- Retrieved context
- User question
- Response requirements

### Example RAG Prompt

```text
You are a document question-answering assistant.

Answer the user's question using only the
provided context.

If the answer is not available in the context,
clearly say that you do not have enough information.

Context:
{context}

Question:
{question}

Instructions:
- Use simple English.
- Do not invent information.
- Keep the answer relevant.
- Mention the source when source information is available.
```

### RAG Prompt Workflow

```text
User Question
      |
      v
Document Retrieval
      |
      v
Relevant Context
      |
      v
Prompt Template
      |
      v
LLM
      |
      v
Generated Answer
```

A good RAG prompt helps the model use retrieved information appropriately and reduces unsupported answers.

However, prompt instructions alone cannot guarantee factual accuracy. Retrieval quality, source quality, and evaluation are also important.

## 11. Common Prompt Engineering Mistakes

### 1. Unclear Instructions

Weak:

```text
Explain AI.
```

Better:

```text
Explain Artificial Intelligence to a beginner
using three simple real-world examples.
```

### 2. Missing Context

A model may not understand what information a question refers to.

Provide the necessary background information.

### 3. Too Many Unnecessary Instructions

Adding irrelevant instructions can make prompts confusing.

Keep prompts clear and focused.

### 4. No Output Format

If you need JSON, a table, or bullet points, specify the expected format.

### 5. Missing Constraints

If the model should use only supplied documents, explicitly state that requirement.

### 6. Not Testing Prompts

A prompt that works for one example may fail on other inputs.

Test prompts with different examples and edge cases.

## 12. Best Practices for Prompt Engineering

- Use clear and specific instructions.
- Provide relevant context.
- Define the expected output format.
- Include examples when useful.
- Avoid ambiguous language.
- Set appropriate constraints.
- Test prompts with different inputs.
- Validate structured outputs.
- Avoid including unnecessary information.
- Evaluate the results before using prompts in production.

## 13. Prompt Engineering vs Fine-Tuning

Prompt engineering and fine-tuning are two different ways of adapting model behavior.

| Prompt Engineering | Fine-Tuning |
|---|---|
| Changes the instructions given to a model | Updates model parameters through additional training |
| Usually does not require model training | Requires a training process |
| Can be changed quickly | Requires prepared training data and resources |
| Useful for task instructions and output control | Useful for adapting a model to specific patterns or tasks |

Prompt engineering is often the first approach to try because it does not require updating model weights.

## 14. Important Terms

| Term | Meaning |
|---|---|
| Prompt | Input or instruction given to an LLM |
| Prompt Engineering | Designing and improving prompts |
| Zero-Shot | Performing a task without examples |
| One-Shot | Providing one example |
| Few-Shot | Providing multiple examples |
| Chain-of-Thought | Prompting technique involving intermediate reasoning |
| Prompt Chaining | Connecting multiple prompts into a workflow |
| Prompt Template | Reusable prompt with placeholders |
| System Prompt | High-level instructions for model behavior |
| Context | Background information provided to the model |
| Structured Output | Response in a predefined format |

## 15. Common Interview Questions

**Q1. What is prompt engineering?**

Prompt engineering is the process of designing and improving instructions given to an LLM to obtain useful and relevant responses.

**Q2. What is zero-shot prompting?**

Zero-shot prompting asks a model to perform a task without providing examples.

**Q3. What is few-shot prompting?**

Few-shot prompting provides multiple examples to guide the model's response.

**Q4. What is the difference between one-shot and few-shot prompting?**

One-shot uses one example, while few-shot uses multiple examples.

**Q5. What is prompt chaining?**

Prompt chaining divides a complex task into smaller steps, where the output of one prompt is used as input for another.

**Q6. What is a prompt template?**

A prompt template is a reusable prompt with placeholders for dynamic information such as context and user questions.

**Q7. What is the difference between system and user prompts?**

A system prompt provides high-level behavior instructions, while a user prompt contains the user's specific request.

**Q8. How is prompt engineering used in RAG?**

It combines retrieved document context with the user's question and instructions to help an LLM generate a relevant answer.

**Q9. Does prompt engineering guarantee correct answers?**

No. Prompt engineering can improve response quality, but models can still produce incorrect or unsupported information.

**Q10. What is the difference between prompt engineering and fine-tuning?**

Prompt engineering changes the input instructions, while fine-tuning updates model parameters through additional training.

## 16. Practice Exercises

1. Write a prompt that explains Python to a beginner.
2. Create a zero-shot sentiment classification prompt.
3. Create a few-shot prompt with three sentiment examples.
4. Write a prompt that extracts name, email, and skills as JSON.
5. Create a reusable prompt template using `{context}` and `{question}`.
6. Write a RAG prompt that answers only from retrieved documents.
7. Improve a vague prompt by adding role, task, context, and output format.
8. Test one prompt with five different inputs and compare the results.

## 17. Key Takeaways

- Prompt engineering improves how we communicate with LLMs.
- A good prompt includes clear instructions and relevant context.
- Zero-shot, one-shot, and few-shot prompting use different numbers of examples.
- Prompt chaining breaks complex tasks into smaller steps.
- Prompt templates make prompts reusable.
- System prompts define high-level behavior.
- Prompt engineering is an important part of RAG applications.
- Testing and evaluating prompts is essential for reliable applications.

## 18. What's Next?

Now that we understand prompt engineering, the next topic is **RAG vs Fine-Tuning**.

We will learn how these two approaches differ, when to use each one, and how they can work together.

[Next: RAG vs Fine-Tuning](rag-vs-fine-tuning.md)
