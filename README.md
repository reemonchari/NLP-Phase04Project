# Twitter Sentiment Analysis: Tech Products

## Overview
This project builds an NLP-powered sentiment classifier that 
automatically detects whether a tweet about a tech product carries 
**positive**, **negative**, or **neutral** emotion. The goal is to 
give tech companies a scalable, automated tool to monitor brand 
sentiment on Twitter in real time — replacing manual monitoring 
and enabling early detection of negative feedback before it 
escalates into a larger PR issue.

---

## Business Problem
Companies that sell tech products have no automated way to determine 
the emotional tone of tweets mentioning their products at scale. 
This project addresses that gap by building a multiclass sentiment 
classifier trained on real tweets about Apple and Google products.

---

## Data
The dataset comes from 
[CrowdFlower via data.world](https://data.world/crowdflower/brands-and-product-emotions) 
and contains 9,093 tweets manually labeled for sentiment toward 
Apple and Google products.

> ⚠️ The dataset is not included in this repository due to size. 
> Download it from the link above and place it in the `data/` folder 
> before running the notebook.

---

## Project Structure
```
NLP-Phase04Project/
│
├── data/
│   └── judge-1377884607_tweet_product_company.csv
│
├── index.ipynb
├── presentation.pptx.pdf
├── README.md
└── .gitignore
```
---

## How To Run

1. Clone the repository
```bash
git clone https://github.com/reemonchari/NLP-Phase04Project.git
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk imbalanced-learn
```

3. Download the dataset from 
[data.world](https://data.world/crowdflower/brands-and-product-emotions) 
and place it in the `data/` folder

4. Open and run `index.ipynb` from top to bottom

---

## Methods
- **Text Preprocessing** — NLTK (tokenization, stopword removal, stemming)
- **Vectorization** — TF-IDF (5,000 features)
- **Models** — Multinomial Naive Bayes, Logistic Regression, Linear SVM
- **Class Imbalance** — SMOTE (imbalanced-learn)
- **Tuning** — GridSearchCV

---

## Results

| Model | Neg Recall | Neg F1 | Macro F1 | Accuracy |
|---|---|---|---|---|
| Naive Bayes Multiclass | 0.02 | 0.03 | 0.41 | 0.66 |
| Logistic Regression + SMOTE | 0.55 | 0.42 | 0.58 | 0.66 |
| **Linear SVM + SMOTE (Final)** | **0.54** | **0.44** | **0.58** | **0.66** |

---

## Repository Navigation
| File | Description |
|---|---|
| `index.ipynb` | Main project notebook with full analysis |
| `presentation.pdf` | Non-technical stakeholder presentation |
| `data/` | Raw dataset (download separately) |

---

## Sources
- Dataset: [CrowdFlower via data.world](https://data.world/crowdflower/brands-and-product-emotions)
- SMOTE: [imbalanced-learn documentation](https://imbalanced-learn.org/stable/)
- NLTK: [Natural Language Toolkit](https://www.nltk.org/)

---

## Author
Rebecca Monchari