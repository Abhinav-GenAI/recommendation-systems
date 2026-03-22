# 03. Deep Learning for RecSys 🧠🔥

Deep Learning allows us to capture non-linear relationships and high-order feature interactions that Matrix Factorization misses.

## 1. Neural Collaborative Filtering (NCF) 🧬

NCF replaces the simple Dot Product of Matrix Factorization with a Neural Network.
- **Layers**: Embedding Layer -> Multi-Layer Perceptron (MLP) -> Output Layer.
- **Why?**: MLPs can learn complex interaction patterns between users and items.

---

## 2. Wide & Deep Learning 🏗️

Developed by Google, this combines the best of both worlds:
*   **Wide Part**: Linear model for "Memorization" (e.g., users who bought 'Milk' often buy 'Eggs').
*   **Deep Part**: Deep neural network for "Generalization" (e.g., suggesting a 'Fruit' to someone who likes 'Vegetables' because they share latent features).

---

## 3. AutoRec: Autoencoders for RecSys 🔄

Using an Autoencoder to "complete" the sparse user-item matrix.
- The input is a sparse rating vector.
- The hidden layer learns a compressed representation.
- The output layer reconstructs the full (dense) rating vector.

---

## 🛠️ Essential Snippet (Embedding Layer Concept)

```python
import torch.nn as nn

class SimpleRecommender(nn.Module):
    def __init__(self, n_users, n_items, emb_dim=64):
        super().__init__()
        self.user_emb = nn.Embedding(n_users, emb_dim)
        self.item_emb = nn.Embedding(n_items, emb_dim)
        self.fc = nn.Linear(emb_dim * 2, 1) # Combine features
        
    def forward(self, user_ids, item_ids):
        u = self.user_emb(user_ids)
        i = self.item_emb(item_ids)
        x = torch.cat([u, i], dim=-1)
        return self.fc(x)
```

---

## 📈 Summary
Deep Learning is essential for **Heterogeneous Data**. While MF only handles User/Item IDs, DL easily integrates text (item descriptions), images (product photos), and tabular data (user age, location).
