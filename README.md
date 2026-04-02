## Laptop Price Predictor
- A Machine Learning web application that predicts the price of a laptop based on its hardware configuration such as RAM, CPU, GPU, storage, screen resolution, and other specifications.
- The application provides an interactive interface for users to select laptop features and instantly receive a predicted price.

## Project Structure
LAPTOP-PRICE-PREDICTOR
│
├── Dataset
│   └── laptop_data.csv
│
├── Model
│   ├── df.pkl
│   └── pipe.pkl
│
├── Notebook
│   └── Laptop_Price_Predict.ipynb
│
├── app.py
├── requirements.txt
└── .gitignore



## Features
- Interactive UI for selecting laptop specifications
- Real-time price prediction
- Machine learning pipeline for feature preprocessing and prediction
- Support for multiple laptop brands and configurations
- Automatic calculation of screen PPI (Pixels Per Inch) from resolution and screen size

## Technologies Used
- Python
- Pandas
- NumPy
- scikit-learn
- Streamlit


## Machine Learning Workflow
- Data Collection and Cleaning
- Feature Engineering (RAM, Storage, GPU, CPU, PPI etc.)
- Data Preprocessing using Pipeline
- Model Training 
- Model Serialization using Pickle
- Interface using Streamlit


## Input Features

## The model predicts price based on:
- Brand
- Laptop Type
- RAM
- Weight
- Touchscreen Support
- IPS Display
- Screen Size
- Screen Resolution
- CPU Brand
- HDD Storage
- SSD Storage
- GPU Brand
- Operating System

- 
