# House Price Prediction

## Project Screenshot

![House Price Prediction](BHP-website.png)


# 🏠 Real Estate Price Prediction

##  Project Overview

This project is an end-to-end **Real Estate Price Prediction** web application that predicts house prices based on features such as location, total square feet, number of bedrooms, and other property-related details.

The project covers the complete workflow of a Machine Learning application — from **data collection and preprocessing to model building and deployment through a Flask API and web interface**.

The project is divided into three major components:

### 1. Machine Learning Model

A machine learning model is developed using **Scikit-learn** and **Linear Regression** based on the Bangalore home prices dataset.

The model-building process covers several important Data Science concepts, including:

- Data loading and exploration
- Data cleaning and preprocessing
- Handling missing values
- Feature engineering
- Outlier detection and removal
- Dimensionality reduction
- K-Fold Cross Validation
- GridSearchCV for hyperparameter tuning
- Model evaluation
- Model training and prediction
- Saving the trained model for deployment

### 2. Flask Backend

A **Python Flask server** is developed to serve the trained machine learning model.

The Flask API:

- Receives property details from the frontend
- Processes the input data
- Loads the trained ML model
- Generates the predicted house price
- Returns the prediction to the frontend

### 3. Web Application

A simple and user-friendly website is developed using:

- HTML
- CSS
- JavaScript

Users can enter property details such as:

- Location
- Total square feet
- Number of bedrooms
- Number of bathrooms
- Other relevant property features

The website sends these details to the Flask server and displays the **predicted house price**.


## Dataset

The project uses the **Bangalore House Price Dataset** stored in the following CSV file:

`bengaluru_house_prices.csv`

The dataset contains information about residential properties in Bangalore, including:

- Location
- Total square feet
- Number of bedrooms (BHK)
- Number of bathrooms
- Price
- Availability
- Other property-related features

The CSV file is used for data cleaning, feature engineering, model training, and evaluation.

> Dataset Source: Kaggle

---

## 🛠️ Technologies & Tools Used

### Programming Language
- Python

### Data Science & Machine Learning
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

### Backend
- Python Flask
- REST API

### Frontend
- HTML
- CSS
- JavaScript

### Development Tools
- Jupyter Notebook
- Visual Studio Code
- PyCharm

### Machine Learning Algorithm
- Linear Regression

---

## 🔄 Project Workflow

```text
Dataset
   ↓
Data Cleaning & Preprocessing
   ↓
Exploratory Data Analysis
   ↓
Feature Engineering
   ↓
Outlier Detection & Removal
   ↓
Model Training
   ↓
Cross Validation & Hyperparameter Tuning
   ↓
Model Evaluation
   ↓
Save Trained Model
   ↓
Flask API
   ↓
HTML / CSS / JavaScript Website
   ↓
User Enters Property Details
   ↓
Predicted House Price