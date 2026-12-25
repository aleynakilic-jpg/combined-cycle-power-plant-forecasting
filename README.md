# Combined Cycle Power Plant (CCPP) — ANN Regression

End-to-end Keras Artificial Neural Network (ANN) workflow predicting net hourly electrical energy output (`PE`) from ambient variables (`AT`, `V`, `AP`, `RH`) using the UCI Combined Cycle Power Plant dataset.

## Dataset
- **Source:** UCI Machine Learning Repository — Combined Cycle Power Plant (9,568 instances, 4 features)
- **Inputs:** `AT` (Ambient Temperature), `V` (Exhaust Vacuum), `AP` (Ambient Pressure), `RH` (Relative Humidity)
- **Target:** `PE` (Net Hourly Electrical Energy Output)

## Results (Test Set)

| Model | MAE | RMSE | R² |
| :--- | :---: | :---: | :---: |
| ANN (Keras) | 3.443 | 4.365 | 0.9343 |

## Project Structure

```text
combined-cycle-power-plant-forecasting/
├── README.md
├── requirements.txt
├── .gitignore
└── ccpp_power_output_ann.ipynb
