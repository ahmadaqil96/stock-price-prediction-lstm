# Stock Price Prediction Using LSTM

A time-series forecasting project that predicts stock prices using a 
Long Short-Term Memory (LSTM) neural network, developed as a case study 
for ISC747 - Optimization with Nature Inspired Computing at UiTM.

## Overview
This project builds and trains an LSTM model to predict stock closing prices
based on historical data. The model learns temporal patterns in stock price
movements to forecast future values.

## Results
The model generates predictions against actual stock prices, visualised
through comparative plots of actual vs predicted closing prices.

## Methodology
- Loaded and cleaned historical stock price CSV data
- Scaled data using MinMaxScaler for better model convergence
- Created time-series sequences with a lookback window of 10 steps
- Split data 80/20 for training and testing (no shuffle to preserve order)
- Built a 2-layer LSTM model with Dropout regularisation
- Evaluated using Mean Squared Error (MSE) loss

## Model Architecture
- LSTM layer (50 units, return sequences)
- Dropout (0.2)
- LSTM layer (50 units)
- Dropout (0.2)
- Dense output layer (1 unit)

## Tools & Libraries
- Python, TensorFlow, Keras
- Pandas, NumPy
- Scikit-learn (MinMaxScaler)
- Matplotlib

## Author
Ahmad Aqil bin Ahmad 'Azam
Master of Data Science, UiTM (2025)
[LinkedIn](https://linkedin.com/in/ahmad-aqil-655a42231)
