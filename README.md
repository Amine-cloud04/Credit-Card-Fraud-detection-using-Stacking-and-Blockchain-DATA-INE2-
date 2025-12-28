# ML Stacking with Blockchain Integrity

## Project Overview

This project implements a fraud detection system using a stacked machine learning ensemble on the Credit Card Fraud Detection dataset. Multiple base classifiers are trained in parallel, and their predictions are combined by a meta-model to improve classification performance on highly imbalanced data.

To ensure prediction integrity and traceability, a lightweight blockchain mechanism is integrated. Instead of storing raw data, the system records cryptographic hashes of the final predictions in a chained block structure, guaranteeing that results cannot be modified after generation.

## Key Features

- **Stacked Ensemble Learning**: Combines multiple base models (Logistic Regression, Random Forest, XGBoost, LightGBM) with a meta-learner
- **Imbalanced Data Handling**: Uses SMOTE and appropriate evaluation metrics for fraud detection
- **Blockchain Integrity**: Cryptographic hashing of predictions for audit trails
- **Comprehensive Analysis**: Full exploratory data analysis and model evaluation

## Dataset

The Credit Card Fraud Detection dataset contains:
- 284,807 transactions
- 492 fraudulent transactions (0.172%)
- 30 features (28 PCA-transformed + Time + Amount)
- Highly imbalanced classification problem

## File Structure

```
ml-stacking-blockchain/
│
├── data/
│   └── creditcard.csv                    # Dataset (download separately)
│
├── notebooks/
│   ├── 01_exploration_preprocessing.ipynb  # EDA and preprocessing
│   ├── 02_base_models.ipynb                # Train base classifiers
│   ├── 03_stacking_model.ipynb             # Build stacking ensemble
│   └── 04_blockchain_integrity.ipynb       # Blockchain implementation
│
├── outputs/
│   ├── predictions.csv                     # Final predictions
│   └── blockchain.json                     # Blockchain with hashed predictions
│
├── requirements.txt                        # Python dependencies
└── README.md                               # This file
```

## Installation

1. Clone this repository
2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Download the dataset from [Kaggle](https://www.kaggle.com/mlg-ulb/creditcardfraud) and place it in the `data/` folder

## Usage

Run the notebooks in order:

1. **01_exploration_preprocessing.ipynb**: Explore the data, visualize distributions, handle class imbalance
2. **02_base_models.ipynb**: Train individual base models and evaluate performance
3. **03_stacking_model.ipynb**: Build the stacking ensemble and compare results
4. **04_blockchain_integrity.ipynb**: Implement blockchain for prediction integrity

## Methodology

### Machine Learning Pipeline

1. **Data Preprocessing**
   - Handle missing values
   - Feature scaling (StandardScaler)
   - Train-test split with stratification

2. **Class Imbalance Handling**
   - SMOTE (Synthetic Minority Over-sampling Technique)
   - Stratified sampling

3. **Base Models**
   - Logistic Regression
   - Random Forest
   - XGBoost
   - LightGBM

4. **Meta-Model (Stacking)**
   - Logistic Regression as final estimator
   - Cross-validated predictions from base models

### Blockchain Integration

- **Purpose**: Ensure prediction integrity and auditability
- **Implementation**: 
  - Hash predictions using SHA-256
  - Chain blocks with previous block hash
  - Store metadata (timestamp, model info)
  - Verify chain integrity

## Evaluation Metrics

Due to class imbalance, we focus on:
- Precision-Recall AUC
- F1 Score
- Confusion Matrix
- ROC-AUC Score

## Results

Results will be documented after running all notebooks, including:
- Model comparison
- Stacking ensemble performance improvement
- Blockchain verification demonstration

## Use Cases

This project demonstrates applications in:
- **Finance**: Fraud detection with audit trails
- **Cybersecurity**: Anomaly detection with verifiable results
- **Healthcare**: Clinical decision support with accountability
- **Compliance**: Regulatory reporting with immutable records

## License

This is an educational project for demonstration purposes.

## References

- Credit Card Fraud Detection Dataset: [Kaggle](https://www.kaggle.com/mlg-ulb/creditcardfraud)
- Stacking Ensemble: Wolpert, D. H. (1992). "Stacked generalization"
- SMOTE: Chawla et al. (2002). "SMOTE: Synthetic Minority Over-sampling Technique"
