# 04. Graph-Based Recommendations 🕸️🧬

Recommendation can be viewed as "Link Prediction" in a graph where Users and Items are nodes, and interactions are edges.

## 1. Why Graphs? ❓

Graphs naturally capture **High-Order Connectivity**.
*   **1st Order**: User A likes Item X.
*   **2nd Order**: User B also likes Item X (User A and B are similar).
*   **3rd Order**: User B likes Item Y (User A might like Item Y too!).

---

## 2. Graph Neural Networks (GNNs) 🏗️

GNNs perform **Message Passing**. Each node updates its representation by aggregating info from its neighbors.
*   **PinSage (Pinterest)**: A random-walk GNN that operates on billions of nodes/edges for visual discovery.
*   **LightGCN**: A simplified GCN designed specifically for RecSys by removing non-linear activations and weight matrices, focusing purely on neighborhood smoothing.

---

## 3. Random Walk Methods 🚶‍♂️

*   **Personalized PageRank (PPR)**: Calculates "importance" of items starting from a specific user node.
*   **DeepWalk / Node2Vec**: Learning node embeddings by treating random walks as "sentences" and using Word2Vec.

---

## 🛠️ Essential Snippet (Graph Representation)

```python
import torch_geometric.data as data
from torch_geometric.nn import GCNConv

# Edges connect Users (0-999) to Items (1000-2000)
edge_index = torch.tensor([[u_id1, u_id2], [i_id1, i_id2]], dtype=torch.long)
graph = data.Data(edge_index=edge_index)

# GNN Layer
conv = GCNConv(in_channels=64, out_channels=64)
x_updated = conv(x, edge_index)
```

---

## 🏁 Summary
Graph-based methods are the state-of-the-art for **Relational Data**. They excel at finding "hidden" connections that standard collaborative filtering misses by traversing the multi-hop landscape of the user-item graph.
