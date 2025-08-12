# 🚗 Car Price Prediction

## 🚀 Project Description

This project focuses on building a machine learning model to predict the price of a car based on various features. The goal is to develop a robust prediction model using a dataset containing detailed information about different car models.

## 📊 Dataset

The dataset used is `CarPrice_Assignment.csv`. It contains 205 rows and 26 columns, including features like `car_ID`, `CarName`, `fueltype`, `horsepower`, and `price`.

## 🛠️ Methodology

The project follows a standard machine learning workflow:

1.  **Library Imports:** Essential libraries for data manipulation, visualization, and modeling were imported, including `pandas`, `numpy`, `matplotlib.pyplot`, `seaborn`, and various modules from `sklearn`.
2.  **Data Loading and Inspection:** The dataset was loaded and inspected to understand its structure, shape, and data types.
3.  **Data Cleaning:**
      * The `car_ID` column was dropped.
      * Car brand names were extracted from the `CarName` column, and typos such as 'maxda', 'porcshce', 'toyouta', 'vokswagen', and 'vw' were corrected.
      * The original `CarName` column was then dropped.
      * Missing values were checked, and none were found.
4.  **Exploratory Data Analysis (EDA):** The project includes an exploratory data analysis phase to understand the data before modeling.
5.  **Model Building:** The model was likely built using various machine learning algorithms, including `LinearRegression` and `RandomForestRegressor`, along with preprocessing steps like `OneHotEncoder` and `StandardScaler`.
6.  **Model Evaluation:** The performance of the models was evaluated using metrics such as `mean_absolute_error`, `mean_squared_error`, and `r2_score`.
7.  **Model Deployment:** The `pickle` library was imported, which suggests the final model was saved for future use.

## 💻 Technologies Used

  * Python
  * Jupyter Notebook
  * Pandas
  * Numpy
  * Matplotlib
  * Seaborn
  * Scikit-learn
  * Pickle

## ⚙️ Setup and Installation

To run this project, you will need to have Python and the following libraries installed.

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

You can then run the Jupyter Notebook to replicate the analysis and model training.

## 🚀 Usage

1.  Clone the repository:
    ```bash
    git clone https://github.com/SHALINISAURAV/Car-Price-Prediction/edit/main
    ```
2.  Navigate to the project directory:
    ```bash
    cd Car Price Prediction
    ```
3.  Run the Jupyter Notebook:
    ```bash
    jupyter notebook "Car Price Prediction (1).ipynb"
    ```
4.  Follow the steps in the notebook to see the data analysis and model in action.
5.  ## 👩‍💻Author
6.     Shalini Saurav 
