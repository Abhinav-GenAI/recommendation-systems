# 06. The Cold-Start Problem ❄️🏷️

The Cold-Start problem occurs when the recommendation system has insufficient data to make accurate predictions for new users or new items.

## 1. Types of Cold-Start 🎭

*   **New User Cold-Start**: A user just registered. We don't know their preferences.
*   **New Item Cold-Start**: A new product is added to the catalog. No one has interacted with it yet.
*   **System Cold-Start**: The entire system is new (e.g., a startup on day 1).

---

## 2. Strategies for New Users 👤🆕

1.  **Popularity-Based**: Recommend the most popular items globally or by region. (Safe but generic).
2.  **Demographic-Based**: Use profile info (Age, Gender, Location) to guess interests.
3.  **Onboarding (Exploration)**: Ask the user to pick 3 genres or items they like during signup.
4.  **Content-Based Similarity**: If the user clicks on *one* item, immediately recommend similar items based on metadata.

---

## 3. Strategies for New Items 📦🆕

1.  **Content-Based Filtering**: Rely on the item's features (title, description, tags) to find similar *existing* items that users like.
2.  **Exploration Policy (Epsilon-Greedy)**: Purposefully show the new item to a small random subset of users to gather initial data.
3.  **Cross-Domain Transfer**: If the item was popular on a partner site, use that signal.

---

## 🛠️ Essential Snippet (Hybrid Fallback Logic)

```python
def recommend(user_id, historical_interactions):
    if len(historical_interactions) == 0:
        # NEW USER CASE
        return get_trending_items()
    else:
        # EXISTING USER CASE
        return get_collaborative_recommendations(user_id)
```

---

## 🚨 Summary
Solving Cold-Start is about **Bridging the Data Gap**. It requires shifting from **Collaborative** (interaction-based) to **Content** (feature-based) signals until enough data is gathered to merge the two.
