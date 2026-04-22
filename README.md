# Engage-2-Value: From Clicks to Conversions

This project was developed as part of the **Machine Learning Programming (MLP)** course under the **IIT Madras BS Degree in Data Science & Applications**.

## Objective

The goal of this project is to predict **purchase value** from multi-session digital behavioural data using machine learning regression techniques.
The project explores how user interaction signals across sessions can help estimate conversion value effectively.

## Dataset

The dataset used for this project was sourced from Kaggle.

A **sample dataset** is included in this repository for demonstration.


## Project Workflow

The workflow followed in this project includes:

1. Data Loading and Inspection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Selection and Transformation
5. Model Training using multiple regression algorithms
6. Model Evaluation and Performance Comparison
7. Selection of the best-performing model

## Models Used

The following regression models were implemented and compared:

* Linear Regression
* Random Forest Regressor
* XGBoost Regressor
* LightGBM Regressor
* CatBoost Regressor

## Evaluation Metrics

Model performance was evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

These metrics helped compare prediction accuracy across models and identify the most suitable approach.

## Repository Structure

Engage-2-Value/
│
├── notebook/
│   └── Engage-2-Value.ipynb
│
├── datasets/
│   └── sample_train.csv
│
├── requirements.txt
│
└── README.md

## How to Run the Project

Clone the repository:

git clone https://github.com/22f1001235/Engage-2-Value.git

Navigate into the folder:

cd Engage-2-Value

Install dependencies:

pip install -r requirements.txt

Open the notebook and run all cells:

notebook/Engage-2-Value.ipynb

## Results

Multiple regression models were trained and evaluated to predict purchase value.

Among the tested models, boosting-based algorithms such as **CatBoost, LightGBM, and XGBoost** demonstrated strong performance compared to baseline regression methods.

Best-performing model:
CatBoost (example — confirm from your notebook)

Achieved lowest RMSE among all models tested.

## Course Information

Course: Machine Learning Programming
Program: IIT Madras BS Degree in Data Science & Applications

## Author

Muskan Singh
