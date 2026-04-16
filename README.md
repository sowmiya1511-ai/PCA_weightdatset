# 📊 Body Measurement Analysis using PCA

This project performs **Principal Component Analysis (PCA)** on a body measurement dataset to reduce dimensionality and uncover underlying patterns in the data.

---

## 📌 Project Overview

The objective of this project is to:

* Standardize body measurement data
* Apply PCA for dimensionality reduction
* Visualize data in lower dimensions
* Analyze variance explained by principal components

---

## 📂 Dataset Information

The dataset contains physical body measurements such as:

* `height_cm`
* `weight_kg`
* `arm_length_cm`
* `leg_length_cm`
* `chest_cm`
* `waist_cm`

---

## 🧹 Data Preprocessing

* Loaded dataset using **Pandas**
* Applied **StandardScaler** to normalize the data

  * Ensures all features contribute equally to PCA
* Converted scaled data back into a DataFrame for inspection

---

## ⚙️ PCA Implementation

* Applied PCA with:

  * `n_components = 2`
* Transformed dataset into:

  * **Principal Component 1 (PC1)**
  * **Principal Component 2 (PC2)**

---

## 📊 Visualization

### 1️⃣ PCA Scatter Plot

* Visualized data in 2D using:

  * PC1 (X-axis)
  * PC2 (Y-axis)

👉 Insight: Shows clustering patterns and spread of body measurements in reduced dimensions.

---

### 2️⃣ Explained Variance

* **Explained Variance Ratio:**

  * PC1 → 71.51%
  * PC2 → 10.52%

* **Cumulative Explained Variance:**

  * First 2 components explain **~82% of total variance**

👉 Insight: Most of the information is captured by the first principal component.

---

### 3️⃣ Cumulative Variance Plot

* Shows how variance increases with number of components
* Helps decide optimal number of components

---

## 📈 Key Insights

* 📌 First principal component dominates the dataset
* 📌 Dimensionality can be reduced significantly with minimal information loss
* 📌 Strong correlation exists among body measurements

---

## 🛠️ Tech Stack

* Python 🐍
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

## ▶️ How to Run

1. Clone the repository:

```bash id="c1a2b3"
git clone https://github.com/your-username/body-measurement-pca.git
cd body-measurement-pca
```

2. Install dependencies:

```bash id="d4e5f6"
pip install pandas numpy matplotlib scikit-learn
```

3. Run the notebook:

```bash id="g7h8i9"
jupyter notebook
```

---

## 📌 Future Improvements

* Apply clustering (K-Means) on PCA output
* Try more components and compare results
* Visualize feature contributions (loadings)
* Use 3D PCA visualization

---

