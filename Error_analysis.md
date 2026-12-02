# Forecasting Error Analysis

## 1. Holdout Error Benchmark Summary
Evaluated on the final 30% chronological holdout window (mid-September through December 31, 2025; ~110 days) the **Linear Regression** model achieved a Mean Absolute Error (MAE) of **2,600 rides/day**, improving upon the naive 7-day lag baseline (**3,141 rides/day**) by **541 rides/day (-17.2%)**:

| Model / Benchmark | Predictors Used | Holdout MAE (Rides/Day) | 
| :--- | :--- | :---: |
| **Naive Lag Baseline** | Realized rides from 7 days prior | **3,141** |
| **Linear Regression Model** | `temperature_2m_mean (°F)`, `precipitation_sum (inch)`, `snowfall_sum (inch)`, `wind_speed_10m_max (mp/h)`, `is_weekend` | **2,600** |

---

## 2. Primary Sources of Prediction Error
Because the model predicts citywide daily demand from five daily weather and weekend inputs, residual errors cluster around four operational patterns:

1. **Autumn Seasonal Transition & Daylight Loss (Asymmetric Split):**
   - Training on the first 70% of 2025 (January–mid-September) exposes the model primarily to warming spring and peak summer weather, while the 30% test set (mid-September–December) evaluates cooling autumn and early winter conditions. Because shorter autumn daylight hours and post-summer behavioral shifts dampen ridership faster than temperature alone predicts, the linear model tends to **over-predict** on mild October and November days.
2. **Non-Linear Weather Thresholds & Intra-Day Timing:**
   - A linear equation assumes each 1°F change produces a constant shift in rides. In practice, demand climbs steeply between **55°F and 75°F** and flattens at extreme cold or heat. Additionally, daily totals miss *when* rain occurs: an overnight rainstorm (`0.5"`) has far less impact on ridership than a lighter shower (`0.2"`) falling during peak morning or evening commute hours.
3. **Unmodeled Holidays & Local Events:**
   - Using only a binary `is_weekend` indicator omits federal holidays (Thanksgiving, Black Friday, Christmas week) and major Chicago events. As a result, the model **over-predicts** weekday holidays when commuter traffic drops sharply, and **under-predicts** high-attendance weekend festivals or unseasonably warm fall weekends.
4. **Upstream Weather Forecast Uncertainty (Days 1–7):**
   - The **2,600 rides/day** MAE reflects evaluation using realized historical weather. In live seven-day operations, weather forecast accuracy declines beyond Days 1–3—meaning Day 5–7 ridership projections carry wider practical error bands if forecasted dry conditions shift to rain or snow.
  
### Sub-Model Segment Error Breakdown

In addition to total daily demand, separate linear models were evaluated across fleet type and rider type on the same 30% chronological holdout window:

| *Target Segment* | *Holdout MAE (Rides/Day)* |
| :--- | :--- | 
| **Classic Bike Rides** | 733 | 
| **Electric Bike Rides** | 2,056 |
| **Casual Rides** | 1,257 | 
| **Member Rides** | 2,091 | 

5. *Feature Significance & Compound Storm Floor Risk:*
- OLS coefficient testing confirms that **mean temperature** (+361.5 rides/°F), **rainfall** (-7,101.3 rides/inch), and **max wind speed** (-329.9 rides/mph) drive all statistically significant variance, whereas `snowfall_sum` and `is_weekend` are statistically insignificant. 
