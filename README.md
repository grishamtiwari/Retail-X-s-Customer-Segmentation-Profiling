# Retail X: Customer Segmentation & Predictive Profiling

This repository contains the data analytics and strategic marketing project for the course **Marketing Analytics** at the **University of Europe for Applied Sciences, Dubai**.

## Project Overview
This project classifies Retail X's customer base (**2,000 observations**) into distinct, meaningful segments using un-supervised machine learning, followed by a supervised classification framework to predict segment membership for new customers based on their initial demographic data.

The insights from this project enable Retail X to pivot away from broad, generic promotions and instead execute highly targeted marketing campaigns tailored to specific consumer personas.

### Group Members
* **Grisham Tiwari**
* **Raza Ahmed**
* **Mohammed Shaveez Ahamed**

**Module Name:** Marketing Analytics  
**Program Instructor:** Professor Dr. Eman Abukhousa  
**Date:** December 2, 2025

---

## Data Panel & Transformation
The dataset consists of transactional logs, purchase behaviors, and customer demographic attributes (`RetailX_KM.xlsx`). To prepare the data for distance-based machine learning models, the following pipeline was executed:

1. **Log Transformation ($log(1+x)$):** Applied to highly skewed features (`return_rate`, `avg_order_size`, `avg_mktg_cnt`, `avg_order_freq`, `per_sale`, and `tenure`) to handle power-law distributions and mitigate outlier distortion.
2. **Feature Standardization (`StandardScaler`):** Standardized features to a mean of 0 and variance of 1 to ensure features with larger magnitudes (e.g., Annual Income) did not disproportionately dominate the Euclidean distance calculations in K-Means.

---

## Segmentation Analysis (Unsupervised Learning)
* **Algorithm:** K-Means Clustering (initialized via `k-means++`).
* **Cluster Selection:** Evaluated via the **Elbow Method** (Inertia minimization) and **Silhouette Score Analysis**. $K=4$ was selected as the optimal structure providing distinct segment separation and high managerial utility.

### Customer Personas Identified
* **Cluster 0: Budget Transients (Red)** – Non-homeowners with high price sensitivity and moderate category variety.
* **Cluster 1: Premium Enthusiasts (Blue)** – High-income homeowners who buy across multiple categories with low discount sensitivity.
* **Cluster 2: Focused Buyers (Green)** – Homeowners with low category variety and low discount sensitivity, purchasing specific routine necessities.
* **Cluster 3: Wealthy Deal-Hunters (Purple)** – High-income earners who demonstrate high sensitivity to promotions and seasonal discounts.

---

## Supervised Predictive Profiling
To predict cluster membership for incoming new customers using only demographic data, a **Decision Tree Classifier** was trained.

* **Model Settings:** Restricted to a maximum depth of 3 levels to maintain strong interpretability and provide clean business logic rules.
* **Model Performance:** Achieved an **Accuracy of 62.0%** on the validation split. 
* **Core Decision Logic Factors:** The root split identified **Home Ownership (`own_home`)** as the strongest demographic filter, followed by **Tenure (`tenure`)**. Non-homeowners were immediately classified as Budget Transients, whereas long-tenure homeowners routed into high-value premium clusters.

---

## Strategic Recommendations
* **Budget Transients:** Target with entry-level loss leaders and first-purchase discount coupons to increase acquisition conversion.
* **Luxury Occasionalists:** Focus on high-end retention, exclusive event invitations, and new arrivals, avoiding generic discount promotions.
* **Engaged Enthusiasts:** Deploy strategic cross-sell bundles and reward category expansion to maximize their basket value.
* **Wealthy Deal-Hunters:** Target with aggressive "End-of-Season" or inventory liquidation clearance sales to move high-ticket premium inventory.

---

## Technical Stack
* **Language:** Python 3.x
* **Core Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`
