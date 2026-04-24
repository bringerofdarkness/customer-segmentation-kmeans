# 🧠 Customer Segmentation using K-Means Clustering

## 📌 Overview

Customer segmentation is a fundamental problem in marketing analytics.
In this project, we apply **K-Means clustering** to group customers based on their purchasing behavior, enabling targeted business strategies.

---

## 🎯 Objective

To identify distinct customer segments using:

* **Annual Income**
* **Spending Score**

and translate them into actionable business insights.

---

## 📂 Dataset

* **Name:** Mall Customers Dataset
* **Source:** Kaggle
* **Records:** 200 customers

### Features Used:

* `Annual Income (k$)`
* `Spending Score (1-100)`

> Note: `CustomerID` was excluded as it is a non-informative identifier.

---

## ⚙️ Methodology

### 1. Data Understanding

* Inspected dataset structure and data types
* Verified no missing values

### 2. Feature Selection

* Selected meaningful numerical features:

  * Income
  * Spending Score

### 3. Feature Scaling

* Applied **StandardScaler**
* Ensures equal contribution of features in distance calculations

### 4. Optimal Cluster Selection

* Used **Elbow Method**
* Identified optimal **K = 5**

### 5. Model Training

* Applied **K-Means clustering**
* Assigned cluster labels to each customer

---

## 📊 Visualization

### Elbow Method
![Elbow Method](images/elbow_method.png)

### Customer Segments
![Clusters](images/clusters.png)



### Customer Distribution

* Scatter plot used to observe natural groupings

### Clustered Output

* Data points grouped into 5 clusters
* Centroids marked for each cluster

---

## 🔍 Results & Interpretation

| Cluster | Description                | Business Insight                          |
| ------- | -------------------------- | ----------------------------------------- |
| 1       | High Income, High Spending | 💰 Target customers (high value)          |
| 3       | High Income, Low Spending  | 🤔 Potential customers (conversion focus) |
| 2       | Low Income, High Spending  | ⚠️ Impulsive segment                      |
| 4       | Low Income, Low Spending   | 🧍 Low priority                           |
| 0       | Medium Income & Spending   | 🙂 Average customers                      |

---

## 🧠 Key Learnings

* Importance of **feature scaling in distance-based algorithms**
* How to determine optimal clusters using **Elbow Method**
* Translating ML output into **business decisions**
* Understanding limitations of visual intuition vs mathematical validation

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

## 🚀 Future Improvements

* Include **Age** and **Gender** (with proper encoding)
* Apply **PCA for dimensionality reduction**
* Compare with other clustering algorithms (DBSCAN, Hierarchical)

---

## 📎 Project Structure

```
Customer-Segmentation-KMeans/
│
├── data/
│   └── Mall_Customers.csv
│
├── notebooks/
│   └── customer_segmentation_kmeans.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📌 Conclusion

This project demonstrates how unsupervised learning can uncover hidden patterns in customer behavior and support data-driven decision making.

---
