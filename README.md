# Customer Churn Prediction

Kaggle Playground Series S6E3 solution using a stacking ensemble of gradient boosting models.

## Competition Overview
- **Goal**: Predict customer churn probability
- **Metric**: AUC-ROC
- **Data**: Synthetic data generated from IBM Telco Customer Churn dataset (~594k train, ~255k test)

## Notebooks

### 01_research_and_data
- Competition overview and domain research
- Loads competition and original IBM datasets
- Data comparison analysis

### 02_eda
- Exploratory data analysis with visualizations
- Target distribution (22.5% churn rate)
- Feature distributions and correlations
- Churn rate analysis by categorical features

### 03_data_preparation
- Feature engineering (21 new features including tenure bins, service counts, risk flags)
- Data preprocessing and label encoding
- Train/validation split (90/10)

### 04_model_training
- 5-fold CV stacking ensemble
- Base models: LightGBM, XGBoost, CatBoost
- Meta-learner: Logistic Regression
- Validation AUC: ~0.917

### 05_predictions
- Data augmentation with original IBM dataset
- Enhanced feature engineering (65+ features)
- 6-model stacking: LightGBM, XGBoost, CatBoost, RandomForest, ExtraTrees, HistGradientBoosting
- Optimized blending weights
- Streaming prediction capability
- Generates `submission.csv`

## Key Findings
- High churn indicators: month-to-month contracts, fiber optic, electronic check, no tech support
- Tenure negatively correlates with churn
- Protective factors: long-term contracts, security bundles, family status
