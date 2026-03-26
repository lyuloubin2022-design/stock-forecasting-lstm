# stock-forecasting-lstm
# Stock Price Forecasting and Natural Language Explanation Using LSTM and LLM

This repository contains a machine learning coursework project for next-day stock price forecasting using an LSTM model, together with a Large Language Model (LLM) explanation module. The system uses historical stock market data to predict the next trading day’s closing price and then generates a natural-language explanation of the predicted trend.

## Project Overview

The project is designed as an end-to-end pipeline with two main components:

- **LSTM forecasting model** for numerical next-day stock closing price prediction
- **LLM explanation module** for generating human-readable summaries of the prediction

The forecasting model learns from historical financial data, while the explanation layer improves interpretability by translating model outputs into natural language.

## Features

- Downloads historical stock data using Yahoo Finance
- Uses multivariate time-series input:
  - Open
  - High
  - Low
  - Close
  - Volume
  - 5-day moving average (MA5)
  - 10-day moving average (MA10)
  - Daily return
- Builds 30-day sequential windows for training
- Trains a two-layer LSTM model using PyTorch
- Evaluates prediction performance using:
  - MAE
  - RMSE
  - MAPE
- Predicts the next-day closing price
- Uses Gemini to generate a natural-language explanation of the forecast
- Produces training and prediction plots for report writing
