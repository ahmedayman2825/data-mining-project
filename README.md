# 🛒 Grocery Analytics Dashboard


<p align="center">
  <b>Interactive Data Mining Dashboard built with R Shiny</b>
</p>

<p align="center">
  📊 Data Visualization • 🔗 Apriori Association Rules • 🎯 K-Means Clustering
</p>

---

## 🎓 About The Project

The **Grocery Analytics Dashboard** is an interactive R Shiny application developed as part of a **Data Mining course project**.

The dashboard transforms raw grocery transaction data into meaningful business insights through visualization and machine learning techniques. It allows users to upload a grocery dataset, explore customer behavior, discover purchasing patterns, and segment customers based on spending habits.

### 🚀 Main Objectives

* Analyze grocery transaction data
* Visualize customer behavior
* Compare spending patterns
* Discover product associations
* Segment customers using clustering algorithms
* Create an interactive analytical dashboard

---

## ✨ Features

### 💳 Payment Analysis

Compare Cash and Credit transactions using an interactive Pie Chart.

### 📊 Age Distribution

Visualize customer age groups and spending patterns through a Histogram.

### 🏙️ City Spending Analysis

Compare total spending across different cities.

### 📦 Spending Distribution

Analyze spending distribution and identify potential outliers using a Box Plot.

### 🔗 Apriori Association Rules

Discover relationships between frequently purchased products.

Users can configure:

* Minimum Support
* Minimum Confidence

to generate custom association rules.

### 🎯 Customer Segmentation

Apply K-Means Clustering to segment customers according to:

* Age
* Total Spending

The number of clusters can be adjusted directly from the dashboard.

---

# 📸 Dashboard Preview

## 💳 Payment Analysis

Visual comparison between Cash and Credit transactions.

<img width="575" height="374" alt="image" src="https://github.com/user-attachments/assets/c03d19cd-e464-4f41-bfb3-1e356c0cb7d9" />


---

## 📊 Customer Age Distribution

Histogram showing customer ages and spending behavior.

<img width="582" height="378" alt="image" src="https://github.com/user-attachments/assets/89619596-a54f-4b5f-abd6-65bdc5198e13" />


---

## 🏙️ City Spending Analysis

Comparison of total spending across multiple cities.

<img width="567" height="405" alt="image" src="https://github.com/user-attachments/assets/1b5c13f6-7d20-4af3-9c1f-56163160e891" />


---

## 📦 Spending Distribution

Box plot illustrating spending distribution and potential outliers.

<img width="572" height="412" alt="image" src="https://github.com/user-attachments/assets/a18cfaf7-7eff-4267-9ace-764f2ae32f12" />

---

## 🎯 Customer Segmentation (K-Means)

Customer clustering based on age and total spending.

<img width="860" height="383" alt="image" src="https://github.com/user-attachments/assets/ab515eaa-ecff-48a6-9d42-2990d1f53615" />

---


## 📊 Dataset Information

The dashboard analyzes grocery transaction records containing:

| Column      | Description               |
| ----------- | ------------------------- |
| items       | Purchased items           |
| count       | Number of purchased items |
| total       | Total purchase amount     |
| rnd         | Customer ID               |
| customer    | Customer name             |
| age         | Customer age              |
| city        | Customer city             |
| paymentType | Cash or Credit            |

---

## 🛠️ Technologies Used

| Technology       | Purpose                   |
| ---------------- | ------------------------- |
| R                | Core Programming Language |
| Shiny            | Interactive Dashboard     |
| dplyr            | Data Manipulation         |
| arules           | Association Rule Mining   |
| K-Means          | Customer Segmentation     |
| Data Mining      | Pattern Discovery         |
| Machine Learning | Customer Analysis         |

---

## 🚀 Installation

### Install Dependencies

```r
install.packages("shiny")
install.packages("arules")
install.packages("dplyr")
```

### Run the Application

```r
shiny::runApp()
```

---

## 📁 Repository Structure

```text
grocery-analytics-dashboard-r/
│
├── app.R
├── grocery_dataset.csv
└── README.md
```

---

## 📚 Learning Outcomes

This project demonstrates practical experience in:

* Exploratory Data Analysis (EDA)
* Data Cleaning & Preprocessing
* Data Visualization
* Association Rule Mining
* Customer Segmentation
* Unsupervised Machine Learning
* Dashboard Development using R Shiny

---

## 👥 Team Members
**Ahmed Ayman**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eng-ahmed-ayman/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ahmedayman2825)

**Ahmed Tawfik**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ah-mo-tawfik/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/tAwFiK2005)

**Ashraf Khamis**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashraf-k-eesa-b8b8802b4)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ashrafeesa)

**Ahmed Abdelwahab**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-abdalwahab/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ahmedabdalwahab)

**Ahmed Emad**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-zamel-a29490304/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedZamel09)

---

## 🎓 Academic Project

This repository contains a university Data Mining project focused on applying visualization, association rule mining, and clustering techniques to real-world grocery transaction data.

If you found this project interesting, consider giving it a ⭐.
