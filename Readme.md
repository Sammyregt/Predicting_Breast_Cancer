# Project 5 – Breast Cancer Prediction System

## Project Overview

You are required to develop a **Breast Cancer Prediction System** using a machine learning algorithm. The system predicts whether a tumor is **benign** or **malignant** based on selected features from the *Breast Cancer Wisconsin (Diagnostic)* dataset.

The dataset contains multiple numeric features computed from digitized images of fine needle aspirate (FNA) of breast masses. For this project, only the following features may be used:

- `radius_mean`  
- `texture_mean`  
- `perimeter_mean`  
- `area_mean`  
- `smoothness_mean`  
- `compactness_mean`  
- `concavity_mean`  
- `symmetry_mean`  
- `diagnosis` (target variable: Benign / Malignant)  

> 👉 To build the predictive model, select any five (5) input features from the recommended list above (excluding **diagnosis**, which is the output feature or target variable).

---

## PART A — Model Development

**File:** `model_development.py` or `model_building.ipynb`

You are required to:

- Load the Breast Cancer Wisconsin dataset  
- Perform data preprocessing, including:  
  - Handling missing values (if any)  
  - Feature selection  
  - Encoding the target variable (`diagnosis`)  
  - Feature scaling (mandatory for distance-based models)  

- Implement any one of the following machine learning algorithms:  
  - Logistic Regression  
  - LightGBM  
  - Support Vector Machine (SVM)  
  - Neural Networks  
  - K-Nearest Neighbours (KNN)  
  - Naïve Bayes  

- Train the model using the dataset  
- Evaluate the model using appropriate classification metrics:  
  - Accuracy  
  - Precision  
  - Recall  
  - F1-score  

- Save the trained model to disk using an appropriate method (e.g., Joblib or Pickle)  
- Demonstrate that the saved model can be reloaded and used for prediction without retraining  

> **Note:** This system is strictly for educational purposes and must not be presented as a medical diagnostic tool.

---

## PART B — Web GUI Application

**Files:** `app.py` and `index.html` (if applicable)

Develop a simple Web-based Graphical User Interface (GUI) that:

- Loads the saved trained classification model  
- Allows users to input tumor feature values  
- Passes the input data to the model  
- Displays the prediction result (**Benign** or **Malignant**)  

---

## Permitted Technologies / Stack

- Flask + HTML/CSS  
- Streamlit  
- FastAPI  
- Django (not recommended)  
- Gradio  

---

## PART C — GitHub Submission

Upload the entire project to GitHub using the structure below:

/BreastCancer_Project_yourName_matricNo/
|
|- app.py
|- requirements.txt
|
|- /model/
| |- model_building.ipynb
| |- breast_cancer_model.pkl
|
|- /static/
| |- style.css (optional, if applicable)
|
|- /templates/
|- index.html (if applicable)


---

## PART D — Deployment Instructions

Deploy the Web GUI using any one of the following platforms:

- Render.com  
- PythonAnywhere.com  
- Streamlit Cloud  
- Vercel  
