SCT_ML_02 - Customer Segmentation using K-Means Clustering
📌 Project Overview

This project was completed as Task 02 of my Machine Learning Internship at SkillCraft Technology.
The objective of this project is to segment customers of a retail store into different groups based on their purchasing behavior using the K-Means Clustering algorithm.
Customers are grouped according to:
- Annual Income (k$)
- Spending Score (1-100)

🎯 Objective
To identify different customer segments that can help businesses understand customer behavior and create targeted marketing strategies.

🛠️ Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn

📂 Dataset
Dataset Used: `Mall_Customers.csv`
Features available:
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

📊 Steps Performed
1. Data Loading
- Imported the dataset using Pandas.
2. Data Exploration
- Displayed dataset information.
- Checked shape and missing values.
3. Data Visualization
- Age Distribution Histogram
- Annual Income vs Spending Score Scatter Plot
4. Feature Selection
Selected:
- Annual Income (k$)
- Spending Score (1-100)
5. Elbow Method
Used WCSS (Within Cluster Sum of Squares) to determine the optimal number of clusters.
6. K-Means Clustering
Applied K-Means with:
python
n_clusters = 5
7. Cluster Visualization

Visualized:
- Customer clusters
- Cluster centroids
8. Cluster Summary
Calculated average:
- Annual Income
- Spending Score
for each cluster.
📈 Output
The algorithm successfully segmented customers into 5 groups, helping identify:
- High Income - High Spending customers
- High Income - Low Spending customers
- Low Income - High Spending customers
- Low Income - Low Spending customers
- Average customers

📚 Skills Learned
- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Selection
- K-Means Clustering
- Elbow Method
- Customer Segmentation
- Cluster Analysis

🚀 Internship Details
Internship: Machine Learning Internship
Organization: SkillCraft Technology
Task: Task 02 - Customer Segmentation using K-Means Clustering

👨‍💻 Author
Hrushikesh Sonar
