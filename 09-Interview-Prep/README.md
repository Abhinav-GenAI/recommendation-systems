# 09. Recommendation Systems Interview Prep 🧠🎯

Interviewing for RecSys roles involves a mix of ML Theory, Engineering/System Design, and Product Intuition.

## 1. Core Theory Q&A 📖

*   **Q: How do you handle the "Cold-Start" problem for a new item?**
    - *A:* Use **Content-Based Filtering**. Map the new item into the same embedding space as existing items using its metadata (title, category, image).
*   **Q: Why use NDCG instead of Accuracy for ranking?**
    - *A:* Accuracy only cares if an item is relevant. NDCG cares *where* it is. An item at rank 1 is much more valuable than the same item at rank 10.
*   **Q: What is "Data Leakage" in sequential RecSys?**
    - *A:* Accidentally using future interactions to predict past ones (e.g., using a click from 5:00 PM to train a model predicting what a user did at 4:30 PM). Always use a **Time-Based Split**.

---

## 2. System Design Scenario 🏗️

*   **Scenario: Design a Recommendation System for Netflix.**
    - *A:* 
        1.  **Data**: User interactions (Implicit: watch time%, Explicit: Thumbs up).
        2.  **Retrieval**: Use Two-Tower models (User Tower, Movie Tower) to find top 200 candidates via Approximate Nearest Neighbor (ANN) search.
        3.  **Ranking**: Use a Deep FM or Wide & Deep model to score candidates based on rich features (user profile, time of day, device).
        4.  **Evaluation**: Track CTR (Click Through Rate) and Stay-Time in A/B tests.

---

## 3. Common Trade-offs ⚖️

*   **Exploration vs. Exploitation**: Using Multi-Armed Bandits (MAB) to show new/unknown items to users to gather data, potentially sacrificing immediate revenue for long-term intelligence.
*   **Static vs. Dynamic Features**: Balancing fixed attributes (User Age) with rapidly changing ones (User's last 5 searches).

---

## 🎯 RecSys Cheat Sheet
1. **Retrieval**: High Recall, Low Latency.
2. **Ranking**: High Precision, High Complexity.
3. **Embeddings**: The "Universal Language" of items.
4. **Metric**: NDCG is king.
