# Simple Linear Regression

## Overview
This notebook demonstrates Simple Linear Regression using a small sample dataset. It calculates the slope and intercept manually, predicts output values, and plots the regression line against the observed data.

## Objective
To understand the relationship between one independent variable (`X`) and one dependent variable (`y`) and fit a straight line to the observations.

## Libraries Used
- **NumPy** – array operations.
- **Matplotlib** – plotting the observations and fitted line.

## Dataset
The notebook defines the following sample values directly in Python:

```python
X = [1, 2, 3, 4, 5]
y = [2, 4, 5, 4, 5]
```

Here, `X` is the independent variable and `y` is the dependent variable.

## Method
The regression equation is:

`y = a + bX`

Where:
- `a` is the intercept.
- `b` is the slope.

The notebook calculates the slope using:

`b = (nΣxy - ΣxΣy) / (nΣx² - (Σx)²)`

Then it calculates the intercept:

`a = (Σy - bΣx) / n`

Predicted values are calculated using:

`y_pred = a + bX`

## Work Performed
1. Defines the sample `X` and `y` values.
2. Imports NumPy and Matplotlib.
3. Converts the lists into NumPy arrays.
4. Displays a line plot and a scatter plot of the data.
5. Calculates the number of observations and the required summations.
6. Computes the slope (`b`) and intercept (`a`).
7. Calculates predicted values.
8. Plots the actual observations and the best-fit regression line.

## How to Run
1. Open `ml_24052070.ipynb` in Jupyter Notebook or VS Code.
2. Install the required libraries:

   ```bash
   pip install numpy matplotlib jupyter
   ```

3. Run the notebook cells from top to bottom.

## Notes
- The regression coefficients are calculated directly using the mathematical formula, rather than using a machine learning library.
- The notebook uses a small, manually defined dataset for demonstration.
