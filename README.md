# Concrete Strength: Statistical Analysis and Prediction

## Project Overview

This project investigates how concrete ingredients and curing age relate to compressive strength, builds machine-learning models to predict strength, and evaluates when those predictions are reliable.

### Main Goals

1. **Statistical Analysis:** Investigate which features are associated with higher or lower concrete strength.
2. **Machine Learning:** Predict concrete strength using Linear Regression, Ridge Regression, and Random Forest.
3. **Model Reliability:** Analyze errors and identify situations where predictions are less dependable.

## Dataset

This project uses the Concrete Compressive Strength dataset from the UCI Machine Learning Repository.

- **Author:** I-Cheng Yeh
- **Instances:** 1,030
- **Input features:** 8
- **Target:** Concrete compressive strength (MPa)
- **License:** CC BY 4.0

### Citation

Yeh, I. (1998). *Concrete Compressive Strength* [Dataset]. UCI Machine Learning Repository.

https://doi.org/10.24432/C5PK67

## Data Quality & Preprocessing

The dataset was examined for missing values, duplicate records, invalid measurements, and potential outliers.

### Key Findings

| Quality Check | Result |
|---|---|
| Total observations | 1,030 |
| Missing values | 0 |
| Exact duplicate rows | 25 |
| Negative values | 0 |
| Invalid age values | 0 |
| Invalid strength values | 0 |
| Cement outliers | 0 |
| Water outliers | 9 |
| Age outliers | 59 |
| Strength outliers | 4 |

*Potential outliers were identified using the 1.5 × IQR method for Cement, Water, Age, and Strength.*

### Preprocessing Decisions

- Standardized column names for easier analysis.
- Verified numerical data types and basic measurement validity.
- Retained all 1,030 observations.
- Preserved potential outliers because unusual values are not necessarily errors.
- Retained exact duplicates for further investigation before model training.
- Preserved the original dataset without modification.

### Processed Dataset

The prepared dataset is available at `data/processed/concrete_clean.csv`.

**Final shape:** 1,030 rows × 9 columns.

### Detailed Analysis

The complete data quality investigation, Python code, and results are available in [Task 02 — Data Quality Checking](notebooks/02_data_quality.ipynb).

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the distributions of concrete ingredients, curing age, and compressive strength.

### Analysis Performed

- Descriptive statistical analysis
- Concrete strength distribution analysis
- Ingredient distribution analysis
- Curing age distribution analysis
- Scatter plots of input features against strength
- Concrete strength comparison across selected ages

### Key Findings

- **Strength Distribution:** Most concrete samples have compressive strengths between approximately 20 and 45 MPa.
- **Cement:** Higher cement quantities generally correspond to higher concrete strengths.
- **Water:** Higher water quantities generally correspond to lower concrete strengths.
- **Curing Age:** Older concrete samples tend to exhibit higher median strengths.
- **Ingredient Distributions:** Slag, fly ash, and superplasticizer are absent from many mixtures.
- **Age Distribution:** The most common curing age is 28 days, with 425 samples.
- **Variability:** Concrete strength varies considerably across different mixtures and curing ages.

*These findings are based on exploratory visualizations and do not establish causal relationships.*

### Visualizations

The following visualizations were generated:

1. Concrete Strength Distribution
2. Ingredient Distributions
3. Curing Age Distribution
4. Feature vs. Strength Scatter Plots
5. Concrete Strength by Curing Age

Generated figures are available in [`reports/figures/`](reports/figures/).

### Detailed Analysis

The complete EDA, visualizations, Python code, and interpretations are available in [Statistical Analysis Notebook](notebooks/03_statistical_analysis.ipynb).

## Correlation Analysis

Pearson correlation analysis was used to quantify linear relationships between concrete ingredients, curing age, and compressive strength.

### Analysis Performed

- Calculated the Pearson correlation matrix and visualized it with a heatmap.
- Ranked the eight input features by their correlations with strength.
- Examined relationships between ingredient quantities.
- Compared correlation results with and without 25 exact duplicate rows.

### Key Findings

| Feature | Pearson r with Strength |
|---|---:|
| Cement | +0.4978 |
| Superplasticizer | +0.3661 |
| Age | +0.3289 |
| Blast Furnace Slag | +0.1348 |
| Fly Ash | -0.1058 |
| Coarse Aggregate | -0.1649 |
| Fine Aggregate | -0.1672 |
| Water | -0.2896 |

- **Strongest positive correlation:** Cement (r = +0.4978).
- **Strongest negative correlation:** Water (r = -0.2896).
- **Weakest absolute correlation:** Fly Ash (r = -0.1058).
- **Notable feature-to-feature relationship:** Water vs. Superplasticizer (r = -0.657).
- **Duplicate sensitivity:** Removing 25 exact duplicates changed each correlation by less than approximately 0.032; the signs of all correlations stayed the same.

*These are exploratory linear associations, not causal effects. The original dataset was preserved; exact duplicates must be handled carefully during predictive evaluation.*

### Visualizations

![Pearson Correlation Heatmap](reports/figures/correlation_heatmap.png)

![Feature Correlations with Strength](reports/figures/strength_correlations.png)

### Detailed Analysis

Code, tables, plots, and interpretations are provided in [Statistical Analysis Notebook — Task 04](notebooks/03_statistical_analysis.ipynb).

### Next Step

**Task #05 — Statistical Modelling & Interpretation** will investigate how ingredients and curing age relate to strength when modeled together.



## Statistical Modelling & Interpretation

Multiple Linear Regression was performed using
Ordinary Least Squares (OLS) to investigate how
concrete ingredients and curing age are associated
with compressive strength when considered together.

### Analysis Performed

- Multiple Linear Regression using Statsmodels
- Regression coefficient interpretation
- P-values and 95% confidence intervals
- R-squared and Adjusted R-squared
- Multicollinearity analysis using VIF
- Residual diagnostics
- Breusch-Pagan test

### Key Findings

- **R-squared:** 0.6133
- **Adjusted R-squared:** 0.6094
- **Main positive associations:** Cement (+0.1185), Blast Furnace Slag (+0.0986), Fly Ash (+0.0862), Superplasticizer (+0.2570), and Age (+0.1174).
- **Main negative associations:** Water (-0.1688).
- **Multicollinearity findings:** Cement had the highest VIF of 7.187, indicating potential multicollinearity that requires attention.
- **Regression diagnostic findings:** Residual plots indicated heteroscedasticity. The Q-Q plot showed some deviations from normality at the tails. The Breusch-Pagan test confirmed evidence of heteroscedasticity (p-value approximately 0.0).

### Regression Diagnostics

![OLS Residuals vs Fitted](reports/figures/ols_residuals_vs_fitted.png)

![OLS Q-Q Plot](reports/figures/ols_residuals_qqplot.png)

### Detailed Analysis

Full statistical results and interpretations
are available in the
[Statistical Analysis Notebook](notebooks/03_statistical_analysis.ipynb).

### Next Step

Task #06 — Statistical Findings & Conclusions.



## Goal 01 — Statistical Analysis Conclusions

Statistical analysis was conducted to investigate
how concrete ingredients and curing age relate
to compressive strength.

### Main Findings

- Cement showed the strongest positive Pearson
  correlation with strength (r = +0.498).
- Water showed the strongest negative Pearson
  correlation with strength (r = -0.290).
- Multiple regression identified six statistically
  significant conditional associations.
- The OLS model achieved R² = 0.6133 and
  Adjusted R² = 0.6094 on training data.
- Fly ash showed a negative simple correlation
  but a positive multiple regression coefficient.
- Multicollinearity and regression diagnostics
  highlighted limitations of the linear model.

### Conclusion

Concrete strength is statistically associated
with multiple ingredients and curing age.

However, observed associations do not establish
causal relationships.

The results suggest that nonlinear modelling
may be useful for improving prediction.

### Detailed Statistical Analysis

Complete analysis and conclusions are available in:

[Statistical Analysis Notebook](notebooks/03_statistical_analysis.ipynb)

### Next Goal

**Goal 02 — Machine Learning Prediction**

Build and compare Linear Regression,
Ridge Regression, and Random Forest models.


## Goal 02 — Machine Learning Prediction

The objective of Goal 02 is to develop and compare
machine learning models for predicting concrete
compressive strength.

### Task 07 — ML Data Preparation

The existing group-aware train-test split was
reused to maintain consistency.

#### Dataset Summary

| Dataset | Observations |
|---|---:|
| Original dataset | 1,030 |
| Training dataset | 828 |
| Test dataset | 202 |
| Unique training dataset | 803 |

### Data Preparation Decisions

- Verified feature names and numerical data types.
- Checked for missing values.
- Confirmed no identical input mixtures across
  training and test datasets.
- Excluded exact duplicate rows from training.
- Selected five-fold GroupKFold cross-validation.
- Planned feature scaling within ML pipelines.
- Reserved the test dataset for final evaluation.

### Planned Machine Learning Models

1. Linear Regression
2. Ridge Regression
3. Random Forest Regression

### Evaluation Metrics

- MAE
- RMSE
- R-squared
- Cross-validation performance

### Detailed Analysis

See [Machine Learning Notebook](notebooks/04_ml_prediction.ipynb).

### Next Step

Task #08 — Linear Regression Model.

## Task 08 — Linear Regression Prediction

Linear Regression was developed as the first
machine learning model for predicting concrete
compressive strength.

### Model Configuration

- Algorithm: Scikit-learn LinearRegression
- Preprocessing: StandardScaler
- Training samples: 803
- Input features: 8
- Validation: Five-fold GroupKFold

### Cross-Validation Results

| Metric | 8.2299 |
|---|---|
| MAE |10.3406 MPa |
| RMSE | 0.5989 MPa |
| R-squared | 0.4016 |

### Prediction Visualization

![Linear Regression Predictions](reports/figures/linear_regression_predictions.png)

### Key Findings

[Summarize actual prediction performance
and observations from the graph.]

### Detailed Analysis

See [Machine Learning Notebook](notebooks/04_ml_prediction.ipynb).

### Next Step

Task #09 — Ridge Regression Model.

## Task 09 — Ridge Regression Prediction

Ridge Regression was implemented to investigate
whether L2 regularization improves concrete
compressive strength predictions.

### Model Configuration

- Algorithm: Scikit-learn Ridge
- Preprocessing: StandardScaler
- Training observations: 803
- Input features: 8
- Hyperparameter tuning: GridSearchCV
- Validation: Group-aware nested cross-validation

### Hyperparameter Tuning

The regularization parameter alpha was selected
based on cross-validation RMSE.

- Tested alpha values: 0.01, 0.1, 1, 10, 100, 1000
- Selected alpha: 0.1

### Cross-Validation Results

| Metric | Mean Result |
|---|---|
| MAE | 8.2355 MPa |
| RMSE | 10.3416 MPa |
| R-squared | 0.5988 |
Standard deviation of RMSE: 0.4502 MPa.

### Ridge Regression Visualizations

![Ridge Predictions](reports/figures/ridge_regression_predictions.png)

![Ridge Alpha Tuning](reports/figures/ridge_alpha_tuning.png)

### Comparison With Linear Regression

Ridge Regression produced almost identical performance to Linear Regression.
Linear Regression achieved slightly better MAE, RMSE, and R-squared values. Therefore, L2 regularization did not provide a meaningful improvement in prediction performance.
The Ridge coefficients were also very similar to the Linear Regression coefficients, indicating that regularization had only a small effect on the model.


### Detailed Analysis

See [Machine Learning Notebook](notebooks/04_ml_prediction.ipynb).

### Next Step

Task #10 — Random Forest Regression Model.

## Task 10 — Random Forest Regression

## Goal 02 — Machine Learning Results

Three machine learning models were developed to predict concrete compressive strength:

1. Linear Regression
2. Ridge Regression
3. Random Forest Regression

### Model Evaluation

All models were compared using five-fold group-aware cross-validation.

Ridge Regression and Random Forest used nested cross-validation to account for hyperparameter tuning.

The primary model selection metric was Root Mean Squared Error (RMSE).

### Cross-Validation Comparison

| Model | MAE (MPa) | RMSE (MPa) | R² |
|---|---:|---:|---:|
| Linear Regression | 8.2299 | 10.3406 | 0.5989 |
| Ridge Regression | 8.2355 | 10.3416 | 0.5988 |
| Random Forest | 3.8019 | 5.1810 | 0.8985 |

### Model Comparison Visualization

![Model Comparison](reports/figures/model_comparison_rmse.png)

Random Forest achieved the lowest mean cross-validation RMSE and the highest R², indicating better predictive performance than the two linear regression models.

### Selected Model

**Best Model:** Random Forest Regression

**Mean CV RMSE:** 5.1810 MPa

**Selection Criterion:** Lowest mean cross-validation RMSE.

### Final Test Results

The selected Random Forest model was evaluated on 202 held-out test observations.

| Evaluation Metric | Result |
|---|---:|
| Test MAE | 3.4386 MPa |
| Test RMSE | 5.3464 MPa |
| Test R² | 0.8853 |

The model achieved an R² of 0.8853, indicating that it explained approximately 88.53% of the variation in concrete compressive strength in the test dataset.

### Actual vs Predicted Strength

![Test Predictions](reports/figures/best_model_test_predictions.png)

The scatter plot shows that most predicted values were reasonably close to the actual concrete strength values.

Some larger prediction errors were observed among higher-strength concrete samples, with a tendency to underestimate certain high-strength values.

Overall, the model demonstrated good predictive performance on unseen observations.

### Saved Model

The selected Random Forest model is available at:

`models/best_model.joblib`

The final test predictions and evaluation results were saved in:

- `reports/test_predictions.csv`
- `reports/model_comparison.csv`
- `reports/final_test_metrics.csv`

### Detailed Analysis

See [Machine Learning Notebook](notebooks/04_ml_prediction.ipynb) for the complete model development, hyperparameter tuning, evaluation, and prediction analysis.

### Next Goal

**Goal 03 — Model Reliability**

Investigate prediction errors, residual patterns, reliability across different concrete curing ages and strength levels, and model limitations.

### Next Step

Task #11 — Model Evaluation & Comparison.


Task 11 — Model Evaluation & Comparison.
## Model Evaluation & Comparison

Three regression models were evaluated to identify the best-performing model for predicting concrete compressive strength.

### Models Evaluated

- Linear Regression
- Ridge Regression
- Random Forest Regression

### Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)
- Standard Deviation of RMSE

### Model Comparison

Random Forest Regression achieved the best overall predictive performance, with lower MAE and RMSE and higher R-squared compared with Linear Regression and Ridge Regression.

### Visualizations

Model comparison figures are available in [`reports/figures/`](reports/figures/).

### Findings

Detailed model evaluation results and interpretations are documented in the [Machine Learning Notebook](notebooks/04_ml_prediction.ipynb).

Task 12 — Residual Analysis & Prediction Errors
## Goal 03 — Model Reliability

The objective of Goal 03 is to investigate when the selected model produces accurate or inaccurate concrete strength predictions.

### Task 12 — Residual Analysis & Prediction Errors

Residuals and absolute prediction errors were analyzed using the 202 held-out test observations. The selected model was Random Forest Regression, finalized during Task 11. No model retraining or hyperparameter tuning was performed during this analysis.

### Error Summary

| Metric | Result |
|---|---:|
| Mean Residual | Calculate from test predictions |
| MAE | 3.4386 MPa |
| RMSE | 5.3464 MPa |
| Median Absolute Error | Calculate from test predictions |
| 90th Percentile Error | Calculate from test predictions |
| Maximum Absolute Error | Calculate from test predictions |

The model achieved a test MAE of 3.4386 MPa, meaning that its predictions differed from actual concrete strength values by approximately 3.44 MPa on average. The RMSE was 5.3464 MPa, indicating that larger prediction errors also contributed to the overall error.

### Residual Analysis

![Residuals](reports/figures/best_model_residuals.png)

Residual analysis was used to investigate the differences between actual and predicted concrete strength values. Positive residuals represent underpredictions, while negative residuals represent overpredictions.

The residual plot helps identify possible systematic prediction patterns and changes in prediction error across different predicted strength values.

### Error Distribution

![Error Distribution](reports/figures/best_model_error_distribution.png)

The residual distribution was examined to investigate the spread and concentration of prediction errors. It also helps identify whether the model shows a tendency towards overprediction or underprediction.

### Absolute Error vs Strength

![Absolute Error](reports/figures/absolute_error_vs_strength.png)

Absolute prediction errors were compared with actual concrete strength values to investigate whether prediction accuracy changes across different strength levels.

### Key Findings

- **Average prediction error:** The model achieved an MAE of 3.4386 MPa on the held-out test dataset.
- **Prediction bias:** The mean residual is required to determine whether the model tends to overpredict or underpredict strength.
- **Large errors:** RMSE was higher than MAE, suggesting that larger prediction errors contribute to the overall error.
- **Error patterns:** Residual and absolute-error plots were used to investigate systematic patterns and changes in prediction accuracy across strength levels.

### Limitations

- The analysis describes prediction performance on the available held-out test dataset.
- Some concrete mixtures may be underrepresented.
- Large errors may occur for unusual concrete mixtures.
- Residual patterns do not establish causal relationships.
- Repeated test observations can influence the calculated metrics.
- Prediction accuracy on new external datasets has not been established.
- Error analysis alone cannot establish whether the model is safe for engineering decisions.

### Conclusion

Residual analysis provided additional information about the prediction errors of the selected Random Forest Regression model.

The analysis investigated average prediction error, prediction bias, error distribution, and possible systematic patterns. The results provide further information about model reliability beyond MAE, RMSE, and R-squared.

The selected model was not changed using the held-out test results.

### Detailed Analysis

See [Model Reliability Notebook](notebooks/05_model_reliability.ipynb).

### Next Step

**Task #13 — Reliability by Concrete Age & Strength.**

## Task 13 — Reliability by Age & Strength

The selected Random Forest Regression model was evaluated across different concrete curing ages and compressive strength ranges using the 202 held-out test observations.

### Reliability by Curing Age

Four curing age groups were investigated:

- 1–7 days
- 8–28 days
- 29–90 days
- More than 90 days

Group-wise MAE, RMSE, and mean residual were calculated.

![RMSE by Curing Age](reports/figures/rmse_by_curing_age.png)

### Reliability by Concrete Strength

Four strength ranges were investigated:

- Below 20 MPa
- 20 to below 40 MPa
- 40 to below 60 MPa
- 60 MPa and above

![RMSE by Strength](reports/figures/rmse_by_strength_range.png)

### Key Findings

- **Lowest error age group:** More than 90 days (RMSE: 2.3760 MPa).
- **Highest error age group:** 29–90 days (RMSE: 6.1140 MPa).
- **Lowest error strength group:** Below 20 MPa (RMSE: 2.6244 MPa).
- **Highest error strength group:** 60 MPa and above (RMSE: 13.0982 MPa).
- **Underrepresented groups:** The more-than-90-day age group had 21 observations, while the 60 MPa and above strength group had only 12 observations. Some age–strength combinations also contained fewer than 10 observations or were absent.

The results indicate that prediction errors were substantially higher for the highest-strength concrete group. This group also showed a tendency towards underprediction.

### Limitations

Group-wise performance estimates depend on the number and diversity of test observations.

Some age–strength combinations contained very few observations, limiting the reliability of detailed comparisons.

The findings are descriptive and do not establish causation or guarantee prediction accuracy for new concrete mixtures.

### Detailed Analysis

See [Model Reliability Notebook](notebooks/05_model_reliability.ipynb).

### Next Step

**Task #14 — What-If Experiments & Model Limitations.**

Task 14 — What-If Experiments & Model Limitations
## What-If Experiments & Model Limitations

## Task 14 — What-If Experiments & Model Limitations

What-if experiments were conducted to investigate how the selected model's predictions respond to changes in concrete curing age, cement quantity, and water quantity.

### Experimental Method

An existing 28-day mixture was selected from the training dataset.

One input variable was modified at a time, while all other model inputs remained unchanged.

### Experiment 01 — Curing Age

Curing ages of 7, 14, 28, 56, and 90 days were investigated.

![Age Experiment](reports/figures/what_if_age.png)

### Experiment 02 — Cement Quantity

Cement content was modified by -10%, -5%, 0%, +5%, and +10% relative to the baseline.

![Cement Experiment](reports/figures/what_if_cement.png)

### Experiment 03 — Water Quantity

Water content was modified using the same percentage changes.

![Water Experiment](reports/figures/what_if_water.png)

### Main Findings

- **Curing age prediction pattern:** Predicted strength increased from 21.398 MPa at 7 days to 43.224 MPa at 90 days.
- **Cement prediction pattern:** Predicted strength generally increased as cement content increased, showing a nonlinear response.
- **Water prediction pattern:** Predicted strength generally decreased as water content increased. Reducing water by 10% produced the highest prediction of 44.912 MPa.
- **Unusual input combinations:** All 15 scenarios were within the observed training feature ranges. None were flagged for caution by the nearest-neighbor analysis.

### Limitations

The experiments investigate model predictions rather than experimentally verified strength changes.

Modifying individual ingredients may produce physically unrealistic mixtures.

Similarity to training data does not guarantee prediction accuracy or physical feasibility.

The results do not establish causation or guarantee structural engineering safety.

### Detailed Analysis

See [Model Reliability Notebook](notebooks/05_model_reliability.ipynb).

### Next Step

Task #15 — Model Reliability Findings & Conclusions.
Task 15 — Model Reliability Findings & Conclusions

## Goal 03 — Model Reliability Conclusions

The reliability of the selected concrete strength prediction model was investigated using residual analysis, group-wise error evaluation, and what-if experiments.

### Methods Used

1. Residual and absolute error analysis.
2. Reliability evaluation by curing age.
3. Reliability evaluation by concrete strength.
4. What-if experiments with model inputs.
5. Training-data similarity analysis.

### Main Findings

**Selected Model:** Random Forest Regression

**Final Test Performance:**

- MAE: 3.4386 MPa
- RMSE: 5.3464 MPa
- R-squared: 0.8853
- Test observations: 202

**Residual Analysis:**

- Mean residual: 0.6108 MPa
- Median absolute error: 2.2077 MPa
- 90th percentile absolute error: 8.0258 MPa
- Maximum absolute error: 28.4992 MPa
- Errors above 10 MPa: 5.4455%

**Reliability by Curing Age:**

- Lowest-error group: More than 90 days (RMSE: 2.3760 MPa).
- Highest-error group: 29–90 days (RMSE: 6.1140 MPa).

**Reliability by Concrete Strength:**

- Lowest-error group: Below 20 MPa (RMSE: 2.6244 MPa).
- Highest-error group: 60 MPa and above (RMSE: 13.0982 MPa).

**What-If Experiments:**

- Curing age: Predicted strengths ranged from 21.3978 to 43.2243 MPa.
- Cement: Predicted strengths ranged from 32.9532 to 40.4904 MPa.
- Water: Predicted strengths ranged from 33.6368 to 44.9120 MPa.
- Total scenarios: 15.
- Scenarios flagged for caution: 0.

### Limitations

- Prediction errors differ across observations.
- Some age and strength groups have limited data.
- Unfamiliar mixtures may produce unreliable predictions.
- What-if predictions do not establish causation.
- Training-data similarity does not guarantee prediction accuracy.
- Model results do not replace experimental verification or engineering judgment.

### Final Conclusion

The reliability analysis identified conditions under which the selected model showed smaller or larger prediction errors in the available test dataset.

The Random Forest model demonstrated good overall predictive performance. However, prediction errors varied across curing-age and concrete-strength groups, with relatively larger errors observed for high-strength concrete.

What-if experiments demonstrated the model's response to modified input variables but did not establish experimentally verified relationships.

These findings do not guarantee prediction accuracy for all concrete mixtures.

Further experimental validation is required before real-world engineering application.

### Detailed Reliability Analysis

See [Model Reliability Notebook](notebooks/05_model_reliability.ipynb).

### Next Step

Task #16 — Final Scientific Report, README & GitHub Documentation.

# Concrete Strength: Statistical Analysis and Prediction

## Project Overview

This project investigates the relationships between concrete ingredients, curing age, and compressive strength. Statistical analysis and machine learning techniques are used to analyse the dataset and predict concrete compressive strength.

The project also evaluates model prediction errors, reliability across different concrete conditions, and limitations.

## Dataset

The project uses the Concrete Compressive Strength dataset.

- Total observations: 1,030
- Input features: 8
- Target variable: Concrete compressive strength
- Target unit: MPa

### Input Features

- Cement
- Blast Furnace Slag
- Fly Ash
- Water
- Superplasticizer
- Coarse Aggregate
- Fine Aggregate
- Age

## Project Objectives

1. Understand and preprocess the concrete strength dataset.
2. Explore the distributions and relationships between variables.
3. Perform correlation and statistical analysis.
4. Develop machine learning models to predict concrete strength.
5. Compare prediction performance.
6. Evaluate model reliability and prediction errors.
7. Identify limitations and provide recommendations.

## Methods and Models

### Statistical Analysis

- Exploratory Data Analysis (EDA)
- Pearson correlation analysis
- Multiple Linear Regression
- Regression diagnostics

### Machine Learning

The following models were developed:

- Linear Regression
- Ridge Regression
- Random Forest Regression

### Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### Model Reliability

- Residual analysis
- Reliability analysis by concrete age
- Reliability analysis by concrete strength
- What-if experiments
- Model limitations and recommendations

## Key Findings

### Statistical Analysis

- Cement showed the strongest positive Pearson correlation with concrete strength (r = +0.498).
- Water showed the strongest negative Pearson correlation (r = -0.290).
- The OLS model achieved an R-squared of 0.6133 and an adjusted R-squared of 0.6094.

### Machine Learning and Reliability

- Random Forest demonstrated stronger overall prediction performance in the completed reliability analyses.
- Linear Regression and Ridge Regression showed almost identical prediction behaviour.
- Random Forest achieved an average group-level MAE of 3.9439 MPa.
- Linear Regression and Ridge Regression each achieved an average group-level MAE of 8.6957 MPa.
- Very-high-strength concrete was a challenging prediction group for all three models.
- All models produced some prediction errors.

The average group-level MAE values are descriptive summaries of the age-group and strength-group results. They are not independent test-set metrics.

## Project Structure

```text
concrete-strength/
│
├── data/
│   ├── raw/
│   └── processed/
│       └── concrete_clean.csv
│
├── notebooks/
│   ├── 01_dataset_understanding.ipynb
│   ├── 02_data_quality.ipynb
│   ├── 03_statistical_analysis.ipynb
│   ├── 04_ml_prediction.ipynb
│   └── 05_model_reliability.ipynb
│
├── models/
│   └── best_model.joblib
│
├── reports/
│   ├── figures/
│   └── final_report.md
│
├── requirements.txt
├── README.md
└── .gitignore
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd concrete-strength
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Open the project

```bash
code .
```

Open the notebooks in the `notebooks/` folder and run them using the project's Python environment.

## Final Report

The complete scientific report is available at:

`reports/final_report.md`

The notebooks contain the detailed analysis, model development, visualizations, and reliability evaluation.

## Limitations

- The dataset contains a limited number of observations.
- Predictions may be less reliable for unfamiliar concrete mixtures.
- Some real-world factors are not represented in the dataset.
- What-if experiments do not establish causal relationships.
- Independent validation is needed before practical application.

## Conclusion

Random Forest was identified as the preferred model among the three evaluated models based on the completed prediction reliability analyses.

However, its predictions are not perfectly accurate and should not replace laboratory concrete strength testing.

The project demonstrates how statistical analysis and machine learning can support concrete strength estimation while highlighting the importance of evaluating model reliability and limitations.

## Project Status

**Completed — Final Scientific Report and GitHub Documentation**


