# Titanic Survival Analysis

## 📌 Project Overview

This project performs a basic **Titanic Survival Analysis** using Python. It loads the Titanic dataset, checks the dataset information and missing values, cleans the data, and creates visualizations to analyze passenger survival.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

The project imports these libraries for data analysis and visualization.

## 📂 Dataset

The project uses a Titanic CSV dataset named `titanicc.csv`. The dataset is loaded using Pandas.

## 🔍 Project Steps

### 1. Load the Dataset

The Titanic dataset is loaded using `pd.read_csv()` and the first five rows are displayed.

### 2. Explore the Dataset

The program displays:

* Dataset information
* Number of missing values in each column

This is done using `df.info()` and `df.isnull().sum()`.

### 3. Data Cleaning

Missing values are handled as follows:

* Missing `Age` values are replaced with the median age.
* Missing `Embarked` values are replaced with the mode.
* The `Cabin` column is removed from the dataset.

The program then checks the missing values again after cleaning.

## 📊 Data Visualization

The project creates the following visualizations:

### Survival Count

A count plot shows how many passengers survived and how many did not.

* `0` = Did not survive
* `1` = Survived

### Gender vs Survival

A count plot compares survival based on passenger gender.

### Passenger Class vs Survival

A count plot compares survival across different passenger classes (`Pclass`).

### Age Distribution

A histogram with KDE is used to visualize the age distribution of Titanic passengers.

## ▶️ How to Run

1. Install Python.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Place the Titanic CSV dataset in the appropriate project folder.
4. Update the dataset path in the Python file if necessary.
5. Run the Python program.

## 🎯 Learning Objectives

This project demonstrates:

* Reading CSV data using Pandas
* Exploring datasets
* Identifying missing values
* Cleaning missing data
* Using median and mode for missing-value treatment
* Removing unnecessary columns
* Creating count plots
* Creating histograms
* Performing basic exploratory data analysis (EDA)

## 👩‍💻 Author

**Khushboo Variya**

## 📌 Conclusion

The Titanic Survival Analysis project provides a simple introduction to **Exploratory Data Analysis (EDA)** using Python. It examines passenger survival according to survival status, gender, passenger class, and age distribution.

