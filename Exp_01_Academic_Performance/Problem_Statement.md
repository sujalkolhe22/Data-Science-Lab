# 📊 Experiment No. 01 – Academic Performance Dataset

## 🎯 Aim

To create an Academic Performance Dataset using Python and perform data preprocessing techniques such as handling missing values, correcting inconsistencies, detecting and treating outliers, and applying data transformation.

---

## 📌 Problem Statement

In educational institutions, student performance is evaluated using different parameters such as attendance, academic marks, study hours, and grades.

However, real-world datasets may contain missing values, incorrect entries, inconsistent formats, and unusual observations. These issues can affect the accuracy and reliability of data analysis.

In this experiment, an Academic Performance Dataset is created using Python. Various data preprocessing techniques are applied to clean and prepare the dataset for further analysis.

The experiment focuses on improving data quality by identifying missing values, correcting invalid entries, detecting outliers using the Interquartile Range (IQR) method, and applying Min-Max Scaling to numerical attributes.

---

## 🗂️ Dataset Description

The dataset contains information about students and their academic performance.

| Column Name | Description |
|---|---|
| Student_ID | Unique identification number of each student |
| Name | Name of the student |
| Attendence | Student attendance percentage |
| Marks | Academic marks obtained by the student |
| Study_Hours | Number of hours spent studying |
| Grade | Academic grade achieved by the student |

### 📋 Dataset Structure

The dataset includes the following attributes:

- **Student_ID:** Identifies each student uniquely.
- **Name:** Stores the student's name.
- **Attendence:** Represents attendance percentage.
- **Marks:** Represents academic performance.
- **Study_Hours:** Represents daily study hours.
- **Grade:** Represents the student's academic grade.

---

## 🎯 Objectives

1. To create an Academic Performance Dataset using Pandas.
2. To identify missing values in the dataset.
3. To handle missing numerical values using the median method.
4. To identify and correct inconsistent or invalid data entries.
5. To detect outliers using the Interquartile Range (IQR) method.
6. To treat outliers and improve dataset quality.
7. To apply Min-Max Scaling to numerical attributes.
8. To save the processed dataset in CSV format.

---

## ⚙️ Tools and Technologies Used

| Tool / Library | Purpose |
|---|---|
| Python | Programming language |
| Anaconda | Python development environment |
| Jupyter Notebook | Writing and executing Python code |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Scikit-learn | Min-Max Scaling |

---

## 🔄 Methodology / Steps Performed

### 1️⃣ Import Required Libraries

Import Pandas, NumPy, and MinMaxScaler from Scikit-learn.

### 2️⃣ Create the Dataset

Create a DataFrame containing student information, attendance, marks, study hours, and grades.

### 3️⃣ Identify Missing Values

Use the `isnull().sum()` function to identify the number of missing values in each column.

### 4️⃣ Handle Missing Values

Replace missing numerical values with the median of their respective columns using the `fillna()` function.

### 5️⃣ Handle Inconsistencies

Use the `clip()` function to restrict numerical values within valid ranges and standardize grade entries using uppercase conversion and whitespace removal.

### 6️⃣ Detect Outliers

Apply the Interquartile Range (IQR) method to identify unusual values in numerical attributes.

**IQR Formula:**

IQR = Q3 − Q1

Lower Limit = Q1 − 1.5 × IQR

Upper Limit = Q3 + 1.5 × IQR

### 7️⃣ Apply Data Transformation

Apply Min-Max Scaling to numerical attributes using Scikit-learn's `MinMaxScaler()`.

The transformation converts numerical values into a range between 0 and 1.

**Formula:**

X_scaled = (X − X_min) / (X_max − X_min)

### 8️⃣ Save the Processed Dataset

Save the final processed dataset in CSV format using Pandas' `to_csv()` function.

---

## 📈 Data Preprocessing Workflow

```text
       📂 Academic Performance Dataset
                    |
                    ▼
          📥 Import Libraries
                    |
                    ▼
           🔍 Check Missing Values
                    |
                    ▼
           🧹 Handle Missing Values
                    |
                    ▼
         ⚙️ Handle Inconsistencies
                    |
                    ▼
           📊 Detect Outliers
                    |
                    ▼
           🛠️ Treat Outliers
                    |
                    ▼
          🔄 Min-Max Scaling
                    |
                    ▼
           💾 Save CSV Dataset
                    |
                    ▼
          ✅ Cleaned Dataset
```

---

## 📚 Functions and Methods Used

| Function / Method | Description |
|---|---|
| `pd.DataFrame()` | Creates a dataset |
| `isnull().sum()` | Identifies missing values |
| `median()` | Calculates the median |
| `fillna()` | Replaces missing values |
| `clip()` | Restricts values within a specified range |
| `str.upper()` | Converts text to uppercase |
| `str.strip()` | Removes unnecessary spaces |
| `quantile()` | Calculates quartiles |
| `MinMaxScaler()` | Performs Min-Max Scaling |
| `fit_transform()` | Fits and transforms numerical data |
| `to_csv()` | Saves data into a CSV file |

---

## ✅ Expected Outcome

After completing this experiment:

- An Academic Performance Dataset is created successfully.
- Missing values are identified and handled.
- Inconsistent entries are standardized.
- Invalid numerical values are restricted to valid ranges.
- Outliers are detected using the IQR method.
- Numerical attributes are transformed using Min-Max Scaling.
- The processed dataset is saved in CSV format.

---

## 🏁 Conclusion

In this experiment, an Academic Performance Dataset was created using Python. Data preprocessing techniques were performed to improve the quality and consistency of the dataset.

Missing values were handled using the median method, inconsistencies were corrected using data cleaning techniques, outliers were detected using the IQR method, and Min-Max Scaling was applied to numerical attributes.

Thus, the experiment demonstrates the importance of data preprocessing in preparing reliable datasets for further data analysis and machine learning applications.

---

**Experiment No.:** 01  
**Experiment Name:** Academic Performance Dataset  
**Environment:** Anaconda – Jupyter Notebook  
**Programming Language:** Python
