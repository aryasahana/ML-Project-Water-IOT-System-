# Community Water Contamination & Outbreak Risk Detection

## Overview
This project is an end-to-end Machine Learning pipeline simulating a low-cost IoT water monitoring system. Using historical water quality data from Gujarat, the system performs three core functions:
1. **Real-Time Detection:** Classifies water as Safe or Unsafe instantly.
2. **Future Forecasting:** Predicts future contamination (Turbidity) using time-series data.
3. **Risk Mapping & Alerts:** Maps high-risk areas and simulates health worker alerts.

## Dataset
* **File:** `gujarat_full.csv` (Gujarat Surface Water Quality Dataset).
* **Features Used:** To simulate low-cost IoT sensors, only measurable parameters are used: `ph`, `turb`, `tds`, `_do`, `temp`, and `ec_fld`.

## Tech Stack
* **Language:** Python
* **Environment:** Jupyter Notebook (Anaconda)
* **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`

## Pipeline Details

### 1. Data Preprocessing
* Missing values are filled using the column median.
* A target column `Target` is created based on WHO/CPCB standards (e.g., pH < 6.5 or > 8.5, Turbidity > 5.0, TDS > 500). If any limit is breached, the water is labeled **1 (Unsafe)**, otherwise **0 (Safe)**.
* Synthetic boundary data is injected during training to prevent model overfitting on extreme values.

### 2. Real-Time Detection (Random Forest Classifier)
* **Algorithm:** Random Forest Classifier (100 estimators).
* **Function:** Predicts `0` or `1` for new sensor data. Outputs a confidence probability (e.g., 99% Unsafe).

### 3. Future Forecasting (Random Forest Regressor)
* **Algorithm:** Random Forest Regressor.
* **Function:** Predicts tomorrow's Turbidity using a 3-month rolling average of past readings.
* **Why not Linear Regression?** Water data contains extreme, irregular spikes. Linear Regression results in a high Mean Squared Error (MSE). Random Forest Regressor handles non-linear data and outliers much better.

### 4. Risk Mapping & Alerts
* **Mapping:** Uses `matplotlib` to generate a scatter plot map based on Latitude/Longitude. Green dots = Safe, Red dots = Unsafe.
* **Alert System:** A Python logic function that prints an ALERT message if a sensor reading breaches safety limits, simulating a health worker notification.

## How to Run
1. Open Jupyter Notebook.
2. Ensure `gujarat_full.csv` is in the same folder as the notebook.
3. Run the notebook cells sequentially:
   * Load Data
   * Train Classifier Model
   * Test Classifier (Clean vs. Contaminated)
   * Train Forecasting Model
   * Generate Risk Map
   * Run Alert System
   * Test Extreme Cases (e.g., pH = 1.0)

## Future Scope
* Connect real ESP32/Arduino sensors via API.
* Integrate Twilio for real SMS alerts.
