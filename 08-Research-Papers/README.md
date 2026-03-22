# 08. RecSys Research Papers: Foundational Reading 📜🧬

These papers defined the current state of the industry. Mastering them is essential for any RecSys Engineer.

## 1. Matrix Factorization Techniques for Recommender Systems (2009)
*   **Authors**: Koren, Bell, and Volinsky.
*   **Why it matters**: The "Bible" of Matrix Factorization. Explains how to handle biases and temporal dynamics.

## 2. Wide & Deep Learning for Recommender Systems (2016)
*   **Authors**: Cheng et al. (Google).
*   **Why it matters**: Introduced the concept of memorization + generalization. The blueprint for almost all industrial deep learning recommenders today.

## 3. Deep Neural Networks for YouTube Recommendations (2016)
*   **Authors**: Covington et al. (Google/YouTube).
*   **Why it matters**: Explains the two-stage **Retrieval + Ranking** architecture that handles billions of videos and users in real-time.

## 4. Self-Attentive Sequential Recommendation (SASRec) (2018)
*   **Authors**: Wang-Cheng Kang and Julian McAuley.
*   **Why it matters**: Showed that Transformers could outperform RNNs for sequential recommendation by capturing long-term dependencies of user behavior.

## 5. LightGCN: Simplifying and Powering Graph Convolution Network for Recommendation (2020)
*   **Authors**: Xiang Wang et al.
*   **Why it matters**: Proved that for RecSys, you don't need complex GCN layers; simple linear neighborhood aggregation is more effective and efficient.

---

## 💡 How to read them?
Focus on the **"Problem Definition"** and the **"Proposed Architecture"** diagrams. Don't get stuck on the math in the first pass—understand the *intuition* behind why the new model is better than the old one.
