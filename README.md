<img width="1344" height="756" alt="Architecture" src="https://github.com/user-attachments/assets/aec6eb9d-49b5-4d57-8e39-6dd74eeecbcb" />

# OTTO Recommender System

Session-based recommendation system for the Kaggle **OTTO – Multi-Objective Recommender System** competition, predicting the top-20 items for `clicks`, `carts`, and `orders` under strict memory constraints.

## Architecture

<!-- Garde ici ta balise <img ... /> actuelle -->

- **Preprocessing**: partitioned Parquet storage, 50% session sub-sampling on train, and last-15 interactions truncation.
- **Hybrid Retrieval**: combines `covisit_time` (temporal proximity), `covisit_type` (`clicks=1`, `carts=6`, `orders=3`), and global popularity fallback.
- **Results**: Weighted Recall@20 of `0.4011` on validation; Kaggle score of `0.53285` (Public) and `0.53310` (Private).



