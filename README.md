# Predicting Breast Cancer Treatment Response Using Gene Expression and Machine Learning

## Project Overview

This project explores how machine learning can be used to predict breast cancer treatment response using gene expression data.

The main goal is to investigate whether a small number of expression features can predict treatment response from a dataset containing thousands of features, while addressing the imbalance between patients who achieved pathological complete response (pCR) and those with residual disease (RD).

This project was developed for personal learning and focuses on:

- High-dimensional gene expression analysis
- Supervised machine learning
- Dimensionality reduction and feature selection
- Handling class imbalance
- Regularization and model evaluation
- Interpretation of selected expression features
- Feature selection stability

## Data Availability and Reproducibility

The dataset used in this project is publicly available through the NCBI Gene Expression Omnibus (GEO).

- **Dataset:** GSE25055
- **Platform:** GPL96 — Affymetrix Human Genome U133A Array
- **Data source:** [NCBI GEO — GSE25055](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25055)
- **Platform annotation:** [NCBI GEO — GPL96](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL96)

The original dataset is not included in this repository. To reproduce the analysis:

1. Download the Series Matrix File from GSE25055.
2. Extract the compressed file.
3. Rename the extracted file to `breast_cancer.tsv`.
4. Place the file in the working directory.
5. Install the required Python packages using `pip install -r requirements.txt`.
6. Run the notebook.

The original dataset was renamed for convenience without changing its contents.

Please follow the original data providers' usage requirements.

## Dataset

The dataset contains gene expression profiles from breast cancer patients who received neoadjuvant taxane-anthracycline chemotherapy.

Treatment response was divided into two groups:

- **Pathological complete response (pCR):** Patients with no remaining invasive cancer according to the study's pathological response criteria.
- **Residual disease (RD):** Patients with remaining disease after treatment.

| **Dataset characteristic** | **Value** |
| -------------------------- | --------- |
| Original samples | 310 |
| Expression probe sets | 22,283 |
| Residual disease (RD) | 249 |
| Pathological complete response (pCR) | 57 |
| Missing response labels | 4 |
| Samples included in analysis | 306 |
| Training samples | 244 |
| Testing samples | 62 |

After removing samples with missing treatment response labels, approximately 81.4% of the patients belonged to the RD group and 18.6% belonged to the pCR group.

The dataset has two main challenges:

- **High dimensionality:** There are far more expression features than patients.
- **Class imbalance:** There are significantly fewer pCR patients than RD patients.

## Methodology

### 1. Data Preprocessing

The gene expression data and patient metadata were extracted from the GEO Series Matrix File.

Samples with missing treatment response labels were removed. The expression matrix was transposed so that each row represents a patient and each column represents an expression probe set.

The dataset was divided into training and testing sets using a stratified 80/20 split to maintain a similar class distribution in both sets.

StandardScaler was used to standardize the expression features for modeling. The scaler was fitted only on the training data, or the training portion of each cross-validation fold, to prevent data leakage.

### 2. Principal Component Analysis (PCA)

Principal Component Analysis (PCA) was used to reduce the high-dimensional expression data into fewer dimensions for visualization.

The purpose was to explore whether patients in the RD and pCR groups showed different gene expression patterns.

PCA was used for exploratory analysis rather than as part of the final prediction model.

### 3. Baseline Logistic Regression

Logistic regression was first used as a baseline model with all 22,283 expression features.

The baseline model achieved a test accuracy of approximately 82.26%.

However, because most patients belonged to the RD group, overall accuracy alone was not enough to determine how well the model identified pCR patients.

Class-weighted logistic regression was then explored to give more importance to the minority class (pCR) during model training.

Additional evaluation metrics were used, including balanced accuracy, precision, recall, F1-score, and confusion matrices.

### 4. Feature Selection and Regularization

Since the dataset contains thousands of expression features but relatively few patients, feature selection was performed to reduce the number of features used by the model.

SelectKBest with the ANOVA F-test was used to rank expression features based on how well they distinguished the RD and pCR groups.

Different numbers of features were tested using five-fold stratified cross-validation.

Feature selection and standardization were included in the machine learning pipeline to prevent data leakage between training and validation folds.

L1-regularized logistic regression was also explored as an alternative method for reducing the number of features by shrinking some model coefficients to zero.

Among the tested values of k, selecting two expression features achieved the highest mean cross-validation balanced accuracy of approximately 69.27%.

The final model consisted of:

- SelectKBest with ANOVA F-test (k = 2)
- StandardScaler
- Class-weighted logistic regression

### 5. Final Model Evaluation

The final model was trained using all 244 training samples and evaluated on the 62 held-out test samples.

| **Evaluation metric** | **Result** |
| --------------------- | ---------- |
| Number of selected features | 2 |
| Mean CV balanced accuracy | 69.27% |
| Test accuracy | 74.19% |
| Test balanced accuracy | 77.67% |
| pCR recall | 83.33% |
| pCR precision | 41.67% |
| pCR F1-score | 0.5556 |
| ROC-AUC | 0.8633 |
| Average precision | 0.6597 |

**Confusion Matrix**

| **Actual / Predicted** | **RD** | **pCR** |
| ---------------------- | ------ | ------- |
| RD | 36 | 14 |
| pCR | 2 | 10 |

Although the final model had lower overall accuracy than the baseline model, it was better at identifying patients who achieved pCR.

The model correctly identified 10 out of 12 pCR patients. However, it also incorrectly classified 14 RD patients as pCR, showing a trade-off between recall and precision.

The ROC-AUC of 0.8633 suggests that the model was still able to distinguish between the two treatment response groups after reducing the number of expression features from 22,283 to just two.

The average precision of 0.6597 was also higher than the proportion of pCR patients in the test dataset (0.1935), which serves as a reference baseline.

### 6. Biological Annotation of Selected Expression Probes

The two selected expression probe sets were mapped to their corresponding gene symbols using the GPL96 platform annotation through GEOparse.

| **Expression probe set** | **Gene symbol** | **Gene title** |
| ------------------------ | --------------- | -------------- |
| 209644_x_at | CDKN2A | Cyclin-dependent kinase inhibitor 2A |
| 219051_x_at | METRN | Meteorin, glial cell differentiation regulator |

Boxplots were generated using the training dataset to compare expression levels between the RD and pCR groups.

The results showed that:

- Patients who achieved pCR generally had higher CDKN2A-associated expression.
- Patients who achieved pCR generally had lower METRN-associated expression.

CDKN2A is involved in cell cycle regulation, tumor suppression, and cellular senescence, while METRN is involved in cellular differentiation and signaling.

Further biological research is needed to understand whether and how these genes are related to breast cancer chemotherapy response.

### 7. Logistic Regression Coefficient Analysis

The coefficients of the final logistic regression model were examined to understand how the two selected expression features are related to treatment response.

| **Gene** | **Coefficient** | **Odds ratio** |
| -------- | --------------- | -------------- |
| CDKN2A | 0.5420 | 1.7194 |
| METRN | -0.7556 | 0.4697 |

Holding the other feature constant:

- A one-standard-deviation increase in CDKN2A-associated expression is associated with approximately 71.9% higher predicted odds of pCR.
- A one-standard-deviation increase in METRN-associated expression is associated with approximately 53.0% lower predicted odds of pCR.

These results are consistent with the expression patterns observed between the pCR and RD groups.

However, these coefficients only describe relationships learned by the model. They do not prove that either gene directly affects chemotherapy response.

### 8. Feature Selection Stability

To determine how consistently the same expression features were selected, SelectKBest was repeated across five stratified folds using only the training dataset.

In each iteration, four folds were used to select the two highest-ranking expression probes from all 22,283 features.

The selection frequency was calculated by dividing the number of times each probe was selected by the total number of iterations (five).

| **Gene** | **Selection count** | **Selection frequency** |
| -------- | ------------------- | ----------------------- |
| METRN | 3 | 60% |
| DEK | 2 | 40% |
| ZIC1 | 1 | 20% |
| CDKN2A | 1 | 20% |
| TMSB15A / TMSB15B | 1 | 20% |
| TFDP1 | 1 | 20% |
| CCND1 | 1 | 20% |

A total of seven different expression probes were selected across the five iterations.

METRN was the most frequently selected feature, appearing in three out of five iterations, while CDKN2A was selected only once.

Although CDKN2A and METRN were selected for the final model, they were never selected together during the stability analysis.

These results show that changing the training samples can affect which expression features are selected. This may be due to the large number of expression features, the small number of patients, and possible correlations between expression features.

Therefore, although the final model showed good predictive performance on the test dataset, the selected features may not be reliable across different datasets.

## Limitations and Future Work

### Limitations

- The dataset has a small number of patients compared to the large number of expression features.
- Only 12 patients in the test dataset achieved pCR, which may make the model performance estimates less reliable.
- The same expression probes were not consistently selected across the five iterations.
- Both selected probe sets have the `_x_at` suffix, meaning they may also detect RNA from other genes.
- Differences in gene expression do not necessarily mean that these genes directly affect chemotherapy response.
- The model has not been tested on an independent external dataset.

### Future Work

- Test the model on other breast cancer gene expression datasets.
- Perform more experiments to evaluate feature selection stability.
- Explore other feature selection and regularization methods.
- Combine clinical information with gene expression data.
- Review existing research on CDKN2A and METRN to better understand their potential roles in breast cancer treatment response.
- Explore biological pathways that may be related to chemotherapy response.

The selected expression features should be considered candidates for further investigation rather than clinically validated biomarkers.

## Conclusion

This project demonstrates how machine learning and statistical feature selection can be used to analyze high-dimensional breast cancer gene expression data and predict chemotherapy response.

The results show that using only two expression features can still provide useful predictive information while improving the identification of patients who achieved pCR.

However, the selected features were not consistent across different training subsets. This highlights the importance of evaluating not only how well a model predicts but also how reliably it selects features.

Further biological research and testing on independent datasets are needed to determine whether these findings are reliable and applicable to other patient populations.

## Tools and Libraries

- Python
- NumPy
- pandas
- scikit-learn
- Matplotlib
- Seaborn
- GEOparse
- Jupyter Notebook

## References

- [GSE25055 — NCBI Gene Expression Omnibus](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25055)
- [GPL96 — Affymetrix Human Genome U133A Array](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL96)
- [Original study — PMID: 21558518](https://pubmed.ncbi.nlm.nih.gov/21558518/)

## Acknowledgments

This project was independently developed for personal learning to improve my understanding of bioinformatics, gene expression analysis, high-dimensional statistics, and machine learning.

All credit for the original dataset and experimental research belongs to the original researchers and data providers.

The methods used in this project are based on established statistical learning and bioinformatics techniques. Similar analyses may exist in published research.

This project does not aim to establish new biological findings or clinically validated biomarkers. The results are exploratory and are intended for educational purposes.
