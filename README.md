# AI-Based Early Sepsis Risk Prediction System Using Machine Learning for Clinical Decision Support

This project predicts early sepsis risk using machine learning models trained on ICU patient clinical data.

## Project Overview

Sepsis is a life-threatening medical condition caused by the body's extreme response to infection. Early prediction helps healthcare professionals identify high-risk patients and provide timely treatment.

This project uses the PhysioNet Challenge 2019 dataset and implements machine learning models to classify patient risk.

## Dataset

Dataset used: PhysioNet Challenge 2019 Sepsis Prediction Dataset

Target variable:

- SepsisLabel = 0 → No Sepsis
- SepsisLabel = 1 → Sepsis

## Machine Learning Models Used

- Logistic Regression
- Random Forest Classifier

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

## Results

Random Forest achieved better performance than Logistic Regression and was selected as the final model.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Future Scope

- Real-time hospital integration
- Deep Learning models such as LSTM and GRU
- Explainable AI using SHAP or LIME
- Mobile or web-based clinical decision support system
