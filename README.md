

# Insurance Claim Prediction

## Project Overview
This project focuses on predicting insurance claims using Machine Learning classification algorithms. The goal is to analyze customer-related data and identify patterns associated with the claim-related target.

## Dataset
- Input features: 57 anonymized features.
- Target column: `target` (0 or 1).
- ID column: `id` (excluded from model training).
- Dataset contains an imbalanced target, with approximately 3.64% positive records.

## Machine Learning Algorithms
The following algorithms are implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Histogram Gradient Boosting Classifier

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow
1. Data loading and exploration
2. Data preprocessing
3. Handling missing values
4. Train, validation and test splitting
5. Building machine learning models
6. Model comparison and evaluation
7. Feature importance analysis
8. Final prediction and conclusion

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Average Precision
- Confusion Matrix

## Project Files
- `Insurance_Claim_Prediction.ipynb` – Main Jupyter Notebook
- `train.csv` – Training dataset (place in the project folder)

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Place `train.csv` in the project folder.
4. Open the notebook using Jupyter Notebook.
5. Run all cells.

## Important Note
The available dataset predicts a claim-related target, not insurance product purchases. A separate purchase-labelled dataset is required to predict customer buying behaviour.

## Conclusion
This project demonstrates the application of multiple machine learning classification algorithms for insurance claim-related prediction and model evaluation.

