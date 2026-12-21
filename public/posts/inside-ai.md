When you start working with Large Language Models (LLMs), it is easy to treat them like a smarter search engine. But have you ever wondered what actually happens inside an LLM when you ask it a question?

An LLM is built on neural networks and Transformer architecture. It learns patterns from data during training and uses those learned patterns to predict the next token when generating a response.

This is a practical breakdown of how LLMs work, with examples to make each concept easier to understand.

---

## 1. Neural Networks: Learning Patterns from Examples

A **neural network** is a system that learns patterns from examples.

### Example: Cats vs. Dogs

If we provide different sets of pictures labelled as cats and dogs, the neural network initially makes predictions. Some predictions will be incorrect. It then learns from those mistakes by adjusting its **parameters**.

Parameters consist of **weights and biases**. You can think of them as adjustable knobs that influence the network's predictions. As the network trains on more examples, these parameters are adjusted to improve its results.

The network gradually learns patterns associated with dogs and uses those patterns to make better predictions when it sees a new picture of a dog.

> An untrained neural network may give incorrect results because its parameters have not yet been adjusted through training.

---

## 2. Transformers and Attention: The Engine Behind LLMs

A **Transformer** is a deep learning architecture that processes text, code and other types of data by converting them into tokens.

Unlike older architectures such as RNNs, Transformers can process multiple tokens **in parallel** during training. This makes training more efficient.

The most important mechanism behind Transformers is **attention**. Attention determines how relevant different tokens are to one another in a given context.

### Example: What Does "it" Refer To?

> "The animal did not cross the street because it was too tired."

Here, the model needs to understand what "it" refers to. Attention helps it identify the relationship between "it" and "the animal".

### Query, Key and Value (QKV)

Attention uses three important components:

| Component | What it asks |
|---|---|
| **Query (Q)** | What information is this token looking for? |
| **Key (K)** | What information does another token offer? |
| **Value (V)** | What information should be passed along? |

The Query is compared with the Keys of other tokens to calculate relevance scores. These scores determine how much importance should be given to each Value.

For example, if the model wants to understand what "she" refers to, its Query is compared with the Keys of other tokens. The resulting attention scores help combine the relevant Values to build a better understanding of the context.

### Self-Attention

**Self-attention** allows each token to consider other tokens within the same sequence.

> "The bank was next to the river."
>
> "I deposited money in the bank."

The word "bank" has different meanings in these sentences. In the first sentence, "river" provides useful context. In the second, "deposited" and "money" provide useful context.

Self-attention helps the Transformer understand these relationships instead of treating every word independently.

### Why Transformers Changed AI

Older architectures such as RNNs processed tokens sequentially, one after another. This made parallel training difficult and could make it challenging to preserve information from earlier parts of long sequences.

Transformers use attention to allow tokens to consider other tokens directly, making parallel processing during training possible and helping capture long-range relationships.

---

## 3. Inside a Transformer: From Text to Next-Token Scores

Before a Transformer can process text, the text needs to be converted into numerical representations. Here is the journey, step by step:

1. **Tokenisation** splits text into smaller pieces called tokens and maps those tokens to integer IDs.
2. **Token embeddings** convert token IDs into floating-point numerical vectors so the model can process them.
3. **Positional information** tells the model where each token appears in the sequence.
4. **Multi-head attention** lets multiple attention heads work in parallel, each learning different relationships between tokens.
5. **Residual connections and Layer Normalization** preserve the original input and stabilize the values flowing through the network.
6. **Feed-Forward Network (FFN)** refines the information gathered through attention, processing each token's representation independently.
7. **Linear layer and Softmax** produce scores for possible next tokens (logits) and convert them into probabilities.

These operations are repeated across multiple Transformer layers.

### Tokenisation

For example, take this sentence:

`Ekam is learning AI`

A tokenizer might convert this into something like:

`[44, 85, 424]`

These are illustrative token IDs. The IDs themselves do not carry meaning; they are simply lookup numbers.

### Embeddings and Position

These vectors contain learned representations of tokens. Semantically related words may develop related representations. For example, "learning" and "studying" may have related representations because of how they are used in language.

Positional information is important because the order of words can change the meaning of a sentence.

### Attention, Add & Norm, and the FFN

Multiple attention heads use their own Query, Key and Value projections to capture different aspects of the input.

After attention, we have residual connections and Layer Normalization. Residual connections help preserve the original input information by adding it back to the output of a layer. Layer Normalization helps stabilize the values flowing through the network.

The Feed-Forward Network (FFN) then processes each token's representation independently, refining the information gathered through attention.

### The Output Layer

Finally, the Linear layer produces scores for possible next tokens. These scores are called **logits**. Softmax converts the logits into probabilities, helping the model select the next token.

> **See it in action:** Explore an interactive 3D walkthrough of a Transformer at [bbycroft.net/llm](https://bbycroft.net/llm).

---

## 4. How LLMs Learn: Loss, Backpropagation and Gradient Descent

Training an LLM means providing it with data so it can learn patterns and improve its predictions. It works in a loop:

| Step | What it does |
|---|---|
| **Forward pass** | One complete trip of the input through the neural network, producing a prediction |
| **Loss function** | Measures how far the model's prediction is from the expected result |
| **Backpropagation** | Works backwards through the network to calculate gradients |
| **Gradient descent** | Uses those gradients to adjust the model's parameters so future predictions become more accurate |

### Example: Predicting "Paris"

Suppose the model is trying to predict the next word in:

> "The Eiffel Tower is in ___"

If the expected answer is "Paris", but the model assigns a higher probability to "London", the loss will be higher.

Backpropagation calculates gradients, which indicate how changes to the model's parameters affect the loss.

### Gradient Descent: Tuning the Radio

Think of it like tuning an old radio. You turn the knob a little, listen to see whether the signal gets clearer or noisier, and keep tweaking in the direction that improves it until you catch the best frequency.

Gradient descent does the same thing with the model's parameters: it tweaks the knobs bit by bit, guided by the gradients, until the loss (the static) is as low as possible.

### Self-Supervised Learning

**Self-supervised learning** allows the model to learn from raw text without requiring humans to label every training example.

> "Artificial intelligence is changing the ___"

The next token from the original text, such as "world", becomes the expected answer. The model learns by repeatedly predicting tokens and adjusting its parameters based on its mistakes.

---

## 5. Training vs. Inference: Learning vs. Using a Model

**Training** means teaching the LLM to learn patterns from data. It involves forward passes, loss calculations, backpropagation and parameter updates. It generally requires more computational power because the model repeatedly processes examples, calculates gradients and updates its parameters.

**Inference**, on the other hand, means using what the model has already learned to generate responses. When you ask ChatGPT a question, it processes your input using its learned parameters and predicts the next token.

Inference still involves operations such as embeddings, attention and feed-forward networks. However, during ordinary inference, the model does not update its learned parameters after every question.

The main difference is simple:

| | What happens |
|---|---|
| **Training** | The model learns from data |
| **Inference** | The model uses what it has already learned |

### Generalization

Another important concept is **generalization**. This means the model should be able to handle new examples it has never encountered during training.

For example, if a model has been trained on thousands of API-related questions, it should still be able to answer a new API question that it has never seen before.

---

## 6. Generating Responses, One Token at a Time

LLMs generate responses through a process called **next-token prediction**.

The Linear layer produces scores for each possible next token. These scores are called logits, and Softmax converts them into probabilities.

### Example: Completing a Sentence

If the model receives the prompt:

> "The Eiffel Tower is in"

It might assign illustrative probabilities like:

| Next token | Probability |
|---|---|
| Paris | 85% |
| London | 15% |

The model can then select "Paris" as the next token.

### Autoregressive Generation

Once a token is selected, it is added to the existing sequence. The model then predicts the next token using the updated sequence as context.

This process is called **autoregressive generation**. The model keeps predicting and adding tokens until the response is complete.

### Hallucination

One limitation of LLMs is **hallucination**. It can happen when someone asks a question and the model does not have reliable information to answer it. The model may still generate a plausible-sounding response based on patterns it learned during training, even if the answer is incorrect.

This is why an LLM can sound confident while providing inaccurate information.

---

## Key Takeaways

- Neural networks learn patterns from examples by adjusting **weights and biases**.
- Transformers use **attention** to understand relationships between tokens.
- Token embeddings convert token IDs into numerical representations, while positional information provides sequence order.
- **Training** adjusts model parameters using loss, backpropagation and gradient descent.
- **Inference** uses the already-trained model to generate responses.
- LLMs predict the next token using probabilities, and **autoregressive generation** repeats this process to produce complete responses.
- **Hallucinations** happen because predicting plausible text does not automatically guarantee factual accuracy.
