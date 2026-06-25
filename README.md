# Stock Price Prediction with XGBoost and Streamlit

This project demonstrates how to build a stock price prediction model using an XGBoost Regressor and deploy it as an interactive web application using Streamlit. The model is trained on historical stock data to predict future closing prices.

## Features

- **Data Fetching**: Fetches historical stock data from Yahoo Finance using the `yfinance` library.
- **Feature Engineering**: Creates several technical analysis features, including:
  - Daily Returns
  - Simple Moving Averages (SMA)
  - Volatility (rolling standard deviation of daily returns)
- **Model Training**: Trains an XGBoost regression model to predict the next day's closing price based on the engineered features.
- **Model Evaluation**: Evaluates the model's performance using metrics like Mean Absolute Error (MAE), Mean Squared Error (MSE), and R-squared (R²).
- **Interactive Web App**: A Streamlit application that allows users to:
  - Enter any valid stock ticker.
  - Select the number of future days to predict.
  - View historical data and the predicted prices on an interactive chart.

## How It Works

The project consists of two main parts contained within a single Python script (`python.py`):

1.  **Model Training Script**:
    - Downloads historical data for a predefined stock (e.g., 'AAPL').
    - Preprocesses the data and engineers features.
    - Splits the data chronologically into training and testing sets.
    - Trains an `XGBoost Regressor` model.
    - Saves the trained model to a file named `xgb_stock_predictor.pkl`.

2.  **Streamlit Web Application**:
    - The latter part of the script is designed to be run as a Streamlit app (`streamlit_app.py`).
    - It loads the pre-trained `xgb_stock_predictor.pkl` model.
    - It provides a web interface where a user can input a stock ticker.
    - It fetches the latest data for the chosen stock, creates the required features, and makes predictions for the specified number of future days.
    - **Note**: The multi-day prediction is a simplified simulation. It predicts one day at a time and uses that prediction to approximate the features for the next day. This is for demonstration purposes and may not be highly accurate for long-term forecasting.

## Installation

1.  **Clone the repository or download the files.**

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required Python libraries:**
    ```bash
    pip install yfinance pandas numpy scikit-learn xgboost matplotlib joblib streamlit
    ```

## Usage

The process involves two steps: training the model and then running the web application.

### Step 1: Train the Model

The `python.py` script contains a section for training. The `%%writefile streamlit_app.py` magic command is typically for notebooks. To run this locally, you should separate the Streamlit app code into its own `streamlit_app.py` file.

1.  Run the training part of the script. This will download data, train the model, and save `xgb_stock_predictor.pkl`.
    ```bash
    python python.py
    ```
    *(Note: You may need to comment out or remove the Streamlit part of the script for this step if you haven't separated the files yet.)*

### Step 2: Run the Streamlit Web App

1.  Ensure the `streamlit_app.py` file and the `xgb_stock_predictor.pkl` model file are in the same directory.

2.  Launch the Streamlit application from your terminal:
    ```bash
    streamlit run streamlit_app.py
    ```

3.  Your web browser will open with the interactive dashboard, ready for you to enter a stock ticker and see predictions.

---

**Disclaimer**: This project is for educational purposes only and should not be considered financial advice. Stock market prediction is inherently complex and risky.
