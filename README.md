# Diabetes Prediction Using Machine Learning

## Project Overview

This project predicts whether a patient is diabetic or non-diabetic based on medical parameters using Machine Learning. The model is trained on patient health data and deployed using Flask to provide predictions through a user-friendly web interface.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Flask
* HTML
* CSS

## Machine Learning Algorithm

* Random Forest Classifier

## Features

* Data preprocessing
* Missing value handling using SimpleImputer
* Feature scaling using StandardScaler
* Machine learning prediction
* Web-based user interface using Flask

## Input Features

The model uses the following patient information:

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

## Project Structure

Diabetes_prediction/

├── templates/

├── app.py

├── main.py

├── diabetes_model.pkl

├── scaler.pkl

├── imputer.pkl

└── README.md

## How to Run the Project

1. Clone the repository

git clone https://github.com/VeenaV-31/diabetes_prediction.git

2. Install dependencies

pip install -r requirements.txt

3. Run the Flask application

python app.py

4. Open the application in your browser and enter patient details to get predictions.

## Future Improvements

* Improve model accuracy using hyperparameter tuning.
* Add more visualizations and reports.
* Deploy the application to a cloud platform.
* Add user authentication and prediction history.

## Author

Veena Chudagund

BCA Graduate | Aspiring Data Scientist
