# Samyukta ML

*Samyukta (संयुक्त) — "united, combined, joint": one system uniting
classical ML, deep learning, NLP, computer vision, and recommenders/RL
across real business problems.*

A phased ML + DL project covering classical machine learning, time series
forecasting, NLP/deep learning, computer vision, and recommenders/RL —
all tied together with real business framing and a comparative
"classical vs deep learning" analysis, not just a checklist of algorithms.

## Folder guide

| Folder | Purpose |
|---|---|
| `data/raw/` | Original downloaded datasets, untouched. Not committed to git — download links below. |
| `data/processed/` | Cleaned / feature-engineered versions you generate from raw data. |
| `data/external/` | Lookup tables, pretrained embeddings, anything not from the primary datasets. |
| `notebooks/` | Exploration and experimentation — messy is fine here. |
| `src/` | Clean, reusable code once a notebook's approach stabilizes. |
| `models/` | Saved trained model files (`.pkl`, `.h5`, `.pt`). Not committed to git. |
| `dashboard/` | Streamlit app tying every phase together. |
| `reports/` | Figures and the final write-up. |

## Datasets — where to get them

Download these manually (most require a free Kaggle account) and place
the extracted files into the matching `data/raw/<folder>/`.

| Phase | Dataset | Where | Goes in |
|---|---|---|---|
| 1 | Telco Customer Churn | Kaggle: search "Telco Customer Churn" (IBM sample dataset) | `data/raw/churn/` |
| 1 | Credit Card Fraud Detection | Kaggle: search "Credit Card Fraud Detection" (ULB/MLG) | `data/raw/fraud/` |
| 2 | Store Item Demand Forecasting Challenge | Kaggle competition data | `data/raw/sales_forecast/` |
| 3 | Amazon Reviews / IMDB 50K Reviews | Kaggle or Stanford SNAP | `data/raw/reviews/` |
| 4 | Fashion-MNIST | Built into `keras.datasets` / `torchvision.datasets` — no manual download needed | `data/raw/images/` (only if you export it) |
| 4 | Products-10K or Retail Product Checkout | Kaggle | `data/raw/images/` |
| 5 | MovieLens 100K | grouplens.org/datasets/movielens (direct download, no login needed) | `data/raw/movielens/` |

**Note on Kaggle downloads:** Kaggle requires a login/API key, so it can't
be fetched automatically from this environment. Easiest path: download the
zip from kaggle.com on your own machine, then upload it here (or place it
directly in the matching `data/raw/<folder>/` if working locally).

## Setup

```bash
pip install -r requirements.txt
```

## Phases

1. **Classical ML** — regression, classification, clustering, PCA, ensembles (churn + fraud)
2. **Time series** — ARIMA/SARIMA vs ML-based forecasting (sales)
3. **NLP/DL** — TF-IDF baseline → LSTM → Transformer (reviews)
4. **Computer vision** — CNN from scratch → transfer learning → autoencoder (images)
5. **Recommenders/RL** — collaborative filtering → neural recommender → RL pricing (MovieLens + simulated environment)
6. **Integration** — Streamlit dashboard + comparative final report
