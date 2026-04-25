---
title: Diabetes Risk Predictor
emoji: 🩺
colorFrom: red
colorTo: pink
sdk: gradio
sdk_version: 6.13.0
app_file: app.py
pinned: false
---

# 🩺 Diabetes Risk Predictor

A machine learning web app that predicts the risk of diabetes based on clinical input features. Built with a tuned Random Forest classifier trained on the Pima Indians Diabetes Dataset.

## How It Works

Adjust the sliders to match a patient's clinical measurements and the model instantly returns a prediction (Diabetic / Not Diabetic) along with the probability score.

## Input Features

| Feature | Description | Range |
|---|---|---|
| Pregnancies | Number of times pregnant | 0 – 17 |
| Glucose | Plasma glucose concentration (mg/dL) | 44 – 199 |
| Blood Pressure | Diastolic blood pressure (mm Hg) | 24 – 122 |
| Skin Thickness | Triceps skinfold thickness (mm) | 7 – 63 |
| Insulin | 2-Hour serum insulin (μU/mL) | 14 – 846 |
| BMI | Body mass index (kg/m²) | 18.2 – 67.1 |
| Diabetes Pedigree Function | Genetic risk score | 0.08 – 2.42 |
| Age | Age in years | 21 – 81 |

## Output

- **Prediction**: Diabetic 🔴 or Not Diabetic 🟢
- **Probability**: Model confidence score as a percentage

## Model

- Algorithm: Random Forest Classifier (tuned)
- Dataset: Pima Indians Diabetes Dataset
- Threshold: 0.5 probability for positive classification

## Tech Stack

- Python
- scikit-learn
- Gradio
- NumPy / Pandas
