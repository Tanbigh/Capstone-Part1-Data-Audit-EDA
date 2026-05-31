# Data Quality Report

## Missing Values

The dataset contains several missing values that may affect downstream analysis:

| Dataset   | Column       | Missing Count |
| --------- | ------------ | ------------- |
| customers | loyalty_tier | 1386          |
| customers | skin_type    | 401           |
| orders    | rating       | 80            |

### Impact

* Missing loyalty tier values may affect customer segmentation.
* Missing skin type values may reduce personalization quality.
* Missing ratings limit customer satisfaction analysis.

### Recommendation

* Treat missing loyalty tier as a separate category ("Unknown") or investigate source system issues.
* Impute missing skin type where appropriate.
* Analyze rating-related missingness before modeling.

## Duplicate Records

Duplicate records were checked across all datasets. No significant duplicate issues were observed.

## Outlier Analysis

Order amount distributions contain several high-value transactions that may represent VIP customers or unusual purchasing behaviour.

## Join Key Validation

Customer ID is consistently available across customers, orders, support, campaign, web activity, and churn datasets.

## Potential Data Leakage Risks

The churn label represents future customer behaviour and must never be used as a predictive feature.

Snapshot-based datasets contain information collected before the prediction window and should be used carefully to avoid leakage.

## Summary

The datasets are generally clean and suitable for analysis. Missing loyalty information and customer ratings should be considered during segmentation and future model development.
