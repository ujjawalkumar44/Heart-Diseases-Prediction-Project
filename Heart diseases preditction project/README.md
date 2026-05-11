# 🫀 CardioCare - Heart Disease Prediction App

CardioCare is an interactive, machine learning-powered web application built with Streamlit. It uses a K-Nearest Neighbors (KNN) model to evaluate clinical metrics and predict a patient's risk of having heart disease.

![CardioCare](https://img.shields.io/badge/App-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit)
![Machine Learning](https://img.shields.io/badge/Model-Scikit_Learn-F7931E?style=for-the-badge&logo=scikit-learn)
![Python](https://img.shields.io/badge/Language-Python_3-3776AB?style=for-the-badge&logo=python)

## ✨ Features

- **Real-Time Predictions**: Input 11 essential clinical metrics to instantly see heart disease risk probability.
- **Confidence Score**: The model doesn't just say "Yes" or "No"—it provides a probability percentage showing how confident it is in the prediction.
- **Personalized Health Insights**: Dynamically generates medical advice and insights based on the specific inputs (e.g., suggestions for managing high blood pressure or cholesterol).
- **Beautiful UI**: Modern, responsive dashboard design with interactive widgets, expanders, and informative tooltips.

## 🛠️ Technology Stack

- **Frontend/UI**: [Streamlit](https://streamlit.io/)
- **Data Manipulation**: Pandas, NumPy
- **Machine Learning**: Scikit-Learn (K-Nearest Neighbors Classifier)
- **Model Serialization**: Joblib

## 🗂️ Project Structure

```text
📁 Heart diseases prediction project/
│
├── Heart_app.py           # The main Streamlit application script
├── KNN_Heart_Model.pkl    # Pre-trained KNN model
├── heart_scaler.pkl       # Fitted StandardScaler for data normalization
├── heart_columns.pkl      # Expected one-hot encoded columns schema
└── README.md              # Project documentation
```

## ⚙️ Prerequisites

To run this application locally, you'll need Python installed and the following libraries:

```bash
pip install streamlit pandas numpy scikit-learn joblib
```

## 🚀 How to Run the App

1. Open your terminal or command prompt.
2. Navigate to the project directory:
   ```bash
   cd "path/to/Heart diseases preditction project"
   ```
3. Run the Streamlit application:
   ```bash
   streamlit run Heart_app.py
   ```
4. A browser window should automatically open pointing to `http://localhost:8501`. If it doesn't, you can manually click the link provided in the terminal.

## 🩺 Clinical Metrics Used

The model uses the following 11 inputs to evaluate risk:
1. **Age**: Patient's age in years
2. **Sex**: Male or Female
3. **Chest Pain Type**: ATA (Atypical Angina), NAP (Non-Anginal Pain), TA (Typical Angina), ASY (Asymptomatic)
4. **Resting BP**: Resting blood pressure (mm Hg)
5. **Cholesterol**: Serum cholesterol (mg/dL)
6. **Fasting Blood Sugar**: Whether fasting blood sugar is > 120 mg/dL
7. **Resting ECG**: Resting electrocardiogram results (Normal, ST, LVH)
8. **Max Heart Rate**: Maximum heart rate achieved during exercise
9. **Exercise Angina**: Exercise-induced angina (Yes/No)
10. **ST Depression (Oldpeak)**: ST depression induced by exercise relative to rest
11. **ST Slope**: The slope of the peak exercise ST segment (Up, Flat, Down)

## ⚠️ Disclaimer

This application is designed for educational and informational purposes only. The predictions and health insights provided are based on statistical machine learning models and **do not** substitute professional medical advice, diagnosis, or treatment. Always seek the advice of your physician or other qualified health provider with any questions you may have regarding a medical condition.

---
*Developed by Akarsh*
