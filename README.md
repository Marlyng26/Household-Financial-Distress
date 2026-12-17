# Predicting Household Financial Distress
**Marlyng Morales · MS Data Analytics capstone · St. Thomas University (2026)**

## The question I wanted to answer
Can public data help explain why some households experience more financial pressure than others? In my graduate research, I used machine learning to classify reported financial distress and examined how economic conditions and patterns in tax returns provide additional context.

## Results at a glance

| Model | Held-out accuracy | ROC AUC | Distress recall |
|---|---:|---:|---:|
| Random Forest | **84.4%** | **0.923** | **83%** |
| Logistic regression | 83.8% | 0.904 | 79% |

The original SHED analysis used 11,667 survey responses, with 2,334 reserved for testing using a stratified 80/20 split (seed 42). I selected Random Forest based on its higher test ROC AUC. These are reported results from my original saved notebook, not a new independent validation.

### Random Forest confusion matrix

| Actual outcome | Predicted not distressed | Predicted distressed |
|---|---:|---:|
| Not distressed | 1,473 | 261 |
| Distressed | 102 | 498 |

The model detected 498 of the 600 reported-distress cases. False positives and false negatives still matter; this is a research model, not an individual screening tool.

## Independent reproducibility check — December 17, 2026

I kept the original graduate research results and asked for a fresh, independent execution of every code cell in the published SHED modeling notebook. The official public-use 2022 CSV was downloaded from the [Federal Reserve SHED data page](https://www.federalreserve.gov/consumerscommunities/shed_data.htm). The archive contained `public2022.csv`, with the same 11,667 rows, 727 columns, and 2,997 reported-distress outcomes as the original run. The same stratified 80/20 split and seed were used.

| Model and metric | Original run | Independent rerun |
|---|---:|---:|
| Random Forest accuracy | 84.447% | 84.147% |
| Random Forest distress recall | 83.00% | 83.17% |
| Random Forest ROC AUC | 0.922963 | 0.925247 |
| Logistic Regression accuracy | 83.805% | 84.019% |
| Logistic Regression distress recall | 79% (rounded) | 81.17% |
| Logistic Regression ROC AUC | 0.904257 | 0.914761 |

**Result:** Every code cell completed without errors. Random Forest again had the higher ROC AUC and accuracy. Its accuracy differed by 0.30 percentage points; recall and AUC were slightly higher. The result supports reproducibility within a modest margin, not exact numerical replication or independent validation on a new cohort.

The rerun used Python 3.12.16, pandas 2.2.3, NumPy 2.3.5, scikit-learn 1.8.0, SciPy 1.17.0, Matplotlib 3.10.8 and seaborn 0.13.2. The archive was downloaded separately before execution; the notebook reused the cached archive and the download request did not run. The environment used pip's vendored requests import because the standalone package was unavailable. The modeling code was unchanged. The original environment and exact original archive checksum are not known, so the cause of the small metric differences is not established.

Rerun data ZIP SHA-256: `b389a72bed09be39f312623fcb79270dba839412422c66e4e8ad5b542d6003f5`.

## How I approached the research

1. **Household survey:** Defined distress as not reporting that one was doing okay financially, using SHED's atleast_okay response. Excluded respondent ID, survey weights, the target's source field and selected closely related questions. Compared class-weighted Logistic Regression and Random Forest with imputation and one-hot encoding.
2. **Economic context:** Used 2022 FRED inflation, unemployment and household income series to contextualize the survey results.
3. **Tax-return context:** Compared public IRS SOI patterns across Florida, Texas, New York and California by income bracket and indicators including unemployment compensation, EITC participation and refunds. A descriptive index summarizes selected aggregate signals; it is not an official IRS measure.

| Data source | Role |
|---|---|
| [Federal Reserve SHED](https://www.federalreserve.gov/consumerscommunities/shed.htm) | 2022 de-identified household survey; model training and testing |
| [FRED](https://fred.stlouisfed.org/) | National economic context |
| [IRS Statistics of Income](https://www.irs.gov/statistics) | Aggregate state and income-group tax-return patterns |

The three sources operate at different levels and were not merged at the individual level.

## Key findings

- Financial confidence, emergency savings, access to cash and bill-payment difficulty were among the model's most influential features.
- Household financial buffers and economic conditions tell a more complete story together than unemployment alone.
- Tax-return characteristics differed across the four selected states. The relative index is not a measure of individual unpaid taxes or a national ranking.

## Limitations and next steps

The outcome is self-reported financial well-being, measured at the same time as the predictors. The model is a classifier, not a validated forecast of future distress. Feature importance does not establish causation or direction. The original analysis screened missingness and category cardinality before the split, and its target mapping treated unmapped text responses as not okay. Before operational use, I would revisit these choices, audit potential proxy leakage, fit all learned preprocessing within training folds, use separate validation for model selection, assess calibration and subgroup performance, and validate on another survey wave. Reported test metrics are unweighted. The research does not predict individual IRS delinquency, tax compliance or loan eligibility.

## Research materials

The case study is based on my original graduate notebook and revised presentation. The [cleaned modeling notebook](Household_Financial_Distress_Model.ipynb) retains the original saved aggregate outputs; the independent rerun is documented above. Individual survey rows and respondent-level scores are not published here.

To run the notebook, create a clean Python environment, install the packages in [requirements.txt](requirements.txt) with `pip install -r requirements.txt`, and open the notebook in Jupyter or Colab. Run all cells in order. The notebook downloads the official survey archive if it is not already cached in `data/`.

[Return to my portfolio](https://github.com/Marlyng26)
