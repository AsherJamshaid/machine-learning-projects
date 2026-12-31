# Student Performance Prediction Using Linear Regression

## Project Overview

This project uses Machine Learning to predict students' exam scores based on different factors such as study hours, attendance, sleep hours, previous scores, and physical activity.

The project implements a regression model using Python and Scikit-learn.

## Dataset

**Dataset:** Student Performance Factors

**Source:** [Kaggle – Student Performance Factors](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors)

The dataset contains 6,607 student records and 20 columns.

For this project, five input features were selected:

- Hours Studied
- Attendance
- Sleep Hours
- Previous Scores
- Physical Activity

**Target variable:** Exam Score

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- StandardScaler
- SGDRegressor

## Project Workflow

1. Loaded the dataset using Pandas.
2. Explored the dataset and checked for missing values.
3. Selected relevant input features and the target variable.
4. Split the data into training and testing sets (80% training, 20% testing).
5. Applied feature scaling using StandardScaler.
6. Trained a regression model using SGDRegressor.
7. Generated predictions on the test dataset.
8. Evaluated model performance using regression metrics.

## Model Evaluation

The model was evaluated using the following metrics:

| Metric | Result |
|---|---:|
| MAE | 1.35 |
| MSE | 5.33 |
| RMSE | 2.31 |
| R² Score | 0.623 |

### Results Interpretation

- **MAE:** Predictions differ from actual exam scores by approximately 1.35 marks on average.
- **RMSE:** The root mean squared error is approximately 2.31 marks.
- **R² Score:** The model explains approximately 62.3% of the variation in exam scores.

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install pandas numpy scikit-learn jupyter
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `student_performance.ipynb` and run the cells.

## Conclusion

This project demonstrates a basic Machine Learning regression workflow, from data preparation and feature scaling to model training, prediction, and evaluation.

It was developed as a learning project to gain practical experience with Linear Regression concepts and Scikit-learn.