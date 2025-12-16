# 🧠 Customer Segmentation using K-Means Clustering

## 📌 Project Overview
This project focuses on **customer segmentation** using **K-Means clustering**, an unsupervised machine learning algorithm.  
The goal is to group customers into meaningful segments based on their demographic and behavioral features, which helps businesses understand customer patterns and design targeted marketing strategies.

---

## 🎯 Objectives
- Perform customer segmentation using **unsupervised learning**
- Identify distinct customer groups based on similarity
- Visualize clusters using **2D and 3D scatter plots**
- Generate a **submission-ready output** with customer IDs and predicted segments

---

## 📂 Dataset Description
The dataset contains customer demographic and behavioral attributes.

### Key Columns:
- `ID` → Unique customer identifier (not used for training)
- `Age` → Age of the customer
- `Spending_Score` → Customer spending behavior
- `Work_Experience` → Years of work experience
- `Gender`, `Ever_Married`, `Graduated`, `Profession` → Categorical features
- `Segmentation` → Provided only for evaluation / submission

📌 **Note:**  
`ID` and `Segmentation` are **excluded from K-Means training**.

---

## 🛠️ Technologies & Libraries Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 🔍 Methodology

### 1️⃣ Data Preprocessing
- Dropped non-informative columns (`ID`, `Segmentation`)
- Encoded categorical variables using `LabelEncoder`
- Scaled numerical features using `StandardScaler`

### 2️⃣ Model Selection
- Used **K-Means Clustering**
- Optimal number of clusters chosen as **K = 4**
- Trained model on scaled feature set

### 3️⃣ Model Training
```python
kmeans = KMeans(n_clusters=4, random_state=42)
clusters = kmeans.fit_predict(X_scaled)
