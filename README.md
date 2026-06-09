# Heart Disease Prediction System

## Project Overview

This project is a Machine Learning-based Heart Disease Prediction System that predicts whether a patient is likely to have heart disease based on various medical attributes.

The project includes complete data preprocessing, exploratory data analysis (EDA), feature engineering, model training, model evaluation, and a Streamlit web application for real-time predictions.

---

## Features

* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Feature Selection
* Data Standardization
* Multiple Machine Learning Models Comparison
* Streamlit Web Application
* Real-Time Heart Disease Prediction

---

## Machine Learning Algorithms Used

The following classification algorithms were trained and evaluated:

1. Logistic Regression
2. Gaussian Naive Bayes
3. Decision Tree Classifier
4. Support Vector Machine (SVM)
5. K-Nearest Neighbors (KNN)

After comparing model performance, the best-performing model was selected for deployment.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn
* Streamlit
* Pickle

---

## Project Structure

Heart-Disease-Prediction/

├── app.py

├── knn.pkl

├── scaler.pkl

├── columns.pkl

├── heart_disease.csv

├── requirements.txt

├── README.md

└── Heart_Disease_Prediction.ipynb

---

## How to Run the Project

### Step 1: Clone the Repository

git clone https://github.com/abuxdayo42/Heart-Disease-Prediction

### Step 2: Move into the Project Directory

cd Heart-Disease-Prediction

### Step 3: Install Dependencies

pip install -r requirements.txt

### Step 4: Run the Application

python -m streamlit run app.py

---

## Dataset

The project uses a Heart Disease dataset containing patient medical information such as:

* Age
* Sex
* Chest Pain Type
* Blood Pressure
* Cholesterol
* Fasting Blood Sugar
* Maximum Heart Rate
* Exercise Induced Angina
* ST Depression
* And other medical features

---

## Model Files

* knn.pkl → Trained Machine Learning Model
* scaler.pkl → Feature Scaling Object
* columns.pkl → Feature Structure Used During Training

---

## Future Improvements

* Deploy on Streamlit Cloud
* Add More Classification Models
* Improve User Interface
* Add Model Explainability Features
* Integrate with Cloud Services

---

## Author

Allah Bux

Artificial Intelligence Student

Machine Learning and Data Science Enthusiast
