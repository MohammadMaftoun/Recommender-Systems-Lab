# 🚀 Recommender Systems Lab

<p align="center">
  <img src="https://img.shields.io/badge/Field-Recommender%20Systems-6C63FF?style=for-the-badge" alt="Recommender Systems" />
  <img src="https://img.shields.io/badge/AI-ML%20%7C%20Deep%20Learning-0F9D58?style=for-the-badge" alt="Machine Learning and Deep Learning" />
  <img src="https://img.shields.io/badge/Focus-LLMs%20%26%20Agents-FF8C42?style=for-the-badge" alt="LLMs and Agents" />
</p>

**A practical research hub covering recommender systems — from classical algorithms and user-item interactions to deep learning, LLM-powered recommendations, datasets, and evaluation.**

> 🎯 **Goal:** Explore, implement, compare, and evaluate recommendation approaches through reproducible experiments.

---

## 🧭 What’s Inside

- 🧠 **Foundations:** Recommendation tasks, feedback types, similarity, retrieval, and ranking.
- 👥 **Interaction Data:** Explicit/implicit feedback, low- and high-activity users, sparsity, and cold-start.
- ⚙️ **Algorithms:** Content-based, collaborative filtering, matrix factorization, hybrid, neural, sequential, and graph-based methods.
- 🤖 **LLM-Powered RecSys:** Preference extraction, embeddings, RAG, reranking, explanations, and conversational recommendation.
- 🧑‍💻 **Agentic Systems:** Tool use, memory, multi-step recommendation, and agent orchestration.
- 📚 **Datasets:** Public benchmarks for movies, books, products, news, and user behavior.
- 📊 **Evaluation:** Ranking quality, diversity, novelty, fairness, latency, and cost.
- 🏗️ **Deployment:** Retrieval, ranking, APIs, monitoring, and experimentation.

## 🧩 Recommendation Approaches

| Approach | Main Idea | Examples |
|---|---|---|
| 🔥 Popularity-Based | Recommend globally popular items | Trending items, top-rated lists |
| 🏷️ Content-Based | Match item features with user preferences | TF-IDF, embeddings, cosine similarity |
| 👥 Collaborative Filtering | Learn from user-item behavior patterns | User/item k-NN, SVD, ALS, BPR |
| 🧬 Deep Learning | Learn complex user and item representations | NCF, AutoRec, DeepFM, Two-Tower |
| ⏳ Sequential / Session-Based | Model interaction order and short-term intent | GRU4Rec, SASRec, BERT4Rec |
| 🕸️ Graph-Based | Learn from relationships between users and items | GCN, GAT, LightGCN |
| 🎨 Multimodal | Combine text, images, audio, and structured features | Multimodal embeddings and fusion |
| 🔀 Hybrid | Combine multiple recommendation signals | Weighted, switching, cascade, ensemble |
| 🎮 Bandits / Reinforcement Learning | Balance exploration and exploitation | UCB, Thompson Sampling, contextual bandits |

## 👥 User–Item Interactions

Recommendation quality depends heavily on the amount and type of observed feedback.

| Data Scenario | Typical Challenge | Possible Methods |
|---|---|---|
| 🟢 High activity | Rich user or item history | Collaborative filtering, sequential models, neural ranking |
| 🟡 Medium activity | Incomplete preference signals | Hybrid models, regularization, metadata features |
| 🔴 Low activity | Too few interactions to learn reliable patterns | Content-based methods, side information, popularity priors |
| 🆕 Cold-start | New users or items with no interaction history | Onboarding, metadata, text/image embeddings |
| 🌌 Sparse data | Most user-item pairs are unobserved | Matrix factorization, graph models, transfer learning |
| 📉 Long tail | Many items receive very few interactions | Semantic retrieval, exploration, diversity-aware reranking |

**Important distinction:** Low/high user activity describes the available interaction history. Low/high conversational interaction describes how much a user communicates with an LLM-based recommender. These are related but different dimensions.

### 💬 Conversational Interaction Levels

- ⚡ **Low interaction:** One request and a direct recommendation; use retrieval and ranking with minimal LLM involvement.
- 💬 **Medium interaction:** A few preferences or clarifying questions; maintain a short-lived preference state and rerank results.
- 🧑‍🤝‍🧑 **High interaction:** Multi-turn discovery, comparison, and refinement; use conversational context, controlled memory, and recommendation tools.

## 🤖 The Role of LLMs

LLMs can improve how recommendation systems understand requests and communicate results. They are usually most effective as **complementary components**, rather than replacements for every retrieval or ranking model.

| LLM Role | Example Use |
|---|---|
| 📝 Preference Extraction | Convert natural-language requests into structured preferences |
| 🏷️ Item Enrichment | Extract tags, attributes, and summaries from item descriptions |
| 🔎 Semantic Retrieval | Retrieve items using text and embedding similarity |
| 🧲 Candidate Generation | Suggest search queries, categories, or candidate constraints |
| 🥇 Reranking | Reorder a limited candidate list according to user intent |
| 💬 Conversational Recommendation | Ask clarifying questions and refine recommendations over turns |
| 💡 Explanations | Explain recommendations using verified item and user evidence |
| 🧑‍💻 Agentic Workflows | Coordinate search, filtering, comparison, and validation tools |

### 🏗️ Reference Architecture

```mermaid
flowchart TD
    A[User Request & Context] --> B[Preference / Intent Extraction]
    B --> C[Candidate Retrieval]
    D[User-Item Data & Item Catalog] --> C
    C --> E[Filtering & Ranking]
    E --> F[Optional LLM Reranking]
    F --> G[Evidence Validation]
    G --> H[Recommendations & Explanations]
    H --> I[User Feedback]
    I --> D
```

🛡️ **Grounding principle:** Item IDs, prices, availability, and product attributes should come from trusted data sources. Validate LLM-generated claims, constrain outputs to retrieved candidates, and provide a fallback when the LLM is unavailable.

## 📚 Public Datasets

| Dataset | Domain | Useful For | Source |
|---|---|---|---|
| 🎬 MovieLens | Movies and ratings | Collaborative filtering, ranking, baselines | [GroupLens](https://grouplens.org/datasets/movielens/) |
| 📚 Goodbooks-10k | Books and ratings | Book recommendation, hybrid models | [GitHub](https://github.com/zygmuntz/goodbooks-10k) |
| 🛍️ Amazon Reviews 2023 | Products and reviews | Text-aware, LLM, and large-scale recommendation | [McAuley Lab](https://mcauleylab.ucsd.edu/public_datasets/data/datasets.html) |
| 📰 MIND | News | News recommendation and user-history modeling | [Microsoft Research](https://msnews.github.io/) |
| 📱 KuaiRec / KuaiRand | Short videos | Feedback bias, bandits, and interactive recommendation | [KuaiRec](https://kuairec.com/) · [KuaiRand](https://kuairand.com/) |
| ⭐ Yelp Open Dataset | Local businesses and reviews | Review-aware and context-aware recommendation | [Yelp](https://business.yelp.com/data/resources/open-dataset/) |
| 🛒 Retailrocket | E-commerce events | Implicit feedback and session-based recommendation | [Kaggle](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset) |

⚠️ Always review dataset licenses, usage terms, privacy requirements, and download instructions before using or redistributing data.

## 📊 Evaluation

| Category | Common Metrics |
|---|---|
| 🎯 Rating Prediction | MAE, RMSE |
| 🥇 Top-K Ranking | Precision@K, Recall@K, NDCG@K, MAP@K, MRR, Hit Rate@K |
| 🌈 Beyond Accuracy | Coverage, Diversity, Novelty, Serendipity, Calibration |
| ⚖️ Responsible Recommendation | Fairness, popularity bias, robustness, privacy |
| 🤖 LLM-Based Quality | Groundedness, faithfulness, constraint satisfaction, hallucination rate |
| ⚡ System Performance | Latency, throughput, availability, token usage, inference cost |

🧪 Use temporal splits for time-dependent data, document negative-sampling strategies, prevent data leakage, and report results across user-activity and item-popularity groups. Offline metrics should be complemented with online or counterfactual evaluation when appropriate.

## 🧰 Useful Tools

- 🐍 [Python](https://www.python.org/) · [scikit-learn](https://scikit-learn.org/) · [PyTorch](https://pytorch.org/)
- 📚 [RecBole](https://recbole.io/) · [LensKit](https://lenskit.org/) · [Cornac](https://cornac.readthedocs.io/)
- 🤗 [Hugging Face](https://huggingface.co/) · [Sentence Transformers](https://sbert.net/)
- 🔎 [FAISS](https://github.com/facebookresearch/faiss) · [Redis](https://redis.io/docs/) · [PostgreSQL](https://www.postgresql.org/docs/)
- 🌐 [FastAPI](https://fastapi.tiangolo.com/) · [MLflow](https://mlflow.org/)

## 🗂️ Suggested Repository Structure

```text
recommender-systems-lab/
├── README.md
├── data/                 # Dataset instructions; keep raw data out of Git
├── docs/                 # Concepts, architecture, and research notes
├── notebooks/            # Exploration and experiments
├── src/
│   ├── data/             # Loading and preprocessing
│   ├── models/           # Recommendation algorithms
│   ├── retrieval/        # Candidate generation
│   ├── ranking/          # Ranking and reranking
│   ├── llm/              # LLM integrations and prompts
│   └── evaluation/       # Metrics and evaluation pipelines
├── experiments/          # Configurations and experiment results
├── tests/                # Unit and integration tests
└── requirements.txt
```

## 🗺️ Roadmap

- [ ] Build popularity and random baselines
- [ ] Implement content-based and collaborative filtering
- [ ] Compare matrix factorization and neural models
- [ ] Explore sequential, session-based, and graph recommenders
- [ ] Add hybrid and multimodal approaches
- [ ] Evaluate LLM-based retrieval, reranking, and explanations
- [ ] Build a conversational recommendation prototype
- [ ] Add reproducible benchmarks and deployment examples

## 🤝 Contributing

Contributions are welcome! Ideas, implementations, dataset notes, reproducible experiments, documentation improvements, and bug reports are encouraged. Please include clear setup instructions and evaluation details when submitting a new method.

## 📄 License

Choose and add a license before distributing code. Dataset licenses and terms may differ from the repository license.

---

<p align="center">
  ⭐ If you find this repository useful, consider giving it a star!
  <br />
  <b>Learn • Experiment • Evaluate • Recommend</b>
</p>
