# 📞 Clean Call Dataset - Data Cleaning Project

<p align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-green?style=for-the-badge&logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

</p>

---

## 📖 Project Overview

The **Clean Call Dataset** project focuses on cleaning and preprocessing a real-world customer call dataset using **Python** and **Pandas**.

Raw datasets often contain duplicate records, inconsistent formatting, missing values, and invalid entries. This project demonstrates how to transform messy data into a clean, structured, and analysis-ready dataset using various data cleaning techniques.

---

# 🎯 Project Objectives

✔ Remove duplicate records

✔ Clean customer names

✔ Standardize phone numbers

✔ Handle missing values

✔ Remove unnecessary columns

✔ Convert categorical values into a standard format

✔ Prepare the dataset for Data Analysis

---

# 📂 Dataset Information

**Dataset Name**

📄 Customer Call List.xlsx

The dataset contains customer information including:

- 👤 First Name
- 👤 Last Name
- 📞 Phone Number
- 💳 Paying Customer
- 🚫 Do Not Contact
- 🏠 Address
- 📍 Customer Details

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|----------|
| 🐍 Python | Programming Language |
| 🐼 Pandas | Data Cleaning |
| 📊 Matplotlib | Visualization |
| 📈 Seaborn | Data Visualization |
| 📓 Jupyter Notebook | Development Environment |

---

# ⚙ Data Cleaning Workflow

```text
Raw Dataset
     │
     ▼
Remove Duplicates
     │
     ▼
Clean Last Names
     │
     ▼
Standardize Phone Numbers
     │
     ▼
Handle Missing Values
     │
     ▼
Replace Invalid Entries
     │
     ▼
Drop Unnecessary Columns
     │
     ▼
Clean Dataset Ready for Analysis
```

---

# 🔍 Data Cleaning Steps

## ✅ Step 1 – Import Libraries

- Pandas
- Matplotlib
- Seaborn

---

## ✅ Step 2 – Load Dataset

Read the Excel dataset into a Pandas DataFrame.

---

## ✅ Step 3 – Remove Duplicate Records

Duplicate customer records are identified and removed.

---

## ✅ Step 4 – Clean Last Names

Special characters such as

- /
- .
- _
- |

are removed from customer names.

---

## ✅ Step 5 – Format Phone Numbers

Phone numbers are:

- Converted to string
- Cleaned by removing symbols
- Standardized into

```
123-456-7890
```

---

## ✅ Step 6 – Handle Missing Values

Invalid values such as

- N/a
- NaN
- --
- Empty Spaces

are cleaned or replaced appropriately.

---

## ✅ Step 7 – Remove Unnecessary Columns

Unused columns are dropped to improve data quality.

---

## ✅ Step 8 – Standardize Values

| Original | Updated |
|----------|---------|
| Yes | Y |
| No | N |
| N/a | Empty |

---

# 📊 Before Cleaning

❌ Duplicate Records

❌ Incorrect Phone Numbers

❌ Missing Values

❌ Unwanted Symbols

❌ Inconsistent Formatting

---

# ✅ After Cleaning

✔ Clean Dataset

✔ Standard Phone Numbers

✔ Consistent Data

✔ Ready for Analysis

✔ Improved Data Quality

---

# 🚀 How to Run

## Clone Repository

```bash
git clone https://github.com/VishalPawar214/Customer-Call-Dataset-Cleaning-
```

---

## Install Required Libraries

```bash
pip install pandas matplotlib seaborn openpyxl
```

---

## Run Notebook

```bash
jupyter notebook Clean_Call_Dataset.ipynb
```

---

# 📁 Project Structure

```
Clean_Call_Dataset/
│
├── Customer Call List.xlsx
├── Clean_Call_Dataset.ipynb
├── README.md
└── Output Dataset
```

---

# 📚 Learning Outcomes

By completing this project, you will learn:

- Data Cleaning using Pandas
- Handling Missing Values
- Removing Duplicate Records
- String Manipulation
- Data Formatting
- Data Preprocessing
- Preparing Data for Analysis

---

# 🌟 Future Improvements

- 📊 Create Interactive Dashboard
- 📈 Perform Exploratory Data Analysis (EDA)
- 🤖 Automate Cleaning Process
- 📉 Add Data Visualization
- 💾 Export Clean Dataset Automatically

---

# 👨‍💻 Author

### Vishal Pawar

**Python Developer | Data Analytics Enthusiast**

📞 Mobile No: 9373660127

📧 Email: pawars6986@gmail.com

🌐 GitHub: https://github.com/VishalPawar214/

---

# ⭐ Support

If you found this project helpful,

⭐ **Star this Repository**

🍴 **Fork it**

💡 **Share it with others**

---

<h3 align="center">🚀 Happy Coding! 🚀</h3>
