# Racial Bias Audit of COMPAS Recidivism Dataset

## Project Overview

This project performs a racial bias audit on the COMPAS (Correctional Offender Management Profiling for Alternative Sanctions) recidivism dataset. The goal is to analyze racial bias in risk scores using Python and IBM's AI Fairness 360 (AIF360) toolkit, generate visualizations to highlight disparities, and compile a detailed report summarizing findings, implications, and remediation strategies.

## Dataset

The COMPAS recidivism dataset was sourced from ProPublica: `https://raw.githubusercontent.com/propublica/compas-analysis/master/compas-scores-two-years.csv`.

## Methodology

1.  **Data Loading and Preprocessing**: The dataset was loaded and preprocessed to filter relevant entries and select features pertinent to recidivism prediction. Categorical features were one-hot encoded, and the 'race' attribute was label-encoded to enable numerical processing, focusing on 'Caucasian' and 'African-American' groups for bias analysis.
2.  **AIF360 Configuration**: The preprocessed data was initialized as an AIF360 `BinaryLabelDataset`, defining 'Caucasian' as the privileged group and 'African-American' as the unprivileged group. Recidivism (1) was set as the unfavorable label and no recidivism (0) as the favorable label.
3.  **Bias Metric Analysis**: Key fairness metrics were calculated using AIF360, including Disparate Impact (DI), Statistical Parity Difference (SPD), and False Positive Rates (FPR) for both groups, as well as their difference (FPRD).
4.  **Visualization**: A bar chart was generated to visually represent the disparity in False Positive Rates between the privileged and unprivileged racial groups.
5.  **Audit Report Generation**: A detailed report was composed, summarizing the audit's findings, discussing their implications, and proposing remediation strategies.

## Key Findings

*   **Disparate Impact (DI)**: Calculated at **0.8142**. While slightly above the common threshold of 0.8, this indicates a slight disparity where 'African-American' individuals are marginally less likely to receive a favorable outcome (no recidivism prediction) compared to 'Caucasian' individuals.
*   **Statistical Parity Difference (SPD)**: **-0.1241**. This negative value confirms that the 'African-American' group experiences a lower rate of favorable outcomes relative to the 'Caucasian' group.
*   **False Positive Rate (FPR) Disparity**: A significant disparity was observed:
    *   FPR for the **'Caucasian' (privileged) group**: **0.4700**
    *   FPR for the **'African-American' (unprivileged) group**: **0.2723**
    *   **False Positive Rate Difference (FPRD)**: **-0.1977**. This indicates that 'Caucasian' individuals are nearly twice as likely to be falsely predicted as high-risk for recidivism (when they are truly low-risk) compared to 'African-American' individuals. This is a crucial finding that challenges common assumptions about bias direction in criminal justice algorithms.

## Implications

The observed higher FPR for 'Caucasian' individuals suggests an over-prediction of risk for this group, potentially leading to undue penalties like harsher sentencing or increased supervision for those who are not likely to recidivate. Conversely, a lower FPR for 'African-American' individuals might imply that when they are predicted as high-risk, the prediction is more often accurate, but it also means the model might be less sensitive to factors that could lead to false positives within this group. This complex disparity highlights the need for nuanced interpretation of fairness metrics beyond simple demographic parity.

## Remediation Strategies

1.  **Re-evaluate Risk Score Interpretation**: Critically examine the `decile_score` threshold and its impact on fairness metrics. Adjustments may be necessary, but trade-offs must be thoroughly understood.
2.  **Algorithmic Debiasing**: Implement post-processing debiasing techniques available in AIF360 (e.g., reweighing, disparate impact remover, equalized odds postprocessing) to explicitly optimize for fairness objectives like equalized odds or false positive rate equality.
3.  **Feature Engineering and Data Collection**: Investigate new or improved features that could reduce FPR disparities without compromising overall predictive accuracy. This may involve collecting more comprehensive and relevant data.
4.  **Human-in-the-Loop**: Introduce human review for high-stakes decisions, particularly for individuals near the prediction threshold, to mitigate algorithmic bias impact.
5.  **Transparent Reporting**: Ensure transparent communication of the COMPAS score's limitations and potential biases to all stakeholders, emphasizing its role as a supplementary tool rather than a definitive predictor.