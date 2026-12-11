# Exploratory Data Analysis (EDA)

## Overview
This notebook performs basic Exploratory Data Analysis on the `PCINSDPConstant.csv` dataset. It uses Pandas, NumPy, Matplotlib, and Seaborn to inspect the dataset, check for missing values, and visualize income-related patterns.

## Objective
- Understand the structure and contents of the dataset.
- Inspect columns, data types, summary statistics, and unique values.
- Check for missing values.
- Visualize income distribution and trends over the years.

## Libraries Used
- **NumPy** – numerical computing.
- **Pandas** – loading and inspecting tabular data.
- **Matplotlib** – creating plots.
- **Seaborn** – statistical visualizations.

## Dataset
The notebook reads a CSV file named:

`PCINSDPConstant.csv`

Place this file in the same working directory as the notebook before running it.

The notebook renames the columns to:
- `Sr_No`
- `Year`
- `Income`
- `Percentage_Change`

## Work Performed
1. Imports the required Python libraries.
2. Loads the CSV file into a Pandas DataFrame.
3. Displays the first and last rows.
4. Checks the dataset shape, column names, data types, and information.
5. Generates descriptive statistics and counts unique values.
6. Checks unique years and renames the columns.
7. Checks missing values and visualizes them using a heatmap.
8. Creates visualizations:
   - Histogram of income.
   - Seaborn histogram with KDE.
   - Box plot of income.
   - Scatter plot of Year vs Income.
   - Line plot showing the income trend over years.
   - Bar chart of percentage change by year.

## How to Run
1. Keep `ml_EDA.ipynb` and `PCINSDPConstant.csv` in the same folder.
2. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```

3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `ml_EDA.ipynb` and run the cells from top to bottom.

## Notes
- The notebook performs exploratory analysis and visualization; it does not train a machine learning model.
- The CSV dataset is required and is not embedded in the notebook.
