# Social Graph Analysis & User Behavior Segmentation | Goodreads

> Modeling large-scale user-book interactions as a bipartite social graph to uncover reader behavior communities and build personalized recommendation systems.

---

## Overview

This project investigates how bipartite network structures can reveal user behavior patterns at scale — and how those patterns can power personalized product experiences. Using Goodreads as a real-world social platform, we scraped and modeled 500 books × 19,641 unique reviewers (75,000 edges) across three genres: Romance, Fantasy/Paranormal, and Mystery/Thriller/Crime.

The core question: **can we identify distinct reader communities from interaction data alone — and use those communities to personalize recommendations?**

---

## What We Built

### Part A — Data Collection
- Scraped 500 books and ~150 reviewer user IDs per book across 3 genres from Goodreads
- Built a balanced edge list (user_id → book_id) with ~125–150 reviewers per book
- Output: 20,141 nodes, 75,000 edges, graph density ~0.76%

### Part B — Bipartite Graph Modeling
- Modeled user-book interactions as a bipartite graph G = (U ∪ B, E) using NetworkX
- Computed degree distributions for both partitions — books and users
- Visualized subgraph: 12 books (4 per genre) + high-overlap reviewers to surface cross-genre behavior

### Part C — Recommender Systems: Bipartite vs Unipartite
Built and compared two recommender approaches:

| Approach | Method | Behavior |
|---|---|---|
| **Bipartite Recommender** | 3-hop graph traversal | Preserves full behavioral information, higher diversity |
| **Unipartite Recommender** | Jaccard similarity on book-book projection | Similarity-driven, more homogeneous recommendations |

**Key Finding:** The bipartite recommender captures richer reader patterns and produces more diverse, less repetitive recommendations — because projecting to unipartite compresses and loses behavioral signal.

### Part D — Spectral Co-Clustering & Community Detection
- Applied spectral co-clustering to jointly segment users and books into coherent behavioral blocks
- Discovered 4 distinct taste ecosystems:
  - **Group A:** Mystery/Thriller — heavy internal crossover
  - **Group B:** Fantasy/Paranormal — strong shared readership
  - **Group C:** Romance-dominant — high within-cluster loyalty
  - **Group D:** Dense, structurally isolated cluster with minimal overlap

- Used community partitions to build **personalized recommendation logic**: recommend books popular within a user's taste community that they haven't reviewed yet

---

## Key Insights

- **Sparsity is signal:** 0.76% graph density means user choices are highly discriminating — sparse interaction data is what makes community detection meaningful
- **Bipartite > unipartite for personalization:** projecting to book-book similarity loses the behavioral diversity that makes recommendations feel personal
- **Community detection enables scalable personalization:** instead of user-level similarity (expensive at scale), community-level targeting provides a practical, interpretable segmentation framework
- **Group D finding:** the structurally isolated dense cluster suggests a niche reader segment that would be underserved by popularity-based recommendations — a growth opportunity

---

## Tech Stack

- **Python** — NetworkX, scikit-learn, pandas, matplotlib, pyvis, Selenium
- **Graph Methods** — Bipartite graph modeling, degree analysis, 3-hop traversal, Jaccard similarity
- **ML Methods** — Spectral co-clustering, community detection
- **Data Collection** — Selenium-based web scraper with resumable checkpointing

---

## Dataset

- **500 books** across Romance, Fantasy/Paranormal, Mystery/Thriller/Crime
- **19,641 unique reviewers**
- **75,000 user-book edges**
- Balanced at ~150 reviewers per book for fair cross-genre comparison

---

## Authors
Muskan Khepar, Keerti Rawat, Stiles Clements, Zan Merrill, Nikhil Kumar  
