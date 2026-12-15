When you start working with Large Language Models (LLMs), it is easy to treat them like a smarter search engine, or to assume they "remember" everything you say. In reality, they work in very specific ways: they predict tokens, they have a limited working memory, and they rely on external tools to stay grounded.

This is a practical breakdown of why LLMs behave the way they do, with examples to make each idea stick.

---

## 1. Why LLMs Guess Instead of Searching (and When They Hallucinate)

At their core, LLMs **predict** rather than **search**.

- A **search engine** looks through an index of existing web pages and retrieves matching sources.
- An **LLM** predicts the most likely next token, based on patterns it learned during training.

### Example: Ekam's Moon Landing

Suppose you search Google for "Ekam's moon landing experience". Google checks its index, finds no page about any such trip, and returns little or nothing relevant.

Now ask an LLM (base model), "What was Ekam's moon landing experience like?" By default it does not check whether the trip ever happened. Its job is to produce plausible text, so it may happily describe the liftoff, the first step onto the lunar dust, and the breathtaking view of Earth.

A response like that would send me *over the moon*. In reality, I'm not an astronaut. The closest I've been to the moon is looking at it.

> When a model generates plausible-sounding information that is not grounded in facts, that is called a **hallucination**.

---

## 2. Base Models vs. Assistants: Instructions, Tools, and RAG

A **base model** is the raw pretrained engine. Its only job is to predict the next token. On its own it is not much of an assistant: it does not reliably follow instructions, it cannot check live weather or query your database, and it knows nothing about your product rules.

To turn a base model into a useful AI assistant, engineers add more on top of it:

| Layer | What it does |
|---|---|
| **Post-training** | Instruction tuning and human-feedback training teach the model to follow requests and respond like an assistant |
| **System instructions** | Rules that shape behavior, tone, and boundaries |
| **Tools** | Calculators, APIs (such as a weather API), code execution, or databases that let the model take real actions |
| **RAG (Retrieval-Augmented Generation)** | Pulls relevant, up-to-date external documents into the prompt so the model answers from real evidence instead of only its static training data |

### Example: The Engine vs. the Full Car

A base model is a raw engine. It has plenty of horsepower (prediction power), but you cannot safely drive it anywhere. An AI assistant has the same horsepower plus a steering wheel, gears, and a dashboard (instructions, tools, and retrieval). Together they turn raw prediction into a reliable experience.

---

## 3. Tokens Aren't Words: Vocabularies, BPE, and Your Bill

LLMs do not read English words directly. Before any processing happens, a **tokenizer** breaks your input into smaller chunks called **tokens**. It then maps each chunk to a numeric **token ID** using a fixed vocabulary. These vocabularies are often built with subword methods such as **Byte Pair Encoding (BPE)**.

Two rules follow from this:

1. **Token IDs carry no meaning by themselves.** They are just lookup numbers assigned by the tokenizer.
2. **One word does not equal one token.** A word can be a single token or split into several. **Token fertility** (the average number of tokens a tokenizer produces per word) affects your API bill and how quickly you fill the model's memory.

### Example: Why Short Inputs Can Still Cost More

A name like "Ekam" may split into 2 or 3 tokens rather than 1. Emojis, code snippets, and non-English scripts also tend to break into many tokens. A short sentence is not automatically cheap, and the more tokens your input and output use, the more you pay.

### Try It Yourself

Paste any text into OpenAI's [Tokenizer tool](https://platform.openai.com/tokenizer) to see exactly how it gets split into tokens and token IDs. Try your name, an emoji, a line of code, or a sentence in another language, and compare the token counts.

---

## 4. Context Windows Are Working Memory, Not a Hard Drive

A **context window** is the model's temporary working memory for a single request or session. It is not permanent storage. One pool of tokens is shared across everything in the request:

- System prompts and instructions
- Your input and the conversation history
- Retrieved documents and tool outputs
- The model's generated output

If a conversation or pasted document exceeds the context window (**context window overflow**), the earlier parts are cut off or dropped. Once the model loses that context, it loses track of what was established, so it is much more likely to make wrong assumptions or hallucinate.

**Tip:** Keep prompts crisp and concise to avoid unnecessary bloat.

### Example: Losing Track of "He"

Consider the sentence: *"My friend is happy and he bought a car."*

If the part of the conversation that introduced "My friend" is pushed out of the context window, the model can no longer see it. It then has no way to know who "he" refers to.

---

## 5. From Rules to Agents: The Shift That Matters to Builders

AI has moved from rigid rule-based systems (if-else logic), to Machine Learning and Deep Learning, to Transformers and chat-based LLMs, and now to **agentic workflows**.

AI is no longer limited to one-off chatbot replies. Builders can connect LLMs with tools and workflow orchestrators (such as n8n, or coding agents like Claude Code) to run multi-step tasks autonomously until a goal is met, then pause for human verification.

### Example: An Automated Resume Optimization Pipeline

Instead of manually editing your resume for every job application, you can build an n8n agent workflow that:

1. Takes a Job Description (JD) and your base resume as inputs.
2. Analyzes the required keywords and role expectations.
3. Tailors your resume content to match the JD.
4. Sends the final draft to you for human review before you submit it.

---

## Key Takeaways

- LLMs **predict** text. They don't look facts up, which is why they can hallucinate.
- An assistant is a base model **plus** post-training, instructions, tools, and RAG.
- **Tokens are not words**, and they drive both cost and memory use.
- The **context window** is shared working memory. Overflow causes lost context and more mistakes.
- The practical shift is from "answer my prompt" to "run a repeatable workflow, then hand off for human review."
