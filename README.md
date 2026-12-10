# OTTO Recommender System

Session-based recommendation system for the Kaggle **OTTO – Multi-Objective Recommender System** competition.

## Architecture

```text
Raw JSONL Logs (train / test)
        │
        ▼
Partitioned Parquet Storage (50% session sub-sampling on train, tail-15 truncation)
        │
        ├──► Co-Visitation Matrix (Time-weighted: covisit_time, top-20)
        ├──► Co-Visitation Matrix (Type-weighted: covisit_type, clicks=1, carts=6, orders=3)
        └──► Global Item Popularity Counter (top-50 fallback)
                    │
                    ▼
        Hybrid Candidate Retrieval & Ranking
        (Session History ──► covisit_time ──► covisit_type ──► Popularity)
                    │
                    ▼
        Submission Generator (submission.csv: top-20 aids for clicks, carts, orders)

<img width="1344" height="756" alt="Architecture" src="https://github.com/user-attachments/assets/3bbd8141-1303-4ccd-9a11-238b49dec7f4" />


