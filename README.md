# Titanic Survival Prediction

## Description

This project trains a **Logistic Regression** model to predict whether a passenger survived the Titanic disaster. The notebook includes: data loading and cleaning, feature encoding and scaling, model training and evaluation, visualizations (ROC Curve, Confusion Matrix, Feature Importance), and example predictions using a helper function.

## How to Run

Install dependencies:

```
pip install -r requirements.txt
```

Open the notebook:

```
jupyter notebook
```

Then open **notebook.ipynb** and run all cells.

## Example Input/Output

Example function call:

```
predict_survival(sex='female', age=25, pclass=1, fare=100, sibsp=0, parch=0)
```

Output:

```
Predicted survival probability: 0.92
```

## Files

```
notebook.ipynb     → Main notebook (data prep, training, evaluation)
requirements.txt   → Dependencies list
README.md          → Description & usage instructions
predict.py         → (optional) Wrapper for predict_survival()
```
