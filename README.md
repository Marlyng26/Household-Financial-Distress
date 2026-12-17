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

The case study is based on my original graduate notebook and revised presentation. The reported results are retained as documented; the model has not been independently rerun for this portfolio publication. Individual survey rows and respondent-level scores are not published here.

[Return to my portfolio](https://github.com/Marlyng26)
