# Multi-Omics Breast Cancer Prediction

This project integrates **gene expression**, **DNA methylation**, and **miRNA** data from **TCGA-BRCA** to predict breast cancer subtypes (Basal-like, HER2-enriched, Luminal A, Luminal B) and stages. Individual omics are analyzed with **XGBoost**, **Random Forest**, and **Naive Bayes** classifiers, and predictions are combined using a **soft voting ensemble**.

---

## Data

- **Gene Expression:** 20,531 features  
- **DNA Methylation:** 27,578 features  
- **miRNA Expression:** 2,239 features  

---

## Results

- **XGBoost** achieved an accuracy of approximately **85%** for subtype prediction and **79%** for stage prediction.  
- **Random Forest** attained the highest subtype prediction accuracy of **88%**.  
- **Naive Bayes** achieved around **77%** accuracy for subtype prediction.  
- The robustness of the approach is highlighted by comparing single-omic predictions (74–78% accuracy) with the integrated multi-omics ensemble.
