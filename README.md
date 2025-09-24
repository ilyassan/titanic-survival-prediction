# Titanic Survival Prediction

This repository contains a Jupyter Notebook that explores the classic Titanic dataset. It includes data cleaning, feature engineering, and a logistic regression model to predict passenger survival.

## Dataset

The dataset used in this project is the famous Titanic dataset from Kaggle. It contains information about passengers on the Titanic, such as their age, sex, class, and whether they survived or not. The `titanic_train.csv` file is included in this repository.

## Notebook

The `script.ipynb` notebook contains all the code for this project. It is divided into the following sections:

*   **Data Loading and Initial Exploration:** The data is loaded from the `titanic_train.csv` file and its structure is examined.
*   **Data Cleaning and Preprocessing:** Missing values are handled and categorical features are converted to numerical ones.
*   **Feature Engineering:** New features are created from existing ones to improve the model's performance.
*   **Model Training and Evaluation:** A logistic regression model is trained on the preprocessed data and its performance is evaluated.

## How to Use

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/titanic-survival-prediction.git
    ```
2.  **Install the dependencies:**
    ```bash
    pip install pandas scikit-learn jupyter
    ```
3.  **Start Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```
4.  **Open `script.ipynb` and run the cells.**

## Results

The logistic regression model achieves an accuracy of approximately 79% on the validation set.
