# Task 3: Energy Consumption Time Series Forecasting

## Problem Statement
Households often lack detailed insights into their electricity usage, which leads to inefficiencies, higher bills, and difficulty in planning energy consumption.

## Objective
Predict short-term household energy consumption using historical data to identify patterns, optimize usage, and provide actionable insights for homeowners.

## Dataset Description and Loading
The dataset contains minute-averaged measurements of household electricity consumption from three submeters:

- **Sub_metering_1:** Kitchen (dishwasher, oven, microwave)  
- **Sub_metering_2:** Laundry room (washing machine, dryer, refrigerator, light)  
- **Sub_metering_3:** Water-heater and air-conditioner  

Other attributes include `date`, `time`, `global_active_power` (kW), `global_reactive_power` (kW), `voltage` (V), and `global_intensity` (A).  

**Source:** [Household Power Consumption on Kaggle](https://www.kaggle.com/datasets/imtkaggleteam/household-power-consumption)

## Data Cleaning and Preprocessing
- Dropped rows with missing Sub_metering_3 values (very few).  
- Converted all numeric columns to numeric type.  
- Combined `date` and `time` into a single `Datetime` column.  
- Created time-based features: Hour, Day, Weekday, Month, Is_Weekend.  
- Created lag features and rolling averages for short-term patterns.  
- Calculated cumulative energy consumption.  

## Exploratory Data Analysis (EDA)
- Power usage is low at night, peaks during the day/evening.  
- Sub_metering_3 dominates overall consumption
- Sub_metering_1 and 2 cause occasional spikes.  
- Correlation analysis shows Sub_metering_3 drives global active power, others are mostly independent.  

## Model Building and Evaluation
- **Models Used:** XGBoost, ARIMA, Prophet  
- **Features:** Time features, lagged values, rolling averages, submeter readings  
- **Train-Test Split:** 80/20  
- **Evaluation Metrics:** MAE, RMSE  

**Results:**
| Model    | MAE   | RMSE  |
|----------|-------|-------|
| XGBoost  | 0.018 | 0.026 |
| ARIMA    | 0.758 | 1.043 |
| Prophet  | 0.711 | 0.946 |

 **XGBoost was the best performer**, with the lowest errors, making it most suitable for short-term energy forecasting.

## Visualizations and Key Findings
- **Global Active Power over Time:** Low usage at night, peaks during the day.  
- **Submeter Distributions:**  
  - Sub_metering_3 (water heater/AC) dominates consumption.  
  - Sub_metering_1 (kitchen) and Sub_metering_2 (laundry) show rare spikes.  
- **Time Trends:** Laundry shows big spikes, kitchen small bursts, water-heater/AC steady.  
- **Correlation Heatmap:** Confirms Sub_metering_3 drives overall energy.  
- **Model Predictions:** XGBoost predictions closely match actual energy usage; ARIMA and Prophet underperform.

**Key Insight:** Visual exploration combined with ML models helps identify peak usage and forecast short-term energy consumption accurately.

## Final Conclusion and Insights
- Energy use is low at night, peaks during the day, mainly from high-load appliances.  
- Sub_metering_3 consumes most energy; kitchen and laundry cause occasional spikes.  
- Time features and lagged values improve short-term forecasting.  
- XGBoost predicts energy use most accurately.  
- ML models like XGBoost are ideal for short-term household energy forecasting.
