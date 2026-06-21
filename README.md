# Assignment 2: Topic Modeling
**Course:** CSCI 1460: Computational Linguistics  
**Institution:** Brown University  
**Term:** Spring 2026

Unsupervised topic discovery in a corpus of 5,000 US news articles using Latent Dirichlet Allocation. Covers term-document matrix construction, tf-idf featurization, perplexity-based hyperparameter tuning, and two visualization approaches — PCA scatter plots and state-level geographic bar charts.

---

## Parts

| Part | Description | Key Technique |
|------|-------------|---------------|
| 1 | Basic topic model | Binary term-document matrix, LDA |
| 2 | Improved topic model | tf-idf featurization, spaCy preprocessing, perplexity-based `k` selection |
| 3 | Visualization | PCA projection (2D scatter), geographic topic distribution by US state |

---

## Dataset

**articles_sampled_data.csv** — 5,000 news articles sourced from local outlets across 46 US states, with each article's text and state of origin.

---

## Repository Structure

```
(2) Topic Modeling/
└── src/
    ├── Stencil.ipynb
    ├── articles_sampled_data.csv
    ├── parsed_5000_tweets.spacy     ← cached spaCy-parsed articles
    └── doc_locations_5000.pkl       ← cached per-article state labels
```
