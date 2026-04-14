Crop Production Prediction in India Using Deep Neural Networks

Project Overview

This project develops a machine learning model to predict agricultural crop production levels in India using a Deep Neural Network (DNN). The model analyzes weather and crop-related data to classify production into two categories: High or Low.

Agricultural production depends heavily on environmental factors such as temperature, rainfall, and humidity. Predicting production levels in advance can help improve planning, reduce losses, and support better decision-making in agriculture.

Problem Statement

Agricultural systems often face operational challenges that reduce efficiency and increase risk. These include:

Delayed procurement and distribution
Inefficient storage infrastructure
Lack of predictive production planning
Crop deterioration due to environmental conditions

The goal of this project is to build a predictive model capable of classifying crop production levels based on historical agricultural and weather data.

Objectives
Integrate crop production and weather datasets
Perform data preprocessing and feature engineering
Train a Deep Neural Network classification model
Evaluate model performance using standard metrics
Demonstrate the application of machine learning in agriculture
Dataset Description

The dataset combines agricultural production data with environmental and weather-related variables.

Input Data Sources
Crop production statistics (state-wise and crop-wise)
Weather data (temperature, rainfall, humidity)
Environmental indicators
Geographic identifiers
Features Used
production — Total crop production
area — Cultivation area
yield — Production per unit area
temperature — Average temperature
precip — Rainfall
humidity — Humidity level
wind_speed — Wind speed
pressure — Air pressure
Target Variable
High Production (1) — Production greater than or equal to the median
Low Production (0) — Production less than the median
Methodology

The project follows a structured machine learning workflow.

1. Data Collection

Data was collected from crop production records and regional weather datasets.

2. Data Cleaning
Removed duplicate records
Handled missing values
Standardized naming conventions
3. Feature Engineering
Created a derived feature called yield (production divided by area)
Generated the binary target variable
4. Data Integration

Crop and weather datasets were merged using common identifiers.

5. Data Normalization

All numerical features were scaled using StandardScaler to improve model training efficiency.

6. Train-Test Split
Training set: 80 percent
Testing set: 20 percent
Model Architecture

The classification model is implemented using a Deep Neural Network.

Architecture:

Input Layer: 10 features
Dense Layer: 32 neurons with ReLU activation
Dense Layer: 16 neurons with ReLU activation
Dropout Layer: 0.3
Output Layer: 1 neuron with Sigmoid activation
Model Training

Optimizer: Adam
Loss Function: Binary Crossentropy
Epochs: 100
Batch Size: 16
Early Stopping: Enabled

Model Performance

Final Accuracy: 94.44 percent

Evaluation Metrics:

Precision: 0.94
Recall: 0.94
F1 Score: 0.94
Accuracy: 0.94

The model shows balanced performance across both production categories with minimal prediction errors.

Challenges and Limitations
Limited weather data availability for some regions
Incomplete alignment of data across years
Regional variability in agricultural data quality
Applications

This system can be applied in the following areas:

Agricultural production planning
Climate impact analysis
Resource allocation and irrigation management
Risk assessment for low-yield scenarios
Policy and decision support systems
Technologies Used
Python
TensorFlow / Keras
NumPy
Pandas
Scikit-learn
Matplotlib
Deep Learning
