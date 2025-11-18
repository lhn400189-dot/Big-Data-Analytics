# 🛒 SmartCart: E-Commerce Recommender System & Pattern Mining

## 📌 Project Overview

This project simulates an e-commerce platform and builds a recommender system using two core techniques:
- **User-Based Collaborative Filtering** (via cosine similarity)
- **Association Rule Mining** (via the Apriori algorithm)

The system is designed to:
- Recommend relevant products to users based on historical behavior
- Discover common purchase patterns and bundles
- Visualize user behavior and system performance

---

## ⚙️ How to Run the Project

1. Open `SONE_471_ass2_NEW.ipynb` in **Google Colab**
2. Upload the following datasets to the path `/content/drive/MyDrive/data/` (or adjust the path in the code):
   - `ecommerce_user_data.csv`
   - `product_details.csv`
3. Run all cells from top to bottom to reproduce all outputs and visualizations.

---

## 📦 Dependencies

The following Python libraries are used (pre-installed in Colab):

- `pandas`  
- `numpy`  
- `scikit-learn`  
- `mlxtend`  
- `matplotlib`  
- `seaborn`  

To install manually:

```python
!pip install pandas numpy scikit-learn mlxtend matplotlib seaborn
```

---

## 📁 File Structure

The project consists of the following files:

- `SONE_471_ass2_NEW.ipynb`  
  Main Jupyter notebook containing all code, visualizations, and evaluations.

- `ecommerce_user_data.csv`  
  Dataset of user interactions with product ratings and timestamps.

- `product_details.csv`  
  Metadata for each product, including names and categories.

- `report.pdf`  
  Final report summarizing methodology, results, visuals, and discussion.

- `README.md`  
  This documentation file with setup instructions and project details.

---

## 📤 Outputs

- **Top-5 Product Recommendations**  
  For each user, the system recommends the top 5 products based on user-based collaborative filtering with cosine similarity.  
  > Example for user `U000`:  
  > `['P0051', 'P0064', 'P0008', 'P0058', 'P0077']`

- **User Similarity Heatmap**  
  A cosine similarity matrix is computed between all users (e.g., U000–U049). The heatmap visualizes how similar each user is to others based on their ratings across 100 products.

- **Evaluation Metrics**  
  - **Precision@5**: `0.0270`  
  - **Recall@5**: `0.0766`  
  - **MAP@5 (Mean Average Precision)**: `0.0417`  
  - **Coverage**: `0.7800` — 78% of the item catalog is covered in recommendations  
  - **Diversity**: `0.8177` — indicates a good spread of recommendations across different items

- **Transaction Matrix**  
  The ratings data is binarized into transaction format (True/False), where each row represents a user's purchases (1 for purchased, 0 otherwise), used for association rule mining.

- **Frequent Itemsets and Association Rules (Apriori)**  
  The system discovers meaningful item combinations using the Apriori algorithm. Rules include metrics such as support, confidence, and lift.  
  > Example rules:  
  > - (P0000) → (P0008): support = 0.06, confidence = 0.50, lift = 2.78  
  > - (P0092) → (P0001): support = 0.06, confidence = 1.00, lift = 5.56  
  > - (P0080) → (P0002): support = 0.06, confidence = 0.60, lift = 3.33  

- **Visualizations**  
  The notebook includes the following visual outputs:
  - **User Similarity Heatmap** – Visualizes user-user cosine similarity using `seaborn.heatmap()`
  - **Bar Chart of Frequent Itemsets** – Plots support values of frequent product combinations
  - **Association Rule Table** – Displays discovered rules with metrics (support, confidence, lift)

---

## 👩‍💻 Author

Haonan Li: 40187232
Wenyang Qiu: 26888879
SONE 471 – Big Data & Recommender Systems  
Winter 2025
