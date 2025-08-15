Starbucks Stock Price Prediction
📌 Project Overview

This project predicts Starbucks (SBUX) stock prices using historical data and time-series forecasting techniques. We apply the ARIMA (Auto-Regressive Integrated Moving Average) model to identify trends and relationships between features like Open, High, Low, Close, and Volume.
The goal is to build a robust forecasting tool to assist investors, analysts, and businesses in making informed decisions. Model performance is evaluated using Mean Squared Error (MSE).

📂 Dataset

Source: Daily historical Starbucks stock data (June 26, 1992 – October 1, 2021)
Key Features:

Open: Opening price per day

High: Highest price per day

Low: Lowest price per day

Close: Closing price per day

Volume: Number of shares traded

Corporate actions: Dividends, stock splits (no activity in this dataset)

Preprocessing Steps:

Converted Date column to datetime and set as index

Checked and handled missing values

Resampled daily data to monthly averages

Normalized selected features for consistency

Created derived time-based features (e.g., moving averages)

🔍 Exploratory Data Analysis (EDA)

Correlation Analysis: Strong positive correlation between Open, High, Low, and Close; weak correlation with Volume.

Trend Analysis: Long-term upward trend with volatility during economic downturns.

Visualizations: Line plots for price evolution, scatter plots for Volume vs. Close, correlation heatmaps.

⚙️ Model Implementation

Model Used: ARIMA (p=1, d=1, q=1)
Approach:

80% training (2016–early 2020), 20% testing (early 2020–2022)

Rolling forecast to update predictions with latest data

Monthly resampling to smooth noise

Evaluation Metric:

Mean Squared Error (MSE): 2.096 → Indicates high prediction accuracy

📊 Results

The ARIMA model effectively captured broad trends in stock prices.

Predictions closely matched actual values on the test set.

Strong performance for trend forecasting, but limited in short-term volatility prediction.

🚀 Future Improvements

Integrate SARIMAX with external variables (economic indicators, sentiment analysis)

Experiment with LSTM and Prophet models

Add technical indicators (RSI, moving averages)

Deploy real-time forecasting via API or cloud services

📦 Installation & Usage
# Clone repository
git clone https://github.com/yourusername/starbucks-stock-prediction.git
cd starbucks-stock-prediction

# Install dependencies
pip install -r requirements.txt

# Run analysis
python main.py

📜 License

This project is licensed under the MIT License.

👤 Author

Charan Tej B
MATH 748 – Statistical and Machine Learning
San Francisco State University
