# Multiple Linear Regression

## Overview
This notebook demonstrates Multiple Linear Regression using 20 observations and three independent variables (`X1`, `X2`, and `X3`) to predict a dependent variable (`Y`).

It calculates the regression coefficients using the Normal Equation and compares actual values with fitted values.

## Objective
To model the relationship between one dependent variable and multiple independent variables.

## Libraries Used
- **NumPy** – matrix and numerical operations.
- **Pandas** – creating and displaying the dataset as a DataFrame.
- **Matplotlib** – plotting the data and fitted values.

## Dataset
The notebook defines 20 observations directly in Python. The variables are:
- `Y` – dependent variable.
- `X1` – first independent variable.
- `X2` – second independent variable.
- `X3` – third independent variable.

The data is stored in a Pandas DataFrame for display.

## Method
The multiple linear regression model is:

`Y = b0 + b1X1 + b2X2 + b3X3`

The coefficients are calculated using the Normal Equation:

`W = (XᵀX)⁻¹ XᵀY`

Where:
- `X` is the design matrix, including a column of ones for the intercept.
- `Y` is the column vector of observed dependent-variable values.
- `W` contains the intercept and regression coefficients.
- `Xᵀ` is the transpose of `X`.

## Work Performed
1. Imports NumPy, Pandas, and Matplotlib.
2. Defines the 20 values for `Y`, `X1`, `X2`, and `X3`.
3. Creates and displays a DataFrame.
4. Creates scatter plots to inspect the independent variables against `Y`.
5. Builds the design matrix by adding a column of ones.
6. Reshapes `Y` into a column vector.
7. Calculates `XᵀX`.
8. Computes the inverse of `XᵀX`.
9. Calculates `XᵀY`.
10. Computes the regression weights using the Normal Equation.
11. Predicts the fitted values.
12. Plots actual values and fitted values against observation number.

## How to Run
1. Open `ml_24052070_1.ipynb` in Jupyter Notebook or VS Code.
2. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib jupyter
   ```

3. Run all notebook cells in order.

## Notes
- The dataset is defined inside the notebook; no external CSV file is required.
- The implementation uses the matrix inverse in the Normal Equation. This requires `XᵀX` to be invertible.
- The notebook demonstrates the mathematical implementation of Multiple Linear Regression rather than using a pre-built regression estimator.
