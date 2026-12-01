# Operational Recommendations for Morning Bike Staging & Fleet Management

## 1. Tie Morning Staging Targets to the Five Weather-Calendar Regimes
Rather than relying on static monthly averages or assuming next week will mirror last week, use our five operational day-type regimes (`clustering.ipynb`) and seven-day forecast (`forecasting.ipynb`) to set daily citywide fleet targets:

| Operational Regime | Typical Conditions | Avg Daily Rides | Member vs. Casual Split | Morning Staging & Staffing Action |
| :--- | :--- | :---: | :---: | :--- |
| **Warm, Calm Workdays** | ~64.2°F, 0.1" precip, 8.6 mph wind | **21,013** | 13,747 member / 7,265 casual | Run **100% standard commuter deployment**. Prioritize early-morning rebalancing into transit hubs, Loop office corridors, and residential feeder stations before 7:30 AM. |
| **Dry Weekends** | ~52.0°F, 0.0" precip, 10.8 mph wind | **15,773** | 8,282 member / 7,491 casual | Shift spatial staging from business districts to **recreational and lakefront corridors** (Lakefront Trail, parks, entertainment districts) to serve surging casual demand. |
| **Rainy, Windy Days** | ~54.9°F, 0.8" rain, 14.5 mph wind | **11,709** | 8,020 member / 3,689 casual | Cut morning staging volume and rebalancing van shifts by **~40%–45%** relative to warm workdays. |
| **Cold, Dry Workdays** | ~35.0°F, 0.0" precip, 13.9 mph wind | **8,934** | 6,820 member / 2,115 casual | Scale fleet deployment to **~40% of peak capacity** and concentrate bikes along core commuter routes (76%+ member share). |
| **Freezing, Snowy Days** | ~28.5°F, 2.2" snow, 14.9 mph wind | **3,815** | 2,929 member / 886 casual | Reduce field operations to **skeleton commuter coverage (~18% of peak capacity)** and shift technician hours to snow clearance, dock safety, and preventive maintenance. |

---

## 2. Manage Fleet Mix (E-Bikes vs. Classic Bikes) by Weather Condition
- **Prioritize E-Bike Availability Year-Round:** Electric bikes drive **60%–65% of daily ridership** across nearly all weather regimes. Prioritize battery-swap routes and charging replenishment on warm workdays and dry weekends when e-bike turnover is highest.
- **Protect Classic Bike Supply During Sub-Zero Cold Snaps:** During extreme cold events (such as January 21 at -1.4°F, when classic bikes accounted for **82%** of all trips), sub-zero temperatures degrade battery range and rider preference shifts toward mechanical bikes. Stage well-maintained classic bikes at core commuter hubs ahead of sub-zero alerts.

---

## 3. Build a ±2,600-Ride Operational Buffer Around Daily Forecasts
- **Use Forecasted Weather Over Last Week's Ridership:** Our forecasting model reduces daily prediction error by **541 rides/day (-17.2%)** compared to using the same weekday from the prior week (`MAE = 2,600` vs. `3,141` rides/day), giving managers an earlier signal when incoming weather fronts will disrupt demand.
- **Manage Asymmetric Operational Risks:**
  - **Under-Prediction Risk (Warm, Dry Weekends >65°F):** Unseasonably warm weekends trigger sharp casual-rider surges and empty docks at recreational hubs—stage extra reserve bikes at high-traffic lakefront and transit stations on Friday evenings.
  - **Over-Prediction Risk (Holidays & Daytime Storms):** Because the current model does not include a federal holiday calendar or intra-day rain timing, manually scale back morning deployment ahead of major holidays (Thanksgiving, Christmas week) and daytime commute washouts (`>0.3"` rain).

---

## 4. Next Steps to Improve Operational Precision
- **Integrate Station-Level Inventory Data:** Citywide daily forecasts accurately guide total fleet sizing and shift staffing, but pairing them with station-level morning fill rates will pinpoint exactly which docks require truck rebalancing first.
- **Track Multi-Year History & Holiday Calendars:** Because 2025 represents a single calendar year, adding 2026+ history and explicit holiday/event flags will separate recurring seasonal patterns from one-off festivals or anomalous weather spells.
