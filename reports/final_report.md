# Concrete Strength: Statistical Analysis and Prediction

## Final Scientific Report

### Abstract

Concrete compressive strength is an important property used to evaluate the quality and performance of concrete. This project investigates the relationships between concrete ingredients, curing age, and compressive strength. Statistical analysis and machine learning techniques were used to understand these relationships and develop models for predicting concrete strength.

The project used the Concrete Compressive Strength dataset, containing 1,030 observations, eight input features, and one target variable: concrete compressive strength in MPa.

Exploratory data analysis, correlation analysis, statistical modelling, and three machine learning models were investigated. The models included Linear Regression, Ridge Regression, and Random Forest Regression.

Further analysis was conducted using residual analysis, reliability analysis across concrete age and strength groups, and what-if experiments.

Among the three models, Random Forest demonstrated stronger overall prediction and group-level reliability in the completed analyses. However, prediction errors and limitations remain.

---

## 1. Introduction

Concrete is widely used in construction, and its compressive strength is an important factor in determining its suitability for different applications.

Concrete strength depends on several factors, including cement, water, supplementary materials, aggregates, and curing age.

Traditional laboratory testing is used to measure concrete compressive strength. However, statistical analysis and machine learning can help identify important relationships and estimate strength from concrete mixture information.

This project investigates the statistical relationships between concrete ingredients and compressive strength and develops machine learning models to predict concrete strength.

### 1.1 Research Questions

1. How are concrete ingredients and curing age related to compressive strength?
2. Which input variables show important statistical relationships with strength?
3. Can machine learning models predict concrete compressive strength?
4. Which model provides better prediction performance?
5. Under which concrete conditions are predictions less reliable?

### 1.2 Project Objectives

- Understand the concrete strength dataset.
- Investigate data quality and distributions.
- Analyse relationships between input variables and concrete strength.
- Develop machine learning prediction models.
- Compare model performance.
- Evaluate prediction errors and reliability.
- Identify model limitations and provide recommendations.

---

## 2. Dataset Description

The project uses the Concrete Compressive Strength dataset.

The dataset contains:

- Total observations: 1,030
- Input features: 8
- Target variable: Concrete compressive strength
- Target unit: MPa

### 2.1 Input Features

| Feature | Description |
|---|---|
| Cement | Cement quantity |
| Blast Furnace Slag | Blast furnace slag quantity |
| Fly Ash | Fly ash quantity |
| Water | Water quantity |
| Superplasticizer | Superplasticizer quantity |
| Coarse Aggregate | Coarse aggregate quantity |
| Fine Aggregate | Fine aggregate quantity |
| Age | Concrete curing age in days |

### 2.2 Target Variable

The target variable is concrete compressive strength, measured in megapascals (MPa).

The objective is to predict this value using the eight input features.

---

## 3. Data Understanding and Preprocessing

The dataset was examined to understand its structure, feature types, distributions, and data quality.

Data quality checking and preprocessing were performed before statistical analysis and machine learning.

The processed dataset was saved as:

`data/processed/concrete_clean.csv`

The prepared data was used for subsequent analysis and model development.

---

## 4. Statistical Analysis

Statistical analysis was performed to investigate relationships between concrete ingredients, curing age, and compressive strength.

The analysis included exploratory data analysis, correlation analysis, and multiple linear regression.

### 4.1 Exploratory Data Analysis

Exploratory data analysis was used to understand:

- Distributions of input variables.
- Distribution of concrete compressive strength.
- Relationships between individual features and strength.
- Possible patterns and unusual observations.

Visualizations were used to support the analysis.

### 4.2 Correlation Analysis

Pearson correlation analysis was used to measure linear relationships between the input variables and concrete strength.

The main findings included:

- Cement showed the strongest positive Pearson correlation with strength (r = +0.498).
- Water showed the strongest negative Pearson correlation with strength (r = -0.290).

These results describe linear associations and do not prove causal relationships.

### 4.3 Multiple Linear Regression

Multiple linear regression was used to investigate the conditional relationships between the input variables and concrete strength.

The OLS model achieved:

- R-squared: 0.6133
- Adjusted R-squared: 0.6094

Six predictors showed statistically significant conditional associations in the fitted model.

Multicollinearity and regression diagnostics also highlighted limitations of the linear model.

### 4.4 Statistical Analysis Conclusion

Concrete strength is associated with several ingredients and curing age.

However, the relationships are complex, and statistical associations do not establish causation. The results supported further investigation using machine learning models.

---

## 5. Machine Learning Prediction

Three machine learning models were developed to predict concrete compressive strength.

### 5.1 Models Used

1. Linear Regression
2. Ridge Regression
3. Random Forest Regression

The models were evaluated using the project's established training and test data.

### 5.2 Model Evaluation

The following evaluation metrics were used:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

MAE measures the average absolute prediction error. RMSE gives greater weight to large errors. R-squared measures the proportion of target variation explained by the model.

### 5.3 Overall Model Performance

Insert the actual Task 11 test-set evaluation results in the following table.

| Model | MAE (MPa) | RMSE (MPa) | R² |
|---|---:|---:|---:|
| Linear Regression | 8.2299 | 10.3406| 0.5989 |
| Ridge Regression | 8.2355 | 10.3416 | 0.5988 |
| Random Forest | 3.7734 | 5.1489 | 0.8997 |

The results from Task 11 should be used to compare the overall test-set performance of the three models.

### 5.4 Machine Learning Findings

Random Forest demonstrated stronger overall prediction performance in the subsequent residual and reliability analyses.

Linear Regression and Ridge Regression showed almost identical prediction behaviour.

The models were useful for estimating concrete strength, but prediction errors remained.

---

## 6. Model Reliability Analysis

Model reliability was investigated using residual analysis, group-level evaluation, and what-if experiments.

### 6.1 Residual Analysis

Residual analysis was conducted to understand prediction errors.

The main findings were:

- Random Forest predictions were more closely aligned with actual concrete strength values.
- Random Forest produced a smaller spread of prediction errors.
- Linear Regression and Ridge Regression showed almost identical prediction behaviour.
- All three models produced some large prediction errors.
- Q-Q plots showed deviations from normality, particularly in the tails.

These findings indicate that Random Forest performed better in the residual analysis, although none of the models produced perfectly accurate predictions.

### 6.2 Reliability Across Concrete Age Groups

Model performance was evaluated across four curing-age groups.

The results showed that prediction performance varied across concrete age groups.

Random Forest demonstrated better predictive performance than Linear Regression and Ridge Regression across the evaluated groups.

### 6.3 Reliability Across Concrete Strength Groups

Model performance was also evaluated across four concrete strength groups.

The very-high-strength concrete group was challenging for all three models.

The average group-level MAE results were:

| Model | Average Age Group MAE (MPa) | Average Strength Group MAE (MPa) | Average Group MAE (MPa) |
|---|---:|---:|---:|
| Linear Regression | 8.5099 | 8.8815 | 8.6957 |
| Ridge Regression | 8.5099 | 8.8815 | 8.6957 |
| Random Forest | 3.5432 | 4.3445 | 3.9439 |

Random Forest achieved the lowest average group-level MAE among the three models.

These are descriptive averages of group-level MAEs, not new independent test-set metrics. The group sizes differ, so the results should be interpreted together with the observation counts.

### 6.4 What-If Experiments

What-if experiments investigated how model predictions changed when cement quantity, water quantity, and curing age were varied.

The maximum absolute prediction changes from the baseline mixture were:

| Experiment | Linear Regression (MPa) | Ridge Regression (MPa) | Random Forest (MPa) |
|---|---:|---:|---:|
| Cement | 25.6903 | 25.6903 | 9.5108 |
| Water | 5.7881 | 5.7883 | 3.0754 |
| Age | 39.2418 | 39.2418 | 6.3025 |

The results show that the models responded differently to changes in input variables.

Linear Regression and Ridge Regression showed similar prediction sensitivity, while Random Forest showed smaller maximum prediction changes in these experiments.

Prediction sensitivity does not directly measure prediction accuracy or reliability. These experiments also do not establish real-world causal effects.

---

## 7. Model Limitations

The project identified several limitations:

1. The dataset contains a limited number of observations.
2. All models produce prediction errors.
3. Predictions may be less reliable for unfamiliar concrete mixtures.
4. Linear models may not capture complex nonlinear relationships.
5. Some real-world environmental and material factors are not included in the dataset.
6. What-if experiments cannot prove real-world causal effects.
7. Performance on one test dataset does not guarantee future prediction accuracy.
8. Very-high-strength concrete was a challenging prediction group.

These limitations should be considered before using the models in practical applications.

---

## 8. Recommendations

Based on the completed analyses:

1. Random Forest is the preferred model among the three evaluated models because it demonstrated stronger overall and group-level prediction performance.
2. Predictions for very-high-strength concrete should be interpreted carefully.
3. Laboratory testing should be performed before using predictions for practical construction decisions.
4. More diverse concrete data should be collected to improve model generalization.
5. Independent validation should be conducted before real-world application.
6. Model predictions should be treated as estimates rather than exact measurements.

---

## 9. Final Conclusion

This project investigated the statistical relationships between concrete ingredients, curing age, and compressive strength using the Concrete Compressive Strength dataset.

Exploratory data analysis, correlation analysis, and multiple linear regression were used to understand the data and identify important relationships.

Three machine learning models were developed: Linear Regression, Ridge Regression, and Random Forest Regression.

Residual analysis, reliability analysis across concrete age and strength groups, and what-if experiments were conducted to evaluate model behaviour and prediction limitations.

Among the three evaluated models, Random Forest demonstrated stronger overall prediction and group-level reliability in the completed analyses.

However, prediction performance varied across concrete conditions, and all models produced prediction errors. Very-high-strength concrete was particularly challenging.

Therefore, Random Forest is the preferred model among the evaluated models, but its predictions should not be treated as perfectly accurate measurements or as a replacement for laboratory testing.

Overall, this project demonstrated the importance of combining statistical analysis, machine learning, and model reliability evaluation when developing concrete strength prediction systems.

---

## 10. Project Files

The main project files are organized as follows:

- `data/` — Raw and processed datasets.
- `notebooks/` — Data analysis, statistical modelling, machine learning, and reliability analysis.
- `models/` — Saved machine learning models.
- `reports/` — Final scientific report and analysis outputs.
- `reports/figures/` — Project visualizations.
- `README.md` — Project overview and documentation.
- `requirements.txt` — Python dependencies.

## 11. Final Project Outcome

The project completed the following activities:

- Dataset understanding and preprocessing.
- Exploratory data analysis.
- Correlation analysis.
- Statistical modelling.
- Machine learning model development.
- Model evaluation and comparison.
- Residual analysis.
- Reliability analysis across concrete conditions.
- What-if experiments.
- Model limitations and recommendations.
- Final scientific reporting and GitHub documentation.

**Project Status: Completed**

### Correlation Analysis Visualization

![Correlation Heatmap](figures/correlation_heatmap.png)

### Machine Learning Prediction

![Actual vs Predicted](figures/random_forest_actual_vs_predicted.png)

### Residual Analysis

![Residual Analysis](figures/random_forest_residuals.png)

### Model Reliability

![Model Sensitivity](figures/task15_model_sensitivity.png)