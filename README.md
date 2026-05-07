# Synent Technologies - Data Science Internship
## Task 8: Advanced Machine Learning Model (Loan Prediction)

### 📌 Project Overview
This project focuses on building a robust **Machine Learning** model to predict whether a loan application will be approved or rejected based on historical customer data. This is a **Binary Classification** problem, and it is a critical application of Data Science in the banking and finance sector.

### 📊 Dataset Analysis
The dataset contains information about loan applicants, including:
* **Demographics:** Gender, Marital Status, Education, Dependents.
* **Financial Status:** Applicant Income, Co-applicant Income.
* **Loan Details:** Loan Amount, Loan Term, and Credit History.
* **Target Variable:** `Loan_Status` (Approved or Rejected).

### 🛠️ Technologies & Methodology
* **Language:** Python
* **Libraries:** Pandas, Numpy, Matplotlib, Seaborn, Scikit-learn.
* **Preprocessing:** * Handled missing values using Mode and Median imputation.
    * Resolved data inconsistencies (e.g., converted '3+' in Dependents to a numeric value).
    * Transformed categorical text into numerical format using **Label Encoding**.
* **Algorithm:** **Random Forest Classifier** (Selected for its high accuracy and ability to handle non-linear relationships).

### 🚀 Key Results
* **Model Accuracy:** **75.61%**
* **Feature Importance:** According to the model analysis, **Credit History** is the most significant factor influencing loan approval, followed by the **Applicant's Income** and **Loan Amount**.

### 📂 Repository Contents
* `synent-task8-loan-prediction.ipynb`: Complete source code with documentation.
* `loan_train.csv`: The dataset used for training and testing.
* `README.md`: Project documentation.

### 🎥 Demonstration Video
https://drive.google.com/file/d/1MBUYhebJMMLvyKIx7rO7tHjU1bcGv5mi/view?usp=drive_link

---
**Author:** Revan Khanbabayev
**Task Number:** 8
**Level:** Advanced
**Organization:** Synent Technologies
