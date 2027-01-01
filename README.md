# Machine Learning Projects

Practice projects and assignments in regression and classification, as Jupyter notebooks. Each folder was its own repository and keeps its commit history here.

## From scratch (no scikit-learn)

| Project | What it covers |
| --- | --- |
| [house-price](from-scratch/house-price) | Prediction, error and cost functions for linear regression |
| [multiple-linear-regression](from-scratch/multiple-linear-regression) | Multiple linear regression on a small salary example |
| [student-performance-gradient-descent](from-scratch/student-performance-gradient-descent) | Gradient descent predicting math score from reading score |
| [sigmoid-function](from-scratch/sigmoid-function) | The sigmoid function, plotted |

## Regression

| Project | What it covers |
| --- | --- |
| [house-price-sgd](regression/house-price-sgd) | House price assignment with LinearRegression and SGDRegressor |
| [multiple-linear-regression-sklearn](regression/multiple-linear-regression-sklearn) | LinearRegression and SGDRegressor on the small salary example |
| [student-performance-pipelines](regression/student-performance-pipelines) | Student performance with preprocessing pipelines |
| [student-marks-errors](regression/student-marks-errors) | Another saved run of the student performance notebook |

## Classification

| Project | Data | Models |
| --- | --- | --- |
| [decision-tree](classification/decision-tree) | Iris, Titanic | Decision tree |
| [random-forest](classification/random-forest) | Breast cancer | Random forest, decision tree |
| [knn-wine](classification/knn-wine) | Wine | K-nearest neighbors |
| [logistic-regression-titanic](classification/logistic-regression-titanic) | Titanic | Logistic regression |
| [income-prediction](classification/income-prediction) | Adult Income | Logistic regression, K-nearest neighbors |

## Running the notebooks

```bash
pip install notebook numpy pandas matplotlib seaborn scikit-learn
jupyter notebook
```

Start each notebook from its own folder so it can find its data. These files are not included and must be added first:

- `house_price_regression_dataset.csv` for `regression/house-price-sgd`
- `bangladesh_student_performance_updated.csv` for `regression/student-performance-pipelines` and `regression/student-marks-errors`
- `StudentsPerformance.csv` for `from-scratch/student-performance-gradient-descent`
