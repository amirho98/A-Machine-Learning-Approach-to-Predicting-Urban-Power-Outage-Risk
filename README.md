# A Machine Learning Approach to Predicting Urban Power Outage Risk

A machine learning project focused on predicting urban power outage risk in New York City using publicly accessible data on weather conditions, electricity consumption, and historical outage complaints.

## Overview

This project investigates whether urban power outage risk can be accurately predicted using open datasets and interpretable machine learning methods. Using New York City as a case study, the project combines weather data, electricity demand, and historical 311 power outage complaints to build predictive models and explain the drivers of outage risk.

The study also evaluates how explainable AI methods, especially SHAP, can make outage risk predictions more transparent and useful for public-sector decision-making.

## Objectives

- Predict urban power outage risk using open public data
- Compare baseline and ensemble machine learning models
- Identify the most important features associated with outage risk
- Improve model transparency using SHAP explainability
- Support more interpretable and actionable urban resilience planning

## Dataset Sources

The project integrates multiple public datasets, including:

- NYC 311 complaints for outage-related events
- NOAA weather data for precipitation, wind, snow, and temperature variables
- Electricity consumption data for borough-level daily KWH demand

These datasets were cleaned, standardized, and merged using shared temporal and geographic fields.

## Features Used

The predictive pipeline uses the following features:

- TMIN — minimum temperature
- TMAX — maximum temperature
- TAVG — average temperature
- PRCP — precipitation
- SNOW — snowfall
- SNWD — snow depth
- AWND — average wind speed
- KWH — electricity consumption

## Labeling Strategy

The target variable is defined as:

- 1 = outage day
- 0 = non-outage day

Outage days were identified using keyword-based filtering of NYC 311 complaints related to power outages.

## Methodology

The workflow followed these main steps:

1. Collected public datasets on outages, weather, and electricity demand
2. Cleaned missing values and standardized formats
3. Created labels from outage complaint records
4. Engineered and selected relevant predictive features
5. Split the data into training and test sets using an 80/20 time-aware split
6. Trained and evaluated multiple machine learning models
7. Applied SHAP to explain model predictions and feature importance

## Models Used

- Decision Tree Classifier
- Random Forest Classifier
- Logistic Regression
- SHAP for model interpretability

## Results

The models achieved the following results:

### Decision Tree
- Accuracy: 95.8%
- Precision: 97.7%
- Recall: 93.6%
- F1 Score: 95.6%

### Random Forest
- Accuracy: 95.3%
- Precision: 96.7%
- Recall: 93.6%
- F1 Score: 95.1%

### Logistic Regression
- Accuracy: 87.3%
- Precision: 88.2%
- Recall: 85.8%
- F1 Score: 86.9%

Overall, Decision Tree and Random Forest showed strong predictive performance, while Logistic Regression served as a more interpretable baseline model.

## Explainability

SHAP was used to improve transparency and identify which features contributed most to outage risk predictions.

Key drivers highlighted by the analysis included:

- precipitation (PRCP)
- average wind speed (AWND)
- electricity demand (KWH)
- minimum temperature (TMIN)
- average temperature (TAVG)

The results suggest that outage risk is influenced by the interaction between weather stress and electricity demand rather than by isolated variables alone.

## Geospatial Analysis

The project also mapped predicted outage risk across New York City ZIP codes, identifying higher-risk areas in specific boroughs and demonstrating the value of spatially granular urban risk forecasting.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- SHAP
- Matplotlib
- Seaborn
- Geospatial visualization tools

## Repository Structure

.
├── data/
├── notebooks/
├── models/
├── outputs/
├── figures/
├── src/
├── README.md
└── requirements.txt

## Team

This project was developed collaboratively by:

- Amirhossein Ghaderi
- Rouyan Mohtashami
- Armin Salehi Khaneghah
- Kiyan Saghti Jalali

## Contributions

The team collaborated on research design, data collection, preprocessing, model development, model evaluation, interpretability analysis, geospatial analysis, and presentation of results.

## Future Improvements

- expand the analysis to additional cities
- test more advanced temporal and ensemble models
- integrate real-time data streams
- improve spatial resolution and forecasting granularity
- deploy the model in an interactive dashboard for decision support

## License

This project is intended for academic and educational purposes.
