Project Title

Fraud Transaction Detection Using Machine Learning

Description

This project implements an automated fraud detection system using machine learning. It analyzes customer and terminal behavior, applies feature engineering, and trains multiple classifiers to identify fraudulent transactions.

Technologies Used

Python 3

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

Joblib

Jupyter Notebook

Folder Structure
project/
│
├── dataset/
│   ├── 2018-04-01.pkl
│   ├── 2018-04-02.pkl
│   └── ...
│
├── fraud_detection.ipynb
├── fraud_model.pkl
├── scaler.pkl
├── report.pdf
└── README.md
Dataset Setup

Place all pickle files inside the dataset folder. Each file should contain daily transaction records.

Installation

Install required libraries using:

pip install pandas numpy scikit-learn matplotlib seaborn joblib
How to Run

Open Jupyter Notebook.

Load fraud_detection.ipynb.

Update dataset path if required.

Run all cells in order.

Wait for training to complete.

View evaluation results and plots.

Model Training

The notebook automatically trains three models and an ensemble classifier. The best-performing model is selected based on ROC-AUC score.

Prediction on New Data

To use the trained model:

Load fraud_model.pkl and scaler.pkl.

Preprocess new data using the same features.

Apply scaler transformation.

Generate predictions using the model.

Output Files

fraud_model.pkl: Trained ensemble model

scaler.pkl: Feature scaler

Evaluation plots and reports

Performance Metrics

The system is evaluated using precision, recall, F1-score, ROC-AUC, and confusion matrix.

Author

Harsh

B.Tech CSE (AI & ML)