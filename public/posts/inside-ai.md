When you start working with Large Language Models (LLMs), it is easy to treat them like a smarter search engine. But have you ever wondered what actually happens inside an LLM when you ask it a question?

An LLM is built on neural networks and the Transformer architecture. It learns patterns from data during training, then uses those patterns to predict the next token when generating a response.

This is a practical breakdown of how LLMs work, with examples to make each concept easier to understand.

---

## 1. Neural Networks: The Foundation of LLMs

A **neural network** is a system that learns patterns from examples.

### Example: Cats vs. Dogs

Suppose we give a neural network different sets of pictures labelled as cats and dogs. Initially it makes predictions, and some will be wrong. It then learns from those mistakes by adjusting its **parameters**.

Parameters consist of **weights** and **biases**. Think of them as adjustable knobs that influence the network's predictions. As the network trains on more examples, the knobs are tuned to improve its results. Gradually it learns the patterns associated with dogs and uses them to make better predictions on a new picture of a dog.

> An untrained neural network gives poor results because its parameters have not yet been adjusted through training.

---

## 2. Transformer Architecture: The Engine Behind LLMs

A **Transformer** is a deep learning architecture that processes text, code, and other types of data by converting them into tokens.

Unlike older architectures such as RNNs, Transformers can process multiple tokens **in parallel** during training, which makes training far more efficient.

The most important mechanism behind Transformers is **attention**: it determines how relevant different tokens are to one another in a given context.

### Example: What Does "it" Refer To?

*"The animal did not cross the street because it was too tired."*

The model needs to work out what "it" refers to. Attention helps it connect "it" with "the animal".

### Query, Key and Value (QKV)

Attention uses three components:

| Component | Question it answers |
|---|---|
| **Query (Q)** | What information is this token looking for? |
| **Key (K)** | What information does another token offer? |
| **Value (V)** | What information should be passed along? |

The Query is compared with the Keys of other tokens to calculate relevance scores. Those scores decide how much weight each Value gets when the information is combined.

For example, to understand what "she" refers to, the model compares the Query for "she" with the Keys of the other tokens, then blends the most relevant Values into a better understanding of the context.

### Self-Attention

**Self-attention** lets each token consider the other tokens in the same sequence.

*"The bank was next to the river."*
*"I deposited money in the bank."*

The word "bank" means different things in each sentence. In the first, "river" provides the context. In the second, "deposited" and "money" do. Self-attention helps the Transformer capture these relationships instead of treating every word independently.

### Why Transformers Changed AI

RNNs processed tokens one after another. That made parallel training difficult and made it hard to preserve information from earlier parts of long sequences.

Transformers let tokens look at other tokens directly. This enables parallel processing during training and helps capture long-range relationships.

---

## 3. What Happens Inside a Transformer?

Before a Transformer can process text, the text has to become numbers. The steps below follow the path of an input through the model.

1. **Tokenisation** splits text into smaller pieces called tokens and maps each one to an integer ID.
2. **Token embeddings** convert those IDs into floating-point vectors the model can work with.
3. **Positional information** tells the model where each token sits in the sequence.
4. **Multi-head attention** runs several attention heads in parallel, each with its own Query, Key and Value projections, so each can learn different relationships.
5. **Residual connections and Layer Normalization (Add & Norm)** keep the original input flowing through and stabilize the values. They are applied after attention and again after the FFN.
6. **Feed-Forward Network (FFN)** processes each token's representation independently, refining what attention gathered.
7. **Linear layer and Softmax** produce scores for possible next tokens (logits) and convert them into probabilities.

Steps 1 to 3 happen once, at the start. Steps 4 to 6 (attention, Add & Norm, FFN) form one Transformer block, and that block is **stacked many times**, with each layer refining the representation further. Step 7 happens once, at the end, to produce the next-token probabilities.

### Example: Tokenising a Sentence

`Ekam is learning AI`

A tokenizer might turn this into something like:

`[44, 85, 424]`

These are illustrative IDs. Real tokenizers often split a name like "Ekam" into several tokens, so a real count would be higher. The numbers carry no meaning themselves; they are just lookup values.

### Embeddings and Order

Embeddings are learned representations, so semantically related words can end up with related vectors. "Learning" and "studying" may sit close together because they are used in similar ways in language.

Positional information matters because word order can change meaning. "Dog bites man" and "man bites dog" use the same words.

---

## 4. How LLMs Learn: Understanding Model Training

**Training** means giving the model data so it can learn patterns and improve its predictions. It happens in a loop:

| Step | What it does |
|---|---|
| **Forward pass** | One complete trip of the input through the network, producing a prediction |
| **Loss function** | Measures how far the prediction is from the expected result |
| **Backpropagation** | Works backwards through the network to calculate gradients, which show how each parameter affects the loss |
| **Gradient descent** | Uses those gradients to adjust the parameters so future predictions improve |

### Example: Predicting "Paris"

Suppose the model is completing *"The Eiffel Tower is in ___"*. If the expected answer is "Paris" but the model gives "London" a higher probability, the loss is high. Backpropagation and gradient descent then nudge the parameters so "Paris" becomes more likely next time.

### Self-Supervised Learning

**Self-supervised learning** lets the model learn from raw text without humans labelling every example. Take *"Artificial intelligence is changing the ___"*. The next token in the original text, such as "world", becomes the expected answer. The model learns by predicting tokens over and over and adjusting its parameters after each mistake.

---

## 5. Training vs. Inference: Learning vs. Using a Model

- **Training** teaches the model patterns from data. It involves forward passes, loss calculations, backpropagation, and parameter updates. It generally needs far more compute, because the model repeatedly processes examples, calculates gradients, and updates its parameters.
- **Inference** uses what the model has already learned to generate responses. When you ask ChatGPT a question, it processes your input with its learned parameters and predicts the next token.

Inference still runs embeddings, attention, and feed-forward networks. The difference is that during ordinary inference the model does **not** update its parameters after every question.

### Generalization

**Generalization** means handling new examples the model has never seen. A model trained on thousands of API-related questions should still be able to answer a new API question that was not in its training data.

---

## 6. How LLMs Generate Responses

LLMs generate text through **next-token prediction**. The Linear layer scores every possible next token (logits), and Softmax converts those scores into probabilities.

### Example: Completing a Sentence

Given the prompt *"The Eiffel Tower is in"*, the model might assign these illustrative probabilities:

| Next token | Probability |
|---|---|
| Paris | 85% |
| London | 15% |

The model can then select "Paris". That token is appended to the sequence, and the model predicts the next token from the updated context. This loop is called **autoregressive generation**, and it continues until the response is complete.

### Hallucination

A limitation of this approach is **hallucination**. When the model lacks reliable information, it may still produce a plausible-sounding answer based on patterns from training, even if that answer is wrong. This is why an LLM can sound confident while being inaccurate.

---

## Key Takeaways

- Neural networks learn patterns from examples by adjusting **weights and biases**.
- Transformers use **attention** to understand relationships between tokens.
- **Token embeddings** turn IDs into numbers, and **positional information** supplies sequence order.
- **Training** adjusts parameters using loss, backpropagation, and gradient descent.
- **Inference** uses the already-trained model to generate responses.
- LLMs predict the next token from probabilities, and **autoregressive generation** repeats this to build full responses.
- **Hallucinations** happen because predicting plausible text does not guarantee factual accuracy.
