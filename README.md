## 📊 Multivariate Time Series Forecasting

This project focuses on forecasting stock prices using multivariate time series modeling techniques. It integrates historical data from Infosys (INFY), TCS, and the NIFTY IT Index to explore interdependencies and predict future price movements.

### 🔍 Key Workflow:
- **Data Preparation:** Merged datasets on the Date column, handled missing values, and set the date as a time index.
- **Exploratory Analysis:** Visualized trends and decomposed each series into trend, seasonality, and residuals.
- **Smoothing:** Applied Moving Average and Exponential Smoothing to emphasize long-term patterns.
- **Modeling:** Trained a Vector AutoRegression (VAR) model to jointly forecast all three series, capturing how NIFTY and TCS influence INFY.
- **Stationarity:** Used differencing to stabilize the series and improve model performance.
- **Forecasting:** Predicted future differenced values and reconstructed actual price forecasts through cumulative summation.
- **Evaluation:** Assessed accuracy using RMSE and visual comparisons between actual and predicted values.

### 🎯 Outcome:
The tuned VAR model produced realistic multi-stock forecasts, demonstrating the interconnected nature of stocks within the same sector. This project highlights the effectiveness of multivariate time series models in capturing market dynamics and improving forecast accuracy through proper preprocessing and model tuning.
