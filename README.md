# House Price Prediction using Machine Learning

## Project Overview

This project focuses on predicting residential house prices using supervised machine learning regression techniques. It involves exploratory data analysis, data preprocessing, feature scaling, visualization, and regression model development.

Two regression algorithms, Linear Regression and K-Nearest Neighbors (KNN) Regression, are implemented and evaluated to compare their predictive performance.

## Objectives

- Understand the relationship between housing features and house prices.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Identify and handle outliers using the Interquartile Range (IQR) method.
- Apply feature scaling.
- Build regression models using Linear Regression and KNN.
- Evaluate and compare model performance.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset Information

The project uses a house price regression dataset containing 1,000 records and 8 columns.

### Dataset Features

| Feature | Description |
|---|---|
| Square_Footage | Total area of the house |
| Num_Bedrooms | Number of bedrooms |
| Num_Bathrooms | Number of bathrooms |
| Year_Built | Year the house was constructed |
| Lot_Size | Size of the land |
| Garage_Size | Garage capacity |
| Neighborhood_Quality | Neighborhood quality score |
| House_Price | Target variable representing house price |

**Target Variable:** `House_Price`

## Project Workflow

### 1. Data Loading and Exploration
- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Examined dataset dimensions, columns, data types, and statistical summaries.

### 2. Data Preprocessing
- Checked for missing values.
- Applied missing-value handling operations.
- Identified and removed duplicate records.
- Detected and removed outliers using the IQR method.
- Applied encoding using Pandas `get_dummies()`.

### 3. Exploratory Data Analysis

Performed univariate and bivariate analysis using:

- Histograms
- Boxplots
- Count plots
- Correlation heatmap
- Scatter plots

### 4. Feature Transformation and Scaling

- Applied logarithmic transformation to the target variable (`House_Price`).
- Separated independent features (X) and the target variable (y).
- Split the dataset into training and testing sets.
- Used an 80:20 train-test split with `random_state=42`.
- Applied StandardScaler for feature scaling.

### 5. Model Development

Implemented two regression algorithms:

**Linear Regression**
- Established a linear relationship between input features and the target variable.
- Trained the model using the training dataset.

**K-Nearest Neighbors (KNN) Regression**
- Used 5 nearest neighbors.
- Applied feature scaling before model training.
- Generated predictions using the trained model.

### 6. Model Evaluation

Evaluated model performance using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- Adjusted R-squared

Note: The target variable was logarithmically transformed before model training. Therefore, the reported error metrics are calculated in the transformed target space. The reported MAPE should not be interpreted as percentage error on original house prices.

## Model Performance

The following results were obtained from the notebook:

| Metric | Linear Regression | KNN Regression |
|---|---:|---:|
| MAE | 0.090783 | 0.133525 |
| MSE | 0.012923 | 0.032752 |
| RMSE | 0.113680 | 0.180976 |
| MAPE (%) | 0.695987 | 1.031608 |
| Adjusted R² | 0.944290 | 0.858808 |

### Results and Conclusion

Based on the experimental results, Linear Regression performed better than KNN Regression across the reported evaluation metrics.

Linear Regression achieved an Adjusted R² of approximately 0.9443, while KNN Regression achieved approximately 0.8588.

This indicates that Linear Regression provided a better fit for this dataset under the selected preprocessing and train-test split.

## Project Structure

```text
House-Price-Prediction/
│
├── house_price_regression_dataset.csv
├── house_price_regression.ipynb
└── README.md
```

## Installation and Execution

### Prerequisites

- Python 3.x
- Jupyter Notebook

### Step 1: Clone the repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to the project directory

```bash
cd House-Price-Prediction
```

### Step 3: Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the notebook

Open `house_price_regression.ipynb` and execute the notebook cells sequentially.

Make sure the CSV dataset is in the same directory as the notebook.

## Future Enhancements

- Experiment with additional regression algorithms.
- Implement cross-validation for more reliable evaluation.
- Perform hyperparameter tuning.
- Compare models using consistent evaluation metrics.
- Convert predictions back to the original house price scale for interpretation.
- Develop a simple web application for interactive house price prediction.

## Project Information

**Project Category:** Machine Learning

**Learning Area:** Supervised Learning – Regression

**Implementation:** Python and Scikit-learn

**Environment:** Jupyter Notebook
