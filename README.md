# 🛍️ Mall Customer Segmentation

This project applies **K-Means Clustering** to segment mall customers based on their **Annual Income** and **Spending Score**. The goal is to identify distinct customer groups to help businesses target their marketing strategies more effectively.

The dataset used is the popular [Mall Customer Segmentation Data](https://www.kaggle.com/datasets/simtoor/mall-customers), containing customer demographics and behavior data.

---

## 📊 Features Used

The clustering model was trained on the following features:

- **Annual Income (k$)**
- **Spending Score (1–100)**

---

## 🧪 Model & Methods

- **K-Means Clustering** (`sklearn.cluster.KMeans`)
- **Elbow Method** to determine optimal number of clusters
- Visualizations using `matplotlib` and `seaborn`

---

## 🚀 How to Use

1. **Clone or download this repository**.
2. **Open the notebook in Google Colab or your local environment**.
3. **Upload the dataset** 
   - Download the dataset file `Mall_Customers.csv` (attached in this repo).
   - In Colab, upload it.
4. Run the notebook to see the Elbow curve, cluster the data, and visualize the segments.

---

## 📁 Dataset

The dataset file `Mall_Customers.csv` is included in this repository.

If you want to download it directly from Kaggle:  
[Mall Customer Segmentation Data](https://www.kaggle.com/datasets/simtoor/mall-customers)

The dataset typically includes the following columns:

- `CustomerID`
- `Gender`
- `Age`
- `Annual Income (k$)`
- `Spending Score (1–100)`


---

## 🧠 Motivation

Clustering customers based on their behavior helps businesses:

- Identify high-value customer groups
- Design personalized marketing campaigns
- Improve customer satisfaction and retention

---

## 📌 Requirements

- Python 3.x
- pandas
- numpy
- scikit-learn
- seaborn
- matplotlib
- Google Colab (recommended)
---

## 📜 License

This project is for educational and research purposes only. Dataset license details can be found at the source.

---

## 👤 Author

Muhammad Saad  
GitHub: [@muhammadsaad021](https://github.com/muhammadsaad021)
