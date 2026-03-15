# Breast Cancer Classification with MLP, SMOTE, XGBoost, and Feature Selection

This project explores breast cancer classification using tabular clinical/lifestyle features from `The_Cancer_data_1500_V2.csv`.

Primary work is in the notebook:
- `MLP_medical.ipynb`

## Project Goal

Build and improve a binary classifier for `Diagnosis` using:
- Multi-Layer Perceptron (MLP)
- Hyperparameter search (XGBoost)
- Feature engineering and feature selection

Taking LogReg as a baseline model.

## Dataset

Link:
- https://www.kaggle.com/datasets/rabieelkharoua/cancer-prediction-dataset?resource=download

Target:
- `Diagnosis` (binary class)

Input features used in the notebook:
- Age
- Gender
- BMI
- Smoking
- GeneticRisk
- PhysicalActivity
- Alcohol
- CancerHistory

## Requirements

Install dependencies (recommended in a virtual environment):

```bash
pip install numpy pandas scikit-learn matplotlib seaborn xgboost imbalanced-learn shap
```

## How to Run

1. Open `MLP_medical.ipynb` in VS Code or Jupyter.
2. Ensure `The_Cancer_data_1500_V2.csv` is in the same folder as the notebook.
3. Run cells in order.
4. Review printed metrics, confusion matrices, and plots.


