# Predicting Employee Productivity Using Tree Models

## Overview
This project predicts whether garment factory teams in Bangladesh will meet their 
productivity targets using Decision Tree and Random Forest classifiers.

## Dataset
[Productivity Prediction of Garment Employees](https://archive.ics.uci.edu/dataset/597/productivity+prediction+of+garment+employees) — UCI Machine Learning Repository.

Download the dataset and place it in the `data/` folder before running the notebook.

## Results

| Model | Accuracy | F1 Unproductive | F1 Productive |
|---|---|---|---|
| Decision Tree (depth=3) | 0.80 | 0.52 | 0.92 |
| Random Forest (best) | 0.81 | 0.79 | 0.76 |

The Random Forest model achieves a more balanced performance across both classes,
making it the preferred choice for production use.

## Key Findings
- **Financial incentive** is the strongest predictor of productivity.
- **Task complexity** (SMV) modulates the effect of incentives.
- **Team size** acts as a tiebreaker in edge cases.

## Setup
```bash
pip install -r requirements.txt
```

Then open and run `Predicting_Employee_Productivity_Using_Tree_Models.ipynb`.
