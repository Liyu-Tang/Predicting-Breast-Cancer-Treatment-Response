# Predicting-Breast-Cancer-Treatment-Response Using Gene Expression and Machine Learning

## Project Overview

This project investigates whether gene expression profiles can be used to predict breast cancer treatment response following neoadjuvant chemotherapy.

The objective is to evaluate whether a small subset of expression features can retain predictive information from a high-dimensional transcriptomic dataset while addressing class imbalance between patients who achieved pathological complete response (pCR) and patients with residual disease (RD).

This project focuses on:

- High-dimensional gene expression analysis
- Supervised machine learning
- Dimensionality reduction and feature selection
- Class imbalance handling
- Regularization and model optimization
- Biological interpretation of selected expression features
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
5. Install the required Python packages and run the notebook.

The original dataset was renamed for convenience without modifying its contents.

Users should comply with the original data providers' licensing and usage requirements.

## Dataset

The dataset consists of gene expression profiles from breast cancer patients receiving neoadjuvant taxane-anthracycline chemotherapy.

Treatment response was classified into two groups:

- **Pathological complete response (pCR):** Patients who achieved complete pathological response following treatment.
- **Residual disease (RD):** Patients with remaining disease following treatment.

| Dataset characteristic | Value |
|---|---:|
| Original samples | 310 |
| Expression probes | 22,283 |
| Residual disease (RD) | 249 |
| Pathological complete response (pCR) | 57 |
| Missing response labels | 4 |
| Samples included in analysis | 306 |
| Training samples | 244 |
| Testing samples | 62 |

After removing samples with missing treatment response labels, approximately 81.4% of the samples belonged to the RD group, while 18.6% belonged to the pCR group.

The dataset presents two major statistical challenges: high dimensionality and class imbalance.

## Methodology

### 1. Data Preprocessing

The expression matrix and sample metadata were extracted from the GEO Series Matrix File.

Samples with missing treatment response labels were removed, and the expression matrix was transposed so that each row represents a patient and each column represents an expression probe.

The dataset was divided into training and testing sets using a stratified 80/20 split to preserve the original class distribution.

Expression features were standardized using StandardScaler, with preprocessing fitted only on the training data to prevent data leakage.

### 2. Principal Component Analysis (PCA)

Principal Component Analysis was applied to investigate the structure of the high-dimensional expression dataset and visualize the distribution of patients according to their treatment response.

PCA was used as an exploratory dimensionality reduction method to examine whether the two response groups exhibit distinguishable expression patterns.

### 3. Baseline Logistic Regression

Logistic regression was implemented as a baseline classification model using all 22,283 expression features.

The baseline model achieved a test accuracy of approximately 82.26%.

However, due to the substantial class imbalance, overall accuracy alone was insufficient to evaluate the model's ability to identify patients achieving pCR.

Class-weighted logistic regression was subsequently investigated to address the imbalance between the two treatment response groups.

Balanced accuracy, precision, recall, F1-score, and confusion matrices were used to provide a more comprehensive evaluation of classification performance.

### 4. Feature Selection and Regularization

Given the high-dimensional nature of the dataset, supervised feature selection was performed using SelectKBest with the ANOVA F-test.

Different numbers of expression features were evaluated using five-fold stratified cross-validation.

Feature selection and standardization were incorporated into the machine learning pipeline to prevent information leakage between training and validation subsets.

L1-regularized logistic regression was also investigated as an alternative approach to sparse feature selection.

Among the evaluated configurations, selecting two expression probes using SelectKBest achieved the highest mean cross-validation balanced accuracy of approximately 69.27%.

The final model consisted of:

- SelectKBest with ANOVA F-test (k = 2)
- StandardScaler
- Class-weighted logistic regression

### 5. Final Model Evaluation

The final two-feature logistic regression model was evaluated on the held-out testing dataset.

| Evaluation metric | Result |
|---|---:|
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

| Actual / Predicted | RD | pCR |
|---|---:|---:|
| RD | 36 | 14 |
| pCR | 2 | 10 |

Although the final model achieved lower overall accuracy than the baseline model, it demonstrated improved minority-class detection.

The final model correctly identified 10 out of 12 patients who achieved pathological complete response.

The ROC-AUC of 0.8633 suggests that the model retains discriminatory information despite reducing the feature space from 22,283 expression probes to two.

The average precision of 0.6597 also exceeds the baseline positive-class proportion of approximately 0.1935 in the testing dataset.

### 6. Biological Annotation of Selected Expression Probes

The two selected expression probes were mapped to their corresponding gene symbols using the GPL96 platform annotation retrieved through GEOparse.

| Expression probe | Gene symbol | Gene title |
|---|---|---|
| 209644_x_at | CDKN2A | Cyclin-dependent kinase inhibitor 2A |
| 219051_x_at | METRN | Meteorin, glial cell differentiation regulator |

Expression distributions were compared between the RD and pCR groups using boxplots generated from the training dataset.

The results show that:

- Patients achieving pCR generally exhibit higher expression of the probe annotated to CDKN2A.
- Patients achieving pCR generally exhibit lower expression of the probe annotated to METRN.

CDKN2A is involved in cell cycle regulation, tumor suppression, and cellular senescence, whereas METRN is involved in cellular differentiation and signaling.

Further biological investigation is required to understand the relationship between these genes and breast cancer chemotherapy response.

### 7. Logistic Regression Coefficient Analysis

The coefficients of the final logistic regression model were examined to understand how the two selected expression features are related to treatment response.

| **Gene** | **Coefficient** | **Odds ratio** |
| -------- | --------------- | -------------- |
| CDKN2A   | 0.5420          | 1.7194         |
| METRN    | -0.7556         | 0.4697         |

Holding the other feature constant:

- A one-standard-deviation increase in CDKN2A-associated expression is associated with approximately 71.9% higher predicted odds of pCR.
- A one-standard-deviation increase in METRN-associated expression is associated with approximately 53.0% lower predicted odds of pCR.

These results are consistent with the expression patterns observed between the pCR and RD groups.

However, these coefficients only describe relationships learned by the model. They do not prove that either gene directly affects chemotherapy response.

### 8. Feature Selection Stability

To determine how consistently the same expression features were selected, SelectKBest was repeated across five stratified folds using only the training dataset.

In each iteration, four folds were used to select the two highest-ranking expression probes. The number of times each probe was selected was then recorded.

| **Gene**          | **Selection count** | **Selection frequency** |
| ----------------- | ------------------- | ----------------------- |
| METRN             | 3                   | 60%                     |
| DEK               | 2                   | 40%                     |
| ZIC1              | 1                   | 20%                     |
| CDKN2A            | 1                   | 20%                     |
| TMSB15A / TMSB15B | 1                   | 20%                     |
| TFDP1             | 1                   | 20%                     |
| CCND1             | 1                   | 20%                     |

A total of seven different expression probes were selected across the five iterations.

METRN was the most frequently selected feature, appearing in three out of five iterations, while CDKN2A was selected only once.

Although CDKN2A and METRN were selected for the final model, they were never selected together during the stability analysis.

These results show that changing the training samples can affect which expression features are selected. This may be due to the large number of expression features, the small number of patients, and possible correlations between gene expression features.

Therefore, although the final model showed good predictive performance, the selected features may not be reliable across different datasets.
## Discussion

This project investigates the application of statistical learning methods to high-dimensional gene expression data for breast cancer treatment response prediction.

The baseline logistic regression model achieved relatively high classification accuracy. However, due to the substantial class imbalance, the model demonstrated limited ability to identify patients achieving pathological complete response.

By applying supervised feature selection and class-weighted logistic regression, the final model reduced the original feature space from 22,283 expression probes to two while improving balanced accuracy and minority-class recall.

The final model achieved a balanced accuracy of 77.67%, a pCR recall of 83.33%, and a ROC-AUC of 0.8633 on the held-out testing dataset.

Biological annotation identified CDKN2A and METRN as the genes associated with the selected expression probes. Their expression distributions and logistic regression coefficients demonstrate opposite associations with treatment response.

However, the feature selection stability analysis indicates that the selected expression probes are sensitive to changes in the training dataset.

These findings highlight the distinction between predictive performance and feature selection consistency. A model may retain predictive information without consistently identifying the same underlying biological features.

## Limitations and Future Work

### Limitations

- The dataset has a small number of patients compared to the large number of gene expression features.
- Only 12 patients in the test dataset achieved pCR, which may make the model performance less reliable.
- The same expression probes were not consistently selected across the five folds.
- Both selected probes have the `_x_at` suffix, meaning they may also detect RNA from other genes.
- Differences in gene expression do not necessarily mean that these genes directly affect chemotherapy response.
- The model has not been tested on an independent dataset.

### Future Work

- Test the model on other breast cancer gene expression datasets.
- Perform more experiments to evaluate feature selection stability.
- Explore other feature selection and regularization methods.
- Combine clinical information with gene expression data to improve prediction.
- Review existing research on CDKN2A and METRN to better understand their potential roles in breast cancer treatment response.
- Explore biological pathways that may be related to chemotherapy response.

Overall, the selected expression features are interesting candidates for further investigation, but more research and validation are needed before they can be considered reliable biomarkers for predicting treatment response.

## Conclusion

This project demonstrates how machine learning and statistical feature selection can be used to analyze high-dimensional breast cancer gene expression data and predict chemotherapy response.

The results show that using only two expression features can still provide useful predictive information while improving the identification of patients who achieved pCR.

However, the selected features were not consistent across different training subsets. This highlights the importance of evaluating not only how well a model predicts but also how reliably it selects features.

Further biological research and testing on independent datasets are needed to determine whether these findings are reliable and applicable to other patient populations.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- GEOparse
- Jupyter Notebook / Google Colab

## References

- NCBI Gene Expression Omnibus: [GSE25055](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE25055)
- Affymetrix Human Genome U133A Array: [GPL96](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL96)
- Original dataset publication: [PubMed — PMID 21558518](https://pubmed.ncbi.nlm.nih.gov/21558518/)

## Acknowledgments

This project was independently developed for educational and portfolio purposes using publicly available gene expression data.

All credit for the original dataset and experimental research belongs to the original researchers and data providers.

The computational methods implemented in this project are based on established statistical learning and bioinformatics techniques. Similar analyses may exist in the published literature, and this project does not claim methodological or biological novelty.

This project does not aim to establish novel biological findings or clinically validated biomarkers. The results are exploratory, and further biological literature review and independent validation are required.
