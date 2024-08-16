Creating a comprehensive documentation for your trading bot involves detailing every part of the system, including the setup, components, usage, and any other important information. Here's an outline of what a complete documentation could look like:

---

# EVIL2ROOT AI Trading Bot Documentation

## Table of Contents

1. [Introduction](#introduction)
2. [Features](#features)
3. [System Requirements](#system-requirements)
4. [Installation](#installation)
5. [Configuration](#configuration)
6. [Components](#components)
    - [Data Manager](#data-manager)
    - [Trading Bot](#trading-bot)
    - [Model Trainer](#model-trainer)
    - [Telegram Bot](#telegram-bot)
    - [Web Interface](#web-interface)
7. [Usage](#usage)
    - [Running the Bot](#running-the-bot)
    - [Training Models](#training-models)
    - [Real-Time Scanning](#real-time-scanning)
    - [Backtesting](#backtesting)
    - [Sentiment Analysis](#sentiment-analysis)
8. [Logging](#logging)
9. [Extending the Bot](#extending-the-bot)
10. [Troubleshooting](#troubleshooting)
11. [License](#license)

---

## Introduction

The EVIL2ROOT AI Trading Bot is an automated trading system designed to interact with various financial markets, including stocks, forex, and cryptocurrencies. The bot leverages machine learning models, real-time data analysis, and sentiment analysis to make informed trading decisions.

## Features

- Supports multiple asset classes: Stocks, Forex, and Cryptocurrencies.
- Utilizes machine learning models for price prediction, risk management, and trading strategy execution.
- Integrates with Telegram for real-time notifications.
- Includes a web interface for monitoring bot status, performance metrics, and trade signals.
- Backtesting capabilities to evaluate trading strategies on historical data.
- Sentiment analysis based on news headlines.

## System Requirements

- **Operating System**: Ubuntu 20.04+ / Windows 10+ / macOS 10.15+
- **Python Version**: 3.8+
- **Libraries**: TensorFlow, Keras, PyTorch, Scikit-learn, yFinance, Flask, Schedule, etc.
- **GPU**: Optional but recommended for training large models (requires CUDA-compatible GPU and drivers).

## Installation

1. **Clone the Repository**:
    ```bash
    git clone https://github.com/EpicSanDev/EVIL2ROOT_AI.git
    cd EVIL2ROOT_AI
    ```

2. **Create a Virtual Environment**:
    ```bash
    python3 -m venv env
    source env/bin/activate  # On Windows use `env\Scripts\activate`
    ```

3. **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

4. **Set Up Environment Variables**:
    - Ensure that you have your `TELEGRAM_API_KEY` and any other required API keys set in your environment.

## Configuration

- **Symbols**: Define the symbols for stocks, forex, and cryptocurrencies in the `run.py` file.
- **Data Storage**: Market data is stored in `market_data.csv`, and cleaned data is stored in `market_data_cleaned_auto.csv`.
- **Model Storage**: Models are saved and loaded from the `models/` directory.

## Components

### Data Manager

**File**: `data_manager.py`

Manages the downloading, updating, and cleaning of market data. This component ensures that the bot always has the latest market information.

- **Functions**:
  - `get_initial_data(symbol)`: Downloads historical data for a given symbol.
  - `update_data()`: Periodically updates the market data with the latest information.

### Trading Bot

**File**: `trading.py`

The core of the system, responsible for executing trades, running the models, and making decisions based on the output of the models.

- **Functions**:
  - `execute_trades()`: Executes trades based on the output of the models.
  - `combine_signals()`: Combines the signals from various models to make a final trading decision.
  - `run_backtest()`: Runs backtesting on historical data to evaluate trading strategies.

### Model Trainer

**File**: `model_trainer.py`

Handles the training, saving, and loading of machine learning models used by the bot.

- **Functions**:
  - `train_all_models()`: Trains all models on the available data.
  - `train_single_model()`: Trains a single model for a specific symbol.
  - `save_models()`: Saves the trained models to disk.
  - `load_models()`: Loads pre-trained models from disk.

### Telegram Bot

**File**: `telegram_bot.py`

Sends real-time notifications about the bot's activities, including model training status, trade execution, and errors.

- **Functions**:
  - `send_message(message)`: Sends a message to a configured Telegram chat.

### Web Interface

**File**: `routes.py`

Provides a web-based interface to monitor the bot's performance, including CPU/GPU usage, trade signals, and model performance.

- **Endpoints**:
  - `/dashboard`: Displays real-time performance metrics and trade signals.
  - `/bot_status`: Shows the current status of the trading bot.

## Usage

### Running the Bot

To start the trading bot with real-time data and the web interface, run:
```bash
python run.py
```

### Training Models

Models can be trained either at startup or manually by invoking the training functions in the `ModelTrainer` class. Pre-trained models are loaded automatically if they exist.

### Real-Time Scanning

The bot continuously scans the market for trading opportunities based on the trained models and the latest data. Trades are executed automatically based on the decision logic.

### Backtesting

To evaluate the performance of your trading strategies, use the backtesting functionality:
```python
trading_bot.run_backtest('market_data_cleaned_auto.csv')
```

### Sentiment Analysis

The bot can analyze news headlines to gauge market sentiment:
```python
sentiments = trading_bot.run_sentiment_analysis(["Tech stocks rally on strong earnings"])
```

## Logging

Logs are saved to `trading_bot.log`, capturing all important events, including errors, model training progress, and trade executions. You can monitor the logs in real-time for debugging or auditing purposes.

## Extending the Bot

### Adding New Models

To add a new model, create a new class in the `models` directory, and update the `TradingBot` and `ModelTrainer` classes to integrate the new model.

### Adding New Features

- **Web Interface**: Extend the Flask routes in `routes.py` to add new features to the web dashboard.
- **Custom Indicators**: Add custom indicators in the `IndicatorManagementModel` class for more advanced signal generation.

## Troubleshooting

### Common Issues

- **GPU Not Detected**: Ensure CUDA and cuDNN are installed correctly and the environment variables are set.
- **Data Download Errors**: Verify that your internet connection is stable and that yFinance is accessible.
- **Model Training Failures**: Check the logs for specific errors, which could relate to data quality or configuration issues.

## License

This project is licensed under the MIT License. See the `LICENSE` file for more details.

---

This documentation provides a thorough overview of the bot's capabilities and how to use and extend it. Depending on your needs, you might want to add more details or specific examples to further clarify certain aspects.
