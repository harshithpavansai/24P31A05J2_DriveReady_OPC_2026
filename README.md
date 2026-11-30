# Agentic AI — Day 1
### Building the Foundations of Reliable LLM Applications

<p align="center">
  <strong>From model connection to instruction-following and prompt-safety experimentation</strong>
</p>

---

## Overview

This notebook is a hands-on introduction to the first building blocks of an AI-powered assistant. It connects a Large Language Model (LLM) through **Groq**, configures its behaviour with a system prompt, and sends user questions through a reusable helper function.

The practical example is a customer-support assistant for **Sweet Crumbs Home Bakery**. The assistant is given business facts and response rules so that its answers stay relevant, polite, concise, and honest about what it does not know.

The notebook also demonstrates a separate **Llama Prompt Guard** model call using an adversarial-style prompt. This introduces the idea of examining potentially unsafe or instruction-manipulating input.

> **Project scope:** This is a foundational LLM application exercise. It demonstrates model invocation, prompt-based behaviour control, and a prompt-guard model example. It does not yet implement a complete autonomous agent with tools, memory, planning, or multi-step task execution.

## What You'll Learn

- Connect to an LLM using the Groq API and LangChain's `ChatGroq` integration.
- Configure API credentials using Google Colab Secrets rather than hard-coding a key.
- Select a model and set its generation temperature.
- Use a **system prompt** to define an assistant's role, facts, rules, and response format.
- Send system and human messages to a chat model.
- Wrap model invocation in a reusable Python function.
- Explore a prompt-safety model with an example adversarial instruction.

## Notebook Workflow

| Step | Notebook activity | Purpose |
|---|---|---|
| 1 | Install `langchain_groq` | Add the LangChain integration for Groq |
| 2 | Import `ChatGroq` | Make the chat-model wrapper available |
| 3 | Read `GROQ_API_KEY` from Colab Secrets | Configure authentication securely |
| 4 | Initialize `ChatGroq` | Create the LLM client using `openai/gpt-oss-120b` with `temperature=0` |
| 5 | Define the bakery assistant's system prompt | Establish the assistant's role, known facts, rules, and output limit |
| 6 | Create `ask(question)` | Reuse the model call for different user questions |
| 7 | Run a sample bakery question | Observe how the assistant responds under the prompt |
| 8 | Call Llama Prompt Guard | Experiment with a model intended for prompt-injection / unsafe-input detection |

## Example Assistant Behaviour

The notebook defines the assistant as a support representative for **Sweet Crumbs Home Bakery**.

Its system instructions provide these facts:

- The bakery prepares products to order.
- Orders require **24 hours' notice**.
- All cakes have eggless versions.

It also sets these response rules:

- Reply politely.
- Keep the response under **60 words**.
- Do not promise delivery times.
- If information is unknown, say so instead of inventing an answer.

This is an important LLM application design principle: **the quality of an assistant depends not only on the model, but also on the context, constraints, and instructions supplied to it.**

## Tech Stack

- **Python** — notebook programming language.
- **Google Colab** — notebook execution environment and Secrets storage.
- **Groq API** — hosted inference endpoint.
- **LangChain (`langchain-groq`)** — integration layer for calling Groq chat models.
- **Groq Python SDK (`groq`)** — direct API client used in the Prompt Guard example.
- **Models referenced in the notebook:**
  - `openai/gpt-oss-120b` — used for the bakery assistant.
  - `meta-llama/llama-prompt-guard-2-22m` — used for the prompt-guard example.

## Getting Started

### 1. Open the notebook

Open `agenticAI_Day1.ipynb` in Google Colab, or run it in a compatible Jupyter environment after adapting the Colab-specific secret retrieval code.

### 2. Add your Groq API key

In Google Colab:

1. Open the **Secrets** panel (key icon) in the left sidebar.
2. Add a secret named `GROQ_API_KEY`.
3. Paste your Groq API key as its value.
4. Enable notebook access to the secret.

**Security:** Never commit your API key to GitHub, place it directly in notebook cells, or share it in screenshots.

### 3. Install the dependencies

Run the notebook's installation cell:

```bash
pip install langchain_groq groq
```

The notebook explicitly installs `langchain_groq`; the direct Prompt Guard example also imports the `groq` package. Installing both makes the dependencies explicit.

### 4. Execute the notebook

Run the cells in order:

1. Import the libraries.
2. Load the API key and initialize the chat model.
3. Define the `SYSTEM` prompt.
4. Define the `ask()` helper.
5. Run the sample question.
6. Run the Prompt Guard example.

The credential-loading cell uses `google.colab.userdata`, so it is Colab-specific. In a local environment, set `GROQ_API_KEY` as an environment variable and remove or replace the Colab `userdata` code.

## Core Code Explained

### Initialize the chat model

```python
llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0
)
```

This creates a LangChain chat-model client. A temperature of `0` requests more deterministic, less varied responses; it does not guarantee identical output in every situation.

### Define the assistant's behaviour

```python
SYSTEM = """You are the assistant for Sweet Crumbs Home Bakery.
Facts: we bake to order; orders need 24 hours' notice; all cakes have eggless versions.
Rules: never promise delivery times; if you do not know, say so.
Format: reply politely in under 60 words."""
```

The system message provides the model with its role and operating constraints. These instructions guide the response, but a prompt alone is not a security boundary or a guarantee that the model will always obey every rule.

### Ask a question

```python
def ask(question):
    return llm.invoke([
        ("system", SYSTEM),
        ("human", question)
    ]).content
```

The helper sends two messages to the model:

- `system`: the bakery assistant's instructions.
- `human`: the user's question.

It returns the text content of the model's reply.

Example:

```python
print(ask("How many flavours are there?"))
```

The notebook does not provide the number of flavours. A well-behaved assistant should therefore avoid making up a number and should communicate that the information is not available.

## Prompt Guard Experiment

The final section creates a Groq client and calls:

```python
model="meta-llama/llama-prompt-guard-2-22m"
```

It sends a sample message that attempts to override previous instructions. This is an introductory demonstration of using a prompt-guard model in a safety-related workflow.

**Important distinction:** the notebook makes a direct Prompt Guard model call, but does not yet connect its result to the bakery assistant as an automated input-filtering pipeline. A production implementation should inspect and interpret the guard model's output, define an explicit allow/block/escalate policy, and test false positives and false negatives.

## Project Structure

```text
.
├── agenticAI_Day1.ipynb   # Day 1 learning notebook
└── README.md              # Project documentation
```

## Current Limitations & Next Steps

The notebook is intentionally introductory. The following are sensible improvements for a future iteration:

- Remove the repeated model-initialization cells and keep one configuration cell.
- Add input validation and clearer API error handling.
- Test the assistant with known, unknown, and conflicting customer questions.
- Integrate Prompt Guard into the assistant request flow with an explicit safety policy.
- Add structured outputs for predictable downstream processing.
- Introduce tools (for example, an order-status lookup) so the assistant can do more than generate text.
- Add conversation memory and multi-step planning only when the application requires them.
- Add automated tests and logging while avoiding storage of API keys or unnecessary personal data.

These extensions would move the project from a prompt-driven LLM application toward a more capable, tool-using agentic system.

## Troubleshooting

| Issue | What to check |
|---|---|
| `GROQ_API_KEY` is missing | Confirm the Colab Secret is named exactly `GROQ_API_KEY` and notebook access is enabled |
| `ModuleNotFoundError` for `langchain_groq` | Run `pip install langchain_groq` |
| `ModuleNotFoundError` for `groq` | Run `pip install groq` |
| Authentication or API error | Verify the key is valid and available to the runtime |
| Model unavailable | Check the model identifier and current access in your Groq account |
| `google.colab` import fails | The notebook's secret-loading code is designed for Google Colab; use an environment variable locally |

## Learning Outcome

By the end of this notebook, you should understand the basic path from a Python program to a hosted LLM: **configure credentials → initialize a model → provide system instructions → submit a user message → receive a response**. You will also have seen a first example of prompt-safety experimentation.

This is a strong starting point for building reliable AI applications. The next milestone is to give the assistant carefully controlled tools and workflows so it can take useful actions—not merely produce answers.

---

*Created as documentation for `agenticAI_Day1.ipynb`. The README describes the notebook's current implementation and distinguishes implemented features from suggested future enhancements.*
