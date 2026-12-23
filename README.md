# Warehouse Demand Forecasting

An end-to-end Machine Learning and MLOps project for forecasting product demand in a Warehouse Management System (WMS) using historical outbound merchandise data. The project uses XGBoost and LSTM models to support inventory planning and supply chain operations.

## Objectives

- Forecast future product demand using historical data.
- Capture seasonal patterns and demand fluctuations.
- Compare machine learning and deep learning forecasting models.
- Build a reproducible and scalable ML pipeline.

## Tech Stack

- **Programming:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, XGBoost
- **Deep Learning:** TensorFlow, Keras
- **Visualization:** Matplotlib
- **Experiment Tracking:** MLflow
- **Data Versioning:** DVC, DagsHub
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Testing:** Pytest

## Dataset

The dataset consists of historical warehouse outbound transactions containing:

- Transaction dates
- Product quantities
- Brand information
- Product hierarchies
- Product dimensions and weight

The data is aggregated into time series based on brand and product category combinations.

## Project Workflow

1. Data ingestion and preprocessing
2. Data cleaning, filtering, and aggregation
3. Time-series feature engineering
4. Chronological train-validation-test split
5. Model training and evaluation
6. Experiment tracking and model versioning
7. Containerization and automated testing

## Feature Engineering

- Lag features (1, 2, 7, 15, and 30 observations)
- Difference features
- Exponentially Weighted Moving Averages (EWMA)
- Cyclical calendar features
- Weekend and holiday indicators
- Seasonal and promotional event indicators

## Models

### XGBoost

A gradient-boosted regression model that uses historical and temporal features to forecast the next observation's outbound product quantity.

### LSTM

A recurrent neural network that uses a 30-observation lookback window to forecast the next seven observations. The model uses quantile loss to penalize underprediction more heavily than overprediction.

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Symmetric Mean Absolute Percentage Error (SMAPE)
- Prediction Bias
- R-squared (R²)

## MLOps

- **MLflow:** Experiment tracking and artifact logging.
- **DVC:** Dataset and model versioning.
- **Docker:** Reproducible execution environment.
- **GitHub Actions:** Automated testing and continuous integration.
- **Pytest:** Unit testing.
- **Makefile:** Workflow automation.

## Installation

Install the required dependencies:

​```bash
pip install -r requirements.txt
​```

Retrieve the dataset and versioned artifacts:

​```bash
dvc pull
​```

Explore the available commands:

​```bash
python main.py --help
​```

## Applications

- Demand forecasting
- Inventory management
- Supply chain planning
- Stock replenishment
- Warehouse resource allocation

## Future Improvements

- Hyperparameter optimization using Optuna
- Walk-forward time-series validation
- FastAPI-based model serving
- Interactive forecasting dashboard
- Cloud deployment
- Automated model monitoring and retraining