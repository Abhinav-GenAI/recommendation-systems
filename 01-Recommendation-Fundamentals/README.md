# 01. Recommendation Fundamentals 🎯📊

Recommendation systems are algorithms designed to suggest relevant items to users (products, movies, music, etc.).

## 1. The Two Pillars of RecSys 🏛️

*   **Content-Based Filtering**: Recommends items similar to what a user liked in the past (e.g., "You liked *Inception*, so you might like *Interstellar*").
*   **Collaborative Filtering (CF)**: Recommends items based on the behavior of similar users (e.g., "People who bought these shoes also bought these socks").

---

## 2. Evaluation Metrics (Crucial!) 📏

In RecSys, accuracy is not enough. We care about the **Rank** of the recommendations.
*   **Precision@K**: What % of the top K items were relevant?
*   **Recall@K**: What % of total relevant items were in the top K?
*   **NDCG (Normalized Discounted Cumulative Gain)**: Rewards the model for putting the most relevant items at the very top of the list.
*   **MRR (Mean Reciprocal Rank)**: The average of the reciprocal of the rank of the first correct recommendation.

---

## 3. The Recommendation Pipeline 🛠️

In production, we don't score 1 million items for every user. We use a two-stage approach:
1.  **Retrieval (Candidate Generation)**: Quickly narrow down 1 million items to ~100 candidates using simple heuristics or vector search.
2.  **Ranking (Re-ranking)**: Use a complex model (e.g., Gradient Boosted Trees or Deep Learning) to score and sort the 100 candidates.

---

## 🛠️ Essential Snippet (Simple Content-Based logic)

```python
from sklearn.metrics.pairwise import cosine_similarity

# similarity[i][j] is the similarity between item i and item j
similarity = cosine_similarity(item_features)

def get_recommendations(target_item_id, top_k=5):
    # Get indices of most similar items
    similar_indices = similarity[target_item_id].argsort()[-top_k-1:-1][::-1]
    return similar_indices
```

---

## 🚨 Summary
Fundamentals are about **Balance**. You need to balance **Exploitation** (recommending what the user likes) with **Exploration** (introducing new items to keep the user engaged).
