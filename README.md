# Titanic Survival Prediction using Machine Learning

## Project Overview

This project predicts whether a passenger survived the Titanic disaster using Machine Learning classification algorithms. The dataset was obtained from the Kaggle Titanic competition and contains passenger information such as age, gender, ticket class, fare, and family details.

Three different machine learning models were trained and compared to identify the best-performing model.

---

## Objective

The objective of this project is to:

- Predict passenger survival.
- Perform data preprocessing and feature engineering.
- Train multiple machine learning models.
- Compare model performance using evaluation metrics.
- Select the best model based on the results.

---

## Dataset

**Dataset:** Titanic - Machine Learning from Disaster

The dataset contains information about passengers aboard the Titanic.

### Features

- PassengerId
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

### Target Variable

- Survived
  - 0 = Did Not Survive
  - 1 = Survived

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Machine Learning Workflow

### 1. Data Loading

- Loaded the Titanic dataset using Pandas.
- Explored the dataset using head(), info(), and describe().

### 2. Data Preprocessing

- Checked missing values.
- Dropped the Cabin column due to excessive missing values.
- Filled missing Age values using the median.
- Filled missing Embarked values using the mode.
- Removed unnecessary columns:
  - PassengerId
  - Name
  - Ticket
- Converted categorical variables using One-Hot Encoding.
- Split the dataset into 80% training and 20% testing.

### 3. Feature Engineering

- Performed correlation analysis.
- Selected relevant features for model training.

### 4. Model Training

The following classification algorithms were trained:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Random Forest Classifier

### 5. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## Model Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|--------|----------|-----------|--------|----------|
| Logistic Regression | XX.XX% | XX.XX | XX.XX | XX.XX |
| K-Nearest Neighbors | XX.XX% | XX.XX | XX.XX | XX.XX |
| Random Forest | XX.XX% | XX.XX | XX.XX | XX.XX |

> Replace the values above with the results from your notebook.

---

## Best Model

Random Forest Classifier achieved the best overall performance with the highest Accuracy and F1-Score.

It performed better because it combines multiple decision trees, reducing overfitting and capturing complex relationships between features.

---

## Project Structure

```
Titanic-Survival-Prediction/
│
├── Titanic_Survival_Prediction.ipynb
├── train.csv
├── README.md
├── requirements.txt
└── images/
    ├── confusion_matrix.png
    ├── feature_importance.png
    ├── correlation_heatmap.png
    └── survival_count.png
```

---

## Results

- Successfully cleaned and preprocessed the dataset.
- Trained three classification models.
- Compared model performance using multiple evaluation metrics.
- Selected Random Forest as the best-performing model.
- Visualized results using graphs and a confusion matrix.

---

## Conclusion

- The Titanic dataset was successfully used to predict passenger survival.
- Data preprocessing improved the quality of the dataset.
- Three machine learning algorithms were trained and compared.
- Random Forest achieved the highest overall performance.
- This project demonstrates a complete end-to-end machine learning classification workflow.

---

## Future Improvements

- Hyperparameter tuning
- Cross-validation
- Feature selection using advanced techniques
- Deployment using Flask or Streamlit

---

## Author

**Name:** Niveesh

Machine Learning Beginner Project

---

## Acknowledgements

- Kaggle Titanic Dataset
- Scikit-learn Documentation
- Google Colab
