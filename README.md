📈 Stock Price Prediction Using LSTM
📌 Project Description

This project implements a Stock Price Prediction system using Long Short-Term Memory (LSTM) networks, a powerful deep learning approach for time series forecasting. The model learns patterns from historical stock price data and predicts future prices based on past trends.

The project is developed in Python, executed using Google Colab, and follows a modular, industry-standard machine learning project structure.

🎯 Objectives

Analyze historical stock price data

Perform data preprocessing and normalization

Build and train LSTM and Stacked LSTM models

Predict future stock prices

Visualize actual vs predicted prices

Save trained models, scalers, results, and plots for reuse

🧠 Technologies & Tools

Python

Google Colab

NumPy

Pandas

Matplotlib

Scikit-learn

TensorFlow / Keras

📂 Project Structure
Stock-Price-Prediction-LSTM/
│
├── data/
│   ├── raw/
│   │   └── stock_data.csv
│   └── processed/
│       └── scaled_data.npy
│
├── notebooks/
│   ├── Stacked_LSTM_code.ipynb
│   └── Model_Prediction_Pipeline.ipynb
│
├── models/
│   ├── lstm_model.h5
│   └── stacked_lstm_model.h5
│
├── scalers/
│   └── minmax_scaler.pkl
│
├── results/
│   ├── predictions.csv
│   └── evaluation_metrics.txt
│
├── plots/
│   ├── actual_vs_predicted.png
│   ├── loss_curve.png
│   └── price_trend.png
│
├── src/
│   ├── data_preprocessing.py
│   ├── model_training.py
│   └── prediction.py
│
├── README.md
├── requirements.txt
└── .gitignore

⚙️ Methodology
1️⃣ Data Collection

Historical stock price data is loaded from CSV files located in data/raw/.

2️⃣ Data Preprocessing

Handling missing values

Feature scaling using MinMaxScaler

Creating time-step sequences for LSTM input

Processed data stored in data/processed/

3️⃣ Model Development

LSTM and Stacked LSTM architectures

Dense output layer for price prediction

Loss Function: Mean Squared Error (MSE)

Optimizer: Adam

4️⃣ Model Training

Models trained using historical time series data

Trained models saved in models/

Scalers saved in scalers/ for reuse

5️⃣ Prediction & Evaluation

Predictions generated using trained models

Results saved in results/

Performance visualized using plots stored in plots/

📊 Results

The LSTM-based models successfully capture stock price trends

Predictions closely follow actual stock movements

Loss curves show effective convergence during training

Visual comparisons highlight prediction accuracy

🚀 How to Run the Project

Open Google Colab

Upload the project folders or clone the repository

Open notebooks from the notebooks/ directory

Upload dataset to data/raw/

Run cells sequentially

View results and plots

📌 Future Enhancements

Add technical indicators (RSI, MACD, Moving Averages)

Multivariate stock price prediction

Hyperparameter tuning

Compare LSTM with GRU and Transformer models

Deploy using Streamlit or Flask

👨‍💻 Author

Krishnadwaipayan Ghosh
Department of Computer Science & Engineering (Data Science)

📜 License

This project is intended for academic and educational purposes only.
