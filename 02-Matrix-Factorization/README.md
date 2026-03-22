# 02. Matrix Factorization (Latent Factor Models) 🗃️📉

Matrix Factorization is the classic approach to Collaborative Filtering. It decomposes a large, sparse User-Item interaction matrix into two smaller, dense matrices.

## 1. The Math Concept 🧬

We have a matrix $R$ (Users x Items). We find two matrices $U$ (Users x $k$) and $I$ (Items x $k$) such that:
$$R \approx U \times I^T$$
Where $k$ is the number of **Latent Factors** (e.g., "Action", "Romance", "Director popularity").

---

## 2. Key Algorithms 🏗️

*   **SVD (Singular Value Decomposition)**: The foundational technique, though traditional SVD doesn't handle missing values well.
*   **ALS (Alternating Least Squares)**: Solves the factorization by alternating between fixing $U$ and optimizing $I$, and vice versa. It is highly **parallelizable** (Used in Spark MLlib).
*   **Stochastic Gradient Descent (SGD)**: Updates $U$ and $I$ iteratively to minimize the difference between the predicted and actual ratings.

---

## 3. Explicit vs. Implicit Feedback ⚖️

| Type | Examples | Signal Strength |
| :--- | :--- | :--- |
| **Explicit** | 5-star rating, Thumb up/down. | Strong but rare. |
| **Implicit** | Clicks, Views, Purchase, Time spent. | Weak but abundant. |

---

## 🛠️ Essential Snippet (ALS with Surprise Library)

```python
from surprise import ALS, Dataset, Reader

# Load data
reader = Reader(rating_scale=(1, 5))
data = Dataset.load_from_df(df[['user_id', 'item_id', 'rating']], reader)

# Train ALS
model = ALS()
trainset = data.build_full_trainset()
model.fit(trainset)

# Predict
pred = model.predict(uid='123', iid='456')
print(f"Predicted Rating: {pred.est}")
```

---

## 🧩 Pro-Tip: Bias Terms
A good MF model includes **User Bias** (some users rate everything high) and **Item Bias** (some items are universally popular).
$$Rating \approx GlobalMean + UserBias + ItemBias + (U \cdot I)$$
