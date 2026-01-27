📈 Stock Price Prediction using Machine Learning

Stock Price Prediction is a Python-based machine learning project that predicts stock prices using historical data — including data preprocessing, feature engineering, model training, evaluation, and visualization of results. The repository demonstrates a simple yet practical approach to forecasting market trends using regression and time-series analysis.

🧠 Features

📊 Historical Data Analysis — Uses stock price data (NSE dataset) to build predictive models.

🧪 Model Evaluation & Comparison — Compares performance of machine learning models.

📉 Visualizations — Charts for actual vs. predicted performance and error metrics.

🔁 Preprocessing & Feature Engineering — Includes data scaling and feature creation.

📂 Repository Structure
├── LSTM_pred_vs_true.png            # Visualization of predicted vs actual
├── model_mape_comparison.png        # Performance comparison plot
├── nse_data.csv                     # Historical stock price dataset
├── stock_price_prediction.py        # Main prediction script
├── LSTM_test_predictions.csv        # Output predictions file
└── README.md                       # This README


✔ The project is written entirely in Python and uses popular data-science libraries like pandas, scikit-learn, matplotlib, and numpy.

🛠️ Getting Started
1. Clone the Repository
git clone https://github.com/KomalGoel18/Stock-price-prediction.git
cd Stock-price-prediction

2. Install Requirements

Make sure you’re using Python 3.7+ (recommended). Then install the required packages:

pip install pandas numpy scikit-learn matplotlib

🔍 What the Main Script Does

In stock_price_prediction.py, the script:

Loads the historical stock data (nse_data.csv).

Preprocesses the data for modeling (e.g., scaling, missing value handling).

Trains regression-based machine learning or time-series models.

Evaluates model performance using metrics like MAPE.

Generates predictions and plots comparing actual vs. predicted prices.

📈 Visualizations

The repo includes image files like:

LSTM_pred_vs_true.png — Shows how well predictions match real values.

model_mape_comparison.png — Compares model performance using MAPE.

These help you visually assess model quality.

🏁 Usage

After setting up the environment:

Open stock_price_prediction.py in any IDE or Jupyter Notebook.

Run the script to view plots and prediction outputs.

Analyze your model’s performance and experiment with alternative algorithms like LSTM, Random Forest, or XGBoost.
