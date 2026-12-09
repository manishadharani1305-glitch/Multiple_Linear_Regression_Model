# Multiple Linear Regression

## Project Overview
This project implements **Multiple Linear Regression** using Python and Machine Learning to predict product profit based on sales, quantity, and discount.

The project uses the Sample Superstore dataset for training and testing the regression model.

## Objectives
- Understand Multiple Linear Regression.
- Perform data cleaning and preprocessing.
- Identify relationships between variables using correlation.
- Train and test a Machine Learning model.
- Predict profit using input features.
- Evaluate model performance using regression metrics.

## Dataset
**Dataset Name:** Sample Superstore Dataset

**Total Records:** 9,994

**Total Columns:** 21

**Selected Features:**
- Sales
- Quantity
- Discount

**Target Variable:**
- Profit

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Import required libraries.
2. Load the dataset.
3. Explore dataset shape and columns.
4. Check missing values.
5. Check duplicate records.
6. Select important columns.
7. Separate independent and dependent variables.
8. Split the dataset into training and testing data.
9. Train the Multiple Linear Regression model.
10. Predict profit.
11. Evaluate model performance.
12. Visualize correlation and predictions.
13. Save the trained model.

## Model Evaluation

The model was evaluated using the following metrics:

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 69.77 |
| Mean Squared Error (MSE) | 83592.67 |
| Root Mean Squared Error (RMSE) | 289.12 |
| R² Score | -0.72 |

**Note:** The negative R² score indicates that the current model performs poorly on the test data and needs further improvement.

## Visualizations
- Correlation Heatmap
- Actual vs Predicted Profit Graph

## Project Files
- `MLR.ipynb` – Jupyter Notebook containing the complete implementation.
- `Sample - Superstore.csv` – Dataset used for analysis.
- `multiple_linear_regression_model.pkl` – Saved trained model.

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `MLR.ipynb`.
5. Run all cells to execute the project.

## Conclusion
This project demonstrates the implementation of Multiple Linear Regression using the Superstore dataset. It predicts profit using sales, quantity, and discount and evaluates the model using different performance metrics.

---

**Project
