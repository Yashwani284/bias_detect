# bias_detect
# Bias Audit of a Hiring Algorithm

## Project Overview

This project focuses on identifying, measuring, and reducing demographic bias in a machine learning-based hiring prediction system.

Machine learning models can sometimes produce unfair outcomes for different demographic groups. The purpose of this project is to evaluate whether a hiring classifier treats groups fairly and explore techniques to improve its fairness.

The project uses a **Random Forest Classifier** for hiring predictions, **IBM AI Fairness 360 (AIF360)** to audit and mitigate bias, and **SHAP** to explain individual model predictions.

## Objectives

- Build a machine learning model to predict hiring decisions.
- Identify potential demographic bias in model predictions.
- Measure fairness using Demographic Parity and Equalized Odds.
- Apply bias mitigation techniques.
- Explain individual predictions using SHAP.
- Compare fairness before and after mitigation.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- IBM AI Fairness 360 (AIF360)
- SHAP
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Project Workflow

1. **Data Loading:** Load the recruitment dataset.
2. **Data Preprocessing:** Handle missing values and prepare features for model training.
3. **Data Splitting:** Divide the dataset into training, validation, and testing sets.
4. **Model Training:** Train a Random Forest Classifier to predict hiring decisions.
5. **Bias Detection:** Evaluate demographic differences in model outcomes using AIF360.
6. **Fairness Evaluation:** Measure Demographic Parity and Equalized Odds.
7. **Bias Mitigation:** Apply Reweighing and Equalized Odds Post-processing.
8. **Model Explanation:** Use SHAP to understand how different features contribute to individual predictions.

## Fairness Metrics

### 1. Demographic Parity

Measures whether different demographic groups receive positive predictions at approximately equal rates.

A difference between selection rates may indicate potential demographic disparity.

### 2. Equalized Odds

Evaluates whether the model has similar:

- True Positive Rates (TPR)
- False Positive Rates (FPR)

across demographic groups.

## Bias Mitigation Techniques

### 1. Reweighing

A pre-processing technique that assigns different weights to training samples to reduce bias associated with demographic groups and outcome labels.

### 2. Equalized Odds Post-processing

A post-processing technique that adjusts model predictions to improve equality of true positive and false positive rates across groups.

## Explainable AI with SHAP

SHAP (SHapley Additive exPlanations) helps explain how individual features influence a model's prediction.

It helps identify which features contribute positively or negatively to a hiring prediction, making model decisions easier to interpret.

## Expected Outcomes

- Identification of potential demographic disparities.
- Fairness evaluation before mitigation.
- Application of bias mitigation techniques.
- Comparison of fairness metrics after mitigation.
- Explanation of individual hiring predictions using SHAP.

## Important Note

Improving fairness metrics does not automatically guarantee that a hiring system is completely fair. Fairness techniques can involve trade-offs with predictive performance, and results depend on the dataset, selected demographic groups, and evaluation methodology.

This project is an educational demonstration of algorithmic fairness and responsible AI. It should not be used as the sole basis for real-world hiring decisions.

## Author

**[Your Name]**

## License

This project is intended for educational and research purposes.
