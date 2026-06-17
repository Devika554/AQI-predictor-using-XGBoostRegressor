# AQI Prediction Using Machine Learning

## Overview

Air pollution is a major environmental and public health concern. The objective of this project is to predict the Air Quality Index (AQI) using pollutant concentration data and machine learning techniques.

The project uses historical air quality data, performs data cleaning and preprocessing, and trains an XGBoost regression model to estimate AQI values from pollutant measurements. It also integrates with the OpenWeather Air Pollution API to generate AQI predictions for real-world locations.

---

## Dataset

The dataset contains air quality measurements collected from multiple Indian cities. The following pollutant features were used:

* PM2.5
* PM10
* NO2
* CO
* O3

Target Variable:

* AQI (Air Quality Index)

---

## Data Preprocessing

Several preprocessing steps were performed before training:

1. Removed AQI values outside the range of 0–300.
2. Replaced zero values with missing values because sensor readings of zero often indicate unavailable data.
3. Removed rows containing excessive missing values.
4. Dropped records where AQI was unavailable.
5. Used KNN Imputation to fill missing pollutant values.
6. Standardized features using StandardScaler.

---

## Model Used

The model used in this project is XGBoost Regressor.

XGBoost was selected because it performs well on tabular datasets and can capture complex relationships between pollutant concentrations and AQI values.

---

## Model Evaluation

The model was evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score

Results:

* MAE: 18.46
* MSE: 729.95
* R² Score: 0.8024

These results indicate that the model can explain approximately 80% of the variation in AQI values.

---

## Real-Time AQI Prediction

The project uses the OpenWeather API to:

1. Convert a city name into geographical coordinates.
2. Retrieve current air pollution measurements.
3. Process the pollutant values.
4. Predict AQI using the trained machine learning model.

Example locations tested:

* Kochi
* Aluva
* Delhi

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* Matplotlib
* OpenWeather API

---

## Future Improvements

* Include weather parameters such as temperature, humidity, and wind speed.
* Train using data from additional cities.
* Perform hyperparameter tuning.
* Develop a web application for public use.
* Add AQI category prediction (Good, Moderate, Poor, etc.).

---

## Conclusion

This project demonstrates how machine learning can be used to estimate AQI from pollutant concentrations. By combining data preprocessing, feature engineering, and XGBoost regression, the model is able to provide reasonably accurate AQI predictions and can be extended further for real-time environmental monitoring applications.
