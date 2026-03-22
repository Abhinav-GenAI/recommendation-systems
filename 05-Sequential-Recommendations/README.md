# 05. Sequential Recommendations ⏳🎬

Standard RecSys treats interactions as a "bag of items." Sequential RecSys cares about the **Order** (e.g., buying a 'Phone' -> 'Phone Case' -> 'Screen Protector').

## 1. Markov Chains & RNNs ⛓️

*   **Markov Chains**: Assume the next item only depends on the *current* item. Great for short-term patterns.
*   **RNN/LSTM/GRU**: Capture longer-term dependencies. A user's sequence of clicks is fed into an LSTM to predict the $(N+1)$-th item.

---

## 2. Transformers for RecSys 🤖⚡

The current production standard. Transformers use **Self-Attention** to decide which past items are most relevant to the current one.
*   **SASRec (Self-Attentive Sequential Recommendation)**: Uses a uni-directional transformer (like GPT) to predict the next item.
*   **BERT4Rec**: Uses a bi-directional transformer (like BERT) with "Cloze task" (masking) to learn better item embeddings.

---

## 3. Session-Based Recommendation 🖱️

Recommending items to anonymous users based only on their behavior in the *current* session (no historical profile).

---

## 🛠️ Essential Snippet (Transformer logic)

```python
# SASRec uses Masked Multi-Head Attention
# Current Item Embedding attends to Previous Item Embeddings
# It ignores future items (causal masking)
output = transformer_block(sequence_embeddings, mask=causal_mask)
next_item_prob = output[:, -1, :] # Prediction based on the last hidden state
```

---

## 📊 Summary
Sequential modeling is about **Intent**. A user who just bought a camera is likely looking for lenses and tripods *right now*, regardless of what movies they liked 3 years ago.
