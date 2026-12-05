# Sinc Function Estimation

A Machine Learning project focused on estimating the Sinc function using different regression techniques. The project investigates how sample size, noise, and outliers affect regression model performance and function approximation accuracy.

## Project Overview

The objective of this project is to approximate the Sinc function using regression models and compare their performance under different experimental conditions.

The experiments explore:
- Different training sample sizes
- Clean and noisy datasets
- Datasets with and without outliers
- Polynomial degrees and regularization parameters

## Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Methodology

### 1. Data Generation

- Generating samples from the Sinc function
- Creating clean and noisy datasets
- Experimenting with 100, 300, and 1000 samples
- Introducing outliers to evaluate model robustness

### 2. Regression Models

The following regression techniques are implemented and compared:

- **Linear Regression:** Baseline model for function approximation.
- **Polynomial Regression:** Captures nonlinear patterns using polynomial features with different degrees.
- **Ridge Regression:** Applies L2 regularization to control model complexity.
- **Lasso Regression:** Uses L1 regularization to penalize model coefficients.
- **Elastic Net:** Combines L1 and L2 regularization.

### 3. Performance Evaluation

Models are evaluated using:

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)

The experiments compare model performance across different sample sizes, noise levels, and outlier conditions.

## Experimental Analysis

The project investigates several aspects of regression performance:

- Effect of training sample size on estimation accuracy
- Impact of noise on regression models
- Sensitivity of polynomial regression to model complexity
- Effect of outliers on prediction performance
- Comparison of regularization techniques
- Robustness of different models under varying conditions

## Results & Visualization

The notebook includes:

- Original Sinc function and sampled data visualizations
- Clean vs. noisy data comparisons
- Regression fitting curves
- Model performance comparisons
- MSE and MAE analysis
- Outlier impact analysis
- Best polynomial degree and regularization parameter comparisons

## How to Run

1. Clone the repository:

   git clone https://github.com/SobhanEyvazipourKDZ/Sinc-Function-Estimation.git

2. Install the required libraries:

   pip install numpy matplotlib scikit-learn

3. Open `Function_Estimation_Project.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells sequentially.

## Author

**Sobhan Eyvazipour**

[GitHub](https://github.com/SobhanEyvazipourKDZ)
