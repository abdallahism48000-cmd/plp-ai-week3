# Week 3: Student Score Prediction

This project uses synthetic student data to build two models:

- **Regression:** predict a student's final score from study hours, attendance, previous score, and completed assignments.
- **Classification:** flag students at risk of failing, defined as a final score below 50.

## Files

- `Assignment.md` - assignment instructions and data-generation specification.
- `Week_3_Student_Score_Models.ipynb` - completed notebook with model training, evaluation, and recommendations.

## Requirements

Python 3 with these packages:

```bash
python -m pip install numpy pandas scikit-learn jupyter
```

## Run the notebook

Open `Week_3_Student_Score_Models.ipynb` in Jupyter Notebook, JupyterLab, or VS Code with the Jupyter extension, then run all cells from top to bottom.

The notebook generates a reproducible dataset using seed `2026`. It evaluates the regression model with MAE, RMSE, and R-squared, prints its coefficients, and predicts a score for the example student. For classification, it compares Logistic Regression, a depth-4 Decision Tree, and a 100-tree Random Forest using accuracy, precision, recall, F1, and confusion matrices.

The classification recommendation prioritizes recall for the at-risk class, since missing a student who needs support is costly. Predictions are indicators for teacher review, not certain outcomes.
