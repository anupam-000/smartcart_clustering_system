# 🛒 SmartCart – Customer Segmentation System

SmartCart is an **Unsupervised Machine Learning project** that groups customers into different segments based on their demographics, income, and purchasing behaviour.

## 📌 Overview

The project demonstrates a complete Unsupervised Machine Learning workflow, from data preprocessing and EDA to dimensionality reduction, clustering, and customer analysis.

### 🔄 Workflow

**Data → Preprocessing → EDA → Feature Engineering → Encoding → Scaling → PCA → Clustering → Evaluation → Cluster Analysis**

## 📊 Dataset

The dataset contains customer information such as:

- Income & Age
- Education & Marital Status
- Customer Registration Date
- Number of Children
- Spending on Wines, Fruits, Meat, Fish, Sweets & Gold Products
- Purchase Recency & Marketing Response

## 🔧 Preprocessing & EDA

- Handled missing Income values using **Median Imputation**.
- Created features such as Age, Customer Tenure, Total Spending, and Total Children.
- Grouped Education and Marital Status categories.
- Removed unnecessary columns and outliers.
- Analyzed feature relationships using Pair Plots and Correlation Heatmap.

## ⚙️ Feature Engineering & Dimensionality Reduction

- Applied **One-Hot Encoding** to categorical features.
- Used **StandardScaler** for feature scaling.
- Applied **PCA (Principal Component Analysis)** with 3 components.
- Visualized reduced dimensions using a 3D scatter plot.

## 🤖 Clustering Algorithms

- **K-Means Clustering**
- **Agglomerative Clustering**

## 📈 Cluster Evaluation & Analysis

- Used **Elbow Method (WCSS)** with KneeLocator to estimate the optimal number of clusters.
- Used **Silhouette Score** to evaluate K-Means clustering quality.
- Generated 4 customer clusters using both algorithms.
- Visualized customer distribution and Income vs. Total Spending patterns using Agglomerative Clustering.
- Analyzed cluster characteristics using group-wise mean.

## 🛠️ Tech Stack

**Python • Pandas • NumPy • Scikit-learn • Matplotlib • Seaborn • PCA • K-Means • Agglomerative Clustering • Kneed**

## 🚀 How to Run

```bash
git clone https://github.com/anupam-000/smartcart_clustering_system
cd SmartCart-Customer-Segmentation

pip install pandas numpy matplotlib seaborn scikit-learn kneed

jupyter notebook
```

Open the project notebook and run the cells.

## 👨‍💻 Author

**Anupam Gupta**

GitHub: `anupam-000`
