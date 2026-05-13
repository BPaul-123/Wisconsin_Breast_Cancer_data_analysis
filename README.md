# Wisconsin Breast Cancer Analysis: Diagnostic Modeling & Clustering  
This repository contains a comprehensive end-to-end data science project focused on the **Wisconsin Breast Cancer (Diagnostic) Dataset**. The project integrates exploratory data analysis (EDA), advanced feature engineering, unsupervised clustering, and supervised machine learning to achieve high-precision tumor classification.  
## 📊 Performance Summary  
* **Best Model:** XGBoost  
* **Test ROC-AUC:** 0.997  
* **Overall Accuracy:** 96%  
* **Malignant Recall:** 0.93 (Clinically optimized)  
* **Clustering Stability:** ARI = 1.0 (K-Means)  
## 🛠️ Methodology  
## 1. Exploratory Data Analysis (EDA) & Preprocessing  
* **Data Cleaning:** Handled missing values via **Median Imputation** (fit on training data only) and removed redundant ID and "Unnamed" columns.  
* **Distribution Analysis:** Used KDE plots and Histograms to identify feature separability, noting that malignant tumors exhibit significantly higher radius, perimeter, and concavity values.  
* **Outlier Handling:** Analyzed outliers via the IQR method, retaining them as biologically significant indicators of extreme tumor growth rather than measurement errors.  
## 2. Feature Engineering & Selection  
* **Engineered Ratios:** Developed new features such as radius_growth_ratio and concavity_amplification to capture the morphological evolution of tumors.  
* **Triangulated Selection Strategy:**  
    1. **Correlation Filtering:** Eliminated features with $|r| > 0.9$ to reduce multicollinearity.  
    2. **ANOVA F-Test:** Selected the top 12 features with the highest statistical variance between classes.  
    3. **L1 Regularization (Lasso):** Used an embedded method to refine the final feature set for the supervised models.  
## 3. Unsupervised Learning  
* **Dimensionality Reduction:** Employed **PCA** (Principal Component Analysis), where PC1 explains ~51% of total variance, primarily driven by boundary irregularity.  
* **K-Means Clustering:** Mathematically validated **$k=2$** as the optimal cluster count using Silhouette, Davies-Bouldin, and Calinski-Harabasz metrics.  
* **Manifold Learning:** Used **t-SNE** to visualize the clusters, confirming that the natural grouping of the data aligns perfectly with the clinical diagnostic labels.  
## 4. Supervised Classification  
* **Model Benchmarking:** Evaluated Logistic Regression, SVM, Random Forest, and XGBoost.  
* **Optimization:** Conducted RandomizedSearchCV for hyperparameter tuning.  
* **Calibration:** Validated model reliability with a **Brier Score of 0.027** and Calibration Curves, ensuring predicted probabilities are clinically trustworthy.  
# Wisconsin Breast Cancer Analysis: Diagnostic Modeling & Clustering  
This repository contains a comprehensive end-to-end data science project focused on the **Wisconsin Breast Cancer (Diagnostic) Dataset**. The project integrates exploratory data analysis (EDA), advanced feature engineering, unsupervised clustering, and supervised machine learning to achieve high-precision tumor classification.  
## 📊 Performance Summary  
* **Best Model:** XGBoost  
* **Test ROC-AUC:** 0.997  
* **Overall Accuracy:** 96%  
* **Malignant Recall:** 0.93 (Clinically optimized)  
* **Clustering Stability:** ARI = 1.0 (K-Means)  
## 🛠️ Methodology  
## 1. Exploratory Data Analysis (EDA) & Preprocessing  
* **Data Cleaning:** Handled missing values via **Median Imputation** (fit on training data only) and removed redundant ID and "Unnamed" columns.  
* **Distribution Analysis:** Used KDE plots and Histograms to identify feature separability, noting that malignant tumors exhibit significantly higher radius, perimeter, and concavity values.  
* **Outlier Handling:** Analyzed outliers via the IQR method, retaining them as biologically significant indicators of extreme tumor growth rather than measurement errors.  
## 2. Feature Engineering & Selection  
* **Engineered Ratios:** Developed new features such as radius_growth_ratio and concavity_amplification to capture the morphological evolution of tumors.  
* **Triangulated Selection Strategy:**  
    1. **Correlation Filtering:** Eliminated features with $|r| > 0.9$ to reduce multicollinearity.  
    2. **ANOVA F-Test:** Selected the top 12 features with the highest statistical variance between classes.  
    3. **L1 Regularization (Lasso):** Used an embedded method to refine the final feature set for the supervised models.  
## 3. Unsupervised Learning  
* **Dimensionality Reduction:** Employed **PCA** (Principal Component Analysis), where PC1 explains ~51% of total variance, primarily driven by boundary irregularity.  
* **K-Means Clustering:** Mathematically validated **$k=2$** as the optimal cluster count using Silhouette, Davies-Bouldin, and Calinski-Harabasz metrics.  
* **Manifold Learning:** Used **t-SNE** to visualize the clusters, confirming that the natural grouping of the data aligns perfectly with the clinical diagnostic labels.  
## 4. Supervised Classification  
* **Model Benchmarking:** Evaluated Logistic Regression, SVM, Random Forest, and XGBoost.  
* **Optimization:** Conducted RandomizedSearchCV for hyperparameter tuning.  
* **Calibration:** Validated model reliability with a **Brier Score of 0.027** and Calibration Curves, ensuring predicted probabilities are clinically trustworthy.  
