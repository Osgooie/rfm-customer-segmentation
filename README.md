# Customer Segmentation with RFM & K-Means

This is a learning project on customer segmentation using the **RFM** method and **K-Means clustering** in Python.

## Project Goal

Instead of giving every customer the same discount, I first analyzed their purchasing behavior and divided them into different groups:

- **Recency:** How many days have passed since the customer's last purchase?
- **Frequency:** How many times has the customer purchased?
- **Monetary:** How much money has the customer spent in total?

Then, I proposed a simple discount strategy for each customer segment.

## Dataset

Since I did not have access to real transaction data, I created a sample dataset with a fixed random seed (`42`):

- 300 customers
- 734 transactions
- Date range: December 14, 2024 – December 13, 2025

The generated dataset is saved in `data/transactions.csv`. Running the notebook again recreates the same dataset because the random seed is fixed.

## Project Steps

1. Create simulated transaction data
2. Build the RFM table using `groupby`
3. Explore the distributions of Recency, Frequency, and Monetary
4. Apply `log1p` transformation to skewed features and scale them with `StandardScaler`
5. Select the number of clusters using the Silhouette Score for k = 2 to 6
6. Run the final clustering with k = 4
7. Name the clusters based on their actual profiles
8. Build a report for the discount strategy

## Results

| Segment | Customers | Customer Share | Avg. Recency (days) | Avg. Frequency | Avg. Monetary | Revenue Share | Suggested Discount |
|---|---:|---:|---:|---:|---:|---:|---:|
| Champions | 43 | 14.3% | 34.0 | 6.35 | 6,082,953 | 43.4% | 0% |
| Loyal | 105 | 35.0% | 82.3 | 2.47 | 2,205,352 | 38.4% | 5% |
| Occasional | 79 | 26.3% | 109.8 | 1.27 | 534,278 | 7.0% | 10% |
| At-Risk | 73 | 24.3% | 284.7 | 1.34 | 928,260 | 11.2% | 15% |

### Key Findings

- **Champions** and **Loyal** customers together generate about **82% of total revenue**.
- **At-Risk** customers make up about **24% of all customers**, and their last purchase was on average **285 days ago**.
- The best Silhouette Score was for **k = 2 (0.383)**, but I chose **k = 4 (0.358)** because it created more useful and practical customer segments.

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook RFM_Customer_Segmentation.ipynb
```

Run all cells from top to bottom.

## Outputs

- `outputs/customers_with_segments.csv`
- `outputs/discount_strategy_report.csv`
- Charts are saved in the `figures` folder

## Project Structure

```text
RFM-Customer-Segmentation/
├── RFM_Customer_Segmentation.ipynb
├── README.md
├── requirements.txt
├── data/
│   └── transactions.csv
├── figures/
│   ├── rfm_distribution.png
│   ├── silhouette_k.png
│   ├── segments.png
│   ├── revenue_share.png
│   └── discount.png
└── outputs/
    ├── customers_with_segments.csv
    └── discount_strategy_report.csv
```
