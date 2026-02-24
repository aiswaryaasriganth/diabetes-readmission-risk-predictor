# ReDiaSafe – Diabetes Readmission Risk Predictor

ReDiaSafe is a machine learning–based predictive system designed to identify the risk of 30-day hospital readmission among diabetic patients. The system helps healthcare providers take proactive, data-driven decisions to improve patient outcomes and reduce healthcare costs.

## Problem Statement

Hospital readmissions among diabetic patients significantly increase treatment costs and indicate gaps in post-discharge care. Existing predictive tools often lack precision and actionable insights tailored to individual patients.

ReDiaSafe addresses this by using advanced machine learning models to generate accurate risk predictions and personalized healthcare recommendations.

## Key Features

- Predicts 30-day hospital readmission risk
- Categorizes patients into:
  - Low Risk
  - Moderate Risk
  - High Risk
- Uses LightGBM for high predictive performance
- Provides personalized healthcare recommendations
- Web-based dashboard interface
- Designed with secure patient data handling in mind

## Tech Stack

- Python
- LightGBM
- Scikit-learn
- Pandas
- NumPy
- Flask
- MongoDB

## System Architecture Overview

1. Data Collection & Preprocessing  
2. Feature Engineering  
3. Model Training using LightGBM  
4. Risk Classification  
5. Personalized Recommendation Generation  
6. Web Interface for Healthcare Providers  

## Model Performance

Model performance was validated using standard machine learning evaluation metrics to ensure reliability and robustness.

## How to Run the Project

- git clone https://github.com/aiswaryaasriganth/diabetes-readmission-risk-predictor.git
- cd diabetes-readmission-risk-predictor
- pip install -r requirements.txt
- python app.py

## Future Enhancements

- Deploy on cloud infrastructure (AWS / Azure)
- Add Explainable AI (SHAP analysis)
- Integrate with hospital EMR systems
- Implement model bias auditing
- Dockerize the application
