# Real-Time Bluesky Trend Burst & Community Graph Analyzer

An end-to-end streaming data science pipeline connecting directly to Bluesky's public **ATProto Jetstream WebSocket firehose** (`app.bsky.feed.post` and `app.bsky.feed.repost`) to detect live topic bursts, separate organic trends from low-diversity bot amplification, uncover social community structure via Louvain graph clustering, and test inter-community sentiment polarization.

---

## Key Results

| Component | Metric / Finding |
|---|---|
| **Live Stream Capture** | **45,000 real-time events** (**23,714 posts**, **31,428 interaction edges**) across an 8.13-minute UTC window (`2,914.6 posts/min`, `2,618.4 reposts/min`, `1,154.0 replies/min`) |
| **Live Burst Detection (15 s LOO Z-Score)** | Evaluated **1,448 candidate terms**; detected a real-time synchronized Weather Prediction Center flash-flooding alert spike (`#wpc`, `alabama`, `panhandle` at **Z = 26.0**, organic author ratio `1.00`) |
| **Bot / Amplification Filtering** | Separated organic spikes (`0.81–1.00` organic ratio) from **10 low-diversity automated tags** (e.g., `#tokyomx` at `0.091` — 33 mentions from 3 accounts) |
| **Social Graph & Louvain Clustering** | **26,668 unique accounts** & **28,131 weighted directed edges**; Giant Weakly Connected Component (GWCC) holds **14,350 accounts (53.8%)** and **20,118 edges (71.5%)**, partitioning into **125 communities** with **Modularity Q = 0.8517** and **87.2% intra-community edge cohesion** |
| **Hubs & Cross-Community Bridges** | Top PageRank hub: `@iwillnotbesilenced.bsky.social` (`in-deg = 283`); top bridge account: `@thetnholler.bsky.social` (`64` external edges spanning `14` distinct communities) |
| **Sentiment Polarization (VADER + TF-IDF)** | Scored **5,832 English GWCC posts**; non-parametric test across the top 8 English clusters (`N = 2,188`) confirmed significant polarization (**Kruskal-Wallis H = 40.91, p = 8.43e-07, ε² = 0.0187**), with casual cluster C16 (`+0.221`) vs. political cluster C0 (`-0.005`, Δ = `0.226`, Mann-Whitney U `p = 2.45e-06`) |

---

## Methodology

1. **Asynchronous WebSocket Ingestion:** Streams live ATProto commits via `websockets` with cursor replay, extracting post text, language metadata, structured facet hashtags/mentions, reply chains, and repost edges into local Parquet storage.
2. **Leave-One-Out (LOO) Burst Detection:** Bins unique authors per topic into tumbling 15-second windows (trimming partial boundary bins) and computes leave-one-out z-scores so high-amplitude spikes do not inflate their own baseline variance. Pairs burst scores with an **Organic Author Ratio** (`unique_authors / total_mentions`) to flag concentrated bot amplification.
3. **Weighted Directed Graph Analytics:** Constructs a weighted interaction network (`reply = 2.0`, `mention = 1.5`, `repost = 1.0`), isolates the GWCC, applies NetworkX Louvain partitioning, computes directed PageRank and cross-community bridge scores, and resolves top DIDs to public `@handles` via `app.bsky.actor.getProfiles`.
4. **Community NLP & Statistical Testing:** Applies VADER polarity scoring and class-based TF-IDF n-gram extraction across the largest English communities, validating sentiment divergence using Kruskal-Wallis $H$, Epsilon-squared ($\varepsilon^2$), and pairwise Mann-Whitney U tests.

---

## Visual Analysis

### 1. Real-Time Topic Burst Trajectories & Organic Authenticity
![Bluesky Burst Detection](figures/01_bluesky_live_burst_detection.png)

### 2. Louvain Community Network Core & Echo-Chamber Cohesion
![Bluesky Community Network](figures/02_bluesky_community_network.png)

### 3. Inter-Community Sentiment Polarization & Signature TF-IDF Topics
![Bluesky Sentiment Polarization](figures/03_bluesky_sentiment_topics.png)

---

## Repository Structure

```text
├── 02_bluesky_live_trends_communities.ipynb  # End-to-end streaming, burst detection, graph & NLP pipeline
├── figures/
│   ├── 01_bluesky_live_burst_detection.png
│   ├── 02_bluesky_community_network.png
│   └── 03_bluesky_sentiment_topics.png
├── requirements.txt
└── README.md
