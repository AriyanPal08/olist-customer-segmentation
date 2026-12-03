# Olist Customer Segmentation Using Unsupervised Learning

## Project Overview

This project applies three unsupervised clustering algorithms to customer-level data from the Brazilian E-Commerce Public Dataset by Olist:

- K-Means
- Agglomerative Hierarchical Clustering
- DBSCAN

The objective is to identify meaningful customer groups based on purchasing behaviour, delivery experience and customer satisfaction.

## Dataset

**Dataset:** Brazilian E-Commerce Public Dataset by Olist

**Source:** [Kaggle — Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The original dataset contains multiple related CSV files covering customers, orders, order items, payments, reviews, products, sellers and geolocation.

Download the dataset separately and place its CSV files in `data/raw/`.

## Analysis Unit

One unique customer, identified by `customer_unique_id`.

Order-level records are aggregated into customer-level behavioural features before clustering.

## Methodology

1. Data loading and quality auditing
2. Table relationship and join-cardinality checks
3. Customer-level aggregation
4. Feature engineering and exploratory data analysis
5. Missing-value treatment
6. Skewness transformation comparison
7. Feature selection and correlation analysis
8. StandardScaler and MinMaxScaler comparison
9. K-Means clustering and validation
10. Hierarchical clustering and dendrogram analysis
11. DBSCAN parameter and noise analysis
12. Stability and sensitivity evaluation
13. Original-unit cluster profiling
14. Business recommendations

## Final Feature Set

- Recency
- Purchase frequency
- Total product spending
- Average basket size
- Average delivery duration
- Average delivery delay
- Average review score
- Average payment installments
- Freight-to-product-spend ratio

See `outputs/reports/feature_dictionary.csv` for detailed definitions.

## Model Evaluation

The final comparison uses a common 2,000-customer sample.

The selected DBSCAN candidate uses:

- `eps = 0.2182`
- `min_samples = 10`
- Euclidean distance
- MinMax-scaled features

It produced two clusters and a noise proportion of approximately 3.7% in the comparison sample.

K-Means with K=2 is retained as a stable baseline.

## Business Applications

1. Investigating delivery and customer-satisfaction problems in the lower-review customer segment.
2. Testing targeted re-engagement campaigns for inactive and atypical customers.

These are proposed interventions requiring controlled pilots; clustering does not establish causal business impact.

## Project Structure

```text
olist-customer-segmentation/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── olist_customer_segmentation.ipynb
├── outputs/
│   ├── figures/
│   └── reports/
├── .gitignore
├── README.md
└── requirements.txt
```

## Reproducibility

1. Clone this repository.
2. Download the Olist dataset from Kaggle.
3. Extract the CSV files into `data/raw/`.
4. Install dependencies from `requirements.txt`.
5. Open the notebook in VS Code.
6. Select the project Python environment and run the notebook from top to bottom.

The notebook records the preprocessing workflow, random seeds, model parameters and sampling choices.

Hierarchical clustering and the final cross-algorithm comparison use a fixed 2,000-customer sample for computational practicality.

## Limitations

The analysis uses historical data and selected numerical customer features. Hierarchical and cross-method results are sample-based, DBSCAN depends on density parameters, and cluster membership should not be interpreted as ground truth or causal evidence.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy and Scikit-learn.

## Author

Add your name and academic details here before submission.