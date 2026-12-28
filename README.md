# Customer Churn Prediction (Telecom)

Predicting which telecom customers are likely to leave, so a business can contact them before they do.

Completed as part of my Machine Learning internship with Saiket Systems.

## Data

7,043 customers and 21 columns. About 26.5% of customers churned.

## Notebooks

| File | What it does |
|---|---|
| `01_data_preparation.ipynb` | Converts `TotalCharges` to numbers, fills 11 blanks with 0 (new customers with 0 months), drops `customerID`, encodes text columns |
| `02_train_test_split.ipynb` | 80/20 stratified split (5,634 train, 1,409 test) |
| `03_model_training.ipynb` | Trains logistic regression on scaled features |
| `04_model_evaluation.ipynb` | Compares a standard and a class-balanced model on the test set |

## Results

| Measure | Standard | Balanced |
|---|---|---|
| Accuracy | 80.7% | 74.0% |
| Precision (churn) | 0.66 | 0.51 |
| Recall (churn) | 0.57 | 0.79 |
| F1 (churn) | 0.61 | 0.62 |
| ROC-AUC | 0.84 | 0.84 |

## Which model I chose

I chose the **balanced** model. It catches 294 of 374 churners, compared with 212 for the standard model. The cost is more false alarms (286 instead of 110).

This assumes that contacting a customer is cheaper than losing one. The dataset has no cost figures, so a business should check this first.

## How to run

1. Open the notebooks in Google Colab.
2. In `01`, upload the dataset and make sure the filename in the code matches yours.
3. Download `churn_prepared.csv` from `01` and upload it to each later notebook.

## Tools

Python, pandas, scikit-learn, Google Colab
