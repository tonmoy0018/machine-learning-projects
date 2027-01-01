# Machine Learning Projects

Practice projects and coursework as Jupyter notebooks, grouped by topic: data analysis, regression, classification, clustering, dimensionality reduction, time series and deep learning.

## Data analysis

| Project | What it covers |
| --- | --- |
| [iris-r](data-analysis/iris-r) | Summary statistics and correlation on Iris, in R |
| [titanic-r](data-analysis/titanic-r) | Cleaning, charts, hypothesis tests and logistic regression on Titanic, in R |

## From scratch

| Project | What it covers |
| --- | --- |
| [house-price](from-scratch/house-price) | Prediction, error and cost functions for linear regression |
| [house-price-gradient-descent](from-scratch/house-price-gradient-descent) | Gradient descent predicting house price from area |
| [multiple-linear-regression](from-scratch/multiple-linear-regression) | Multiple linear regression on a small salary example |
| [student-performance-gradient-descent](from-scratch/student-performance-gradient-descent) | Gradient descent predicting math score from reading score |
| [iris-linear-regression](from-scratch/iris-linear-regression) | Petal width from petal length, with scikit-learn and with gradient descent from scratch |
| [neural-network-backpropagation](from-scratch/neural-network-backpropagation) | A tiny neural network trained by hand-written backpropagation |
| [sigmoid-function](from-scratch/sigmoid-function) | The sigmoid function, plotted |

## Regression

| Project | What it covers |
| --- | --- |
| [housing-linear-sgd](regression/housing-linear-sgd) | LinearRegression and SGDRegressor compared on housing data |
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
| [svm-breast-cancer](classification/svm-breast-cancer) | Breast cancer | SVM, decision tree |
| [perceptron-iris](classification/perceptron-iris) | Iris | Perceptron |

## Clustering

| Project | What it covers |
| --- | --- |
| [dbscan-vs-kmeans](clustering/dbscan-vs-kmeans) | DBSCAN and K-means on moon-shaped data |
| [kmeans-iris](clustering/kmeans-iris) | K-means on Iris |
| [mall-customers](clustering/mall-customers) | Customer segments with K-means |

## Dimensionality reduction

| Project | What it covers |
| --- | --- |
| [pca-breast-cancer](dimensionality-reduction/pca-breast-cancer) | Logistic regression accuracy with and without PCA |

## Time series

| Project | What it covers |
| --- | --- |
| [air-passengers-arima](time-series/air-passengers-arima) | 30-month ARIMA forecast of airline passengers |

## Deep learning

| Project | What it covers |
| --- | --- |
| [bengali-vit](deep-learning/bengali-vit) | Vision transformer fine-tuned on 119 Bengali compound character classes. The saved run covers the first 9 of 30 epochs and has no test set score. |

## Running the notebooks

```bash
pip install notebook numpy pandas matplotlib seaborn scikit-learn statsmodels
jupyter notebook
```

The two projects in `data-analysis` need an R kernel. `bengali-vit` was run on a Colab GPU and installs its own packages.

Start each notebook from its own folder so it can find its data. These files are not included and must be added first:

- `house_price_regression_dataset.csv` for `regression/house-price-sgd`
- `bangladesh_student_performance_updated.csv` for `regression/student-performance-pipelines` and `regression/student-marks-errors`
- `StudentsPerformance.csv` for `from-scratch/student-performance-gradient-descent`
- `iris.csv` for `data-analysis/iris-r`
- `data.csv` (Breast Cancer Wisconsin) for `classification/svm-breast-cancer`
- `Mall_Customers.csv` for `clustering/mall-customers`
- `archive.zip` (RAS compound character dataset) for `deep-learning/bengali-vit`
- `Iris - all-numbers.csv` for `from-scratch/iris-linear-regression`
