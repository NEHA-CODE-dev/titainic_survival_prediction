# Titanic Survival Prediction

## Project Overview

This project predicts whether a passenger survived the Titanic disaster using machine learning classification algorithms. The project includes data preprocessing, feature engineering, model training, evaluation, and model explainability.

## Dataset

* **Dataset:** Titanic Survival Dataset
* **Task:** Binary Classification
* **Target Variable:** `Survived`

  * `0` = Did Not Survive
  * `1` = Survived

## Project Workflow

1. Imported required libraries.
2. Loaded and explored the dataset.
3. Performed Exploratory Data Analysis (EDA).
4. Handled missing values.
5. Performed feature engineering.
6. Encoded categorical variables.
7. Split the dataset into training and testing sets.
8. Trained multiple classification models.
9. Evaluated model performance.
10. Selected the best model.
11. Saved the trained model using Joblib.

## Feature Engineering

The following new features were created:

* **Title:** Extracted passenger titles (Mr, Mrs, Miss, Master, Rare) from the `Name` column.
* **FamilySize:** Created using `SibSp + Parch + 1`.
* **CabinPresent:** Indicates whether cabin information is available (1 = Present, 0 = Missing).

## Missing Value Handling

* Missing values in **Age** were filled using the median.
* Missing values in **Fare** were filled using the median.
* Cabin information was transformed into the `CabinPresent` feature.

## Machine Learning Models

The following classification models were trained and compared:

* Logistic Regression
* Random Forest Classifier

## Model Evaluation

Evaluation metrics used:

* Accuracy
* Precision
* Recall
* F1-Score
* Classification Report

Both models achieved excellent performance on the provided dataset. Random Forest was selected as the final model because it also provides feature importance for model explainability.

## Model Explainability

Feature importance from the Random Forest model was used to identify the most influential features contributing to survival prediction.

## Model Saving

The final trained model was saved using:

* `joblib`
* File: `titanic_model.pkl`

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Joblib
* Jupyter Notebook

## Project Structure

```text
Titanic_Survival_Prediction/
│
├── Titanic_Survival.ipynb
├── Titanic-Dataset.csv
├── titanic_model.pkl
└── README.md
```

## Conclusion

This project demonstrates the complete workflow of a machine learning classification problem, including data preprocessing, feature engineering, model training, evaluation, and model saving. It highlights how engineered features and appropriate preprocessing can improve predictive performance while maintaining model interpretability.
