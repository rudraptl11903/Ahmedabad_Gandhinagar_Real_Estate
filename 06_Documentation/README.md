# Ahmedabad & Gandhinagar Residential Real Estate Analysis

An end-to-end data science, GIS, time-series, and machine learning project analyzing residential real estate pricing across **Ahmedabad** and **Gandhinagar**, Gujarat.

## Project Structure

```
Ahmedabad_Gandhinagar_Real_Estate/
├── 01_Dataset/
│   ├── Raw/                  # Raw HPI, 2026 NHB ref, collected listings (249), metro stations (54)
│   └── Processed/            # Cleaned (222), engineered features, and final combined datasets
├── 02_Notebooks/             # 10 modular executed Jupyter notebooks (01 to 10)
├── 03_Visualizations/        # 9 PNG charts + interactive Folium Property_Map.html
├── 04_Models/                # Trained scikit-learn price prediction pipeline (real_estate_model.pkl)
├── 05_Reports/               # Final_Real_Estate_Analysis.xlsx & 15-chapter Project_Report.pdf
└── 06_Documentation/         # README.md and requirements.txt
```

## Key Verified Findings

- **Sample Size**: 249 raw residential listings collected (145 Ahmedabad, 104 Gandhinagar) -> **222 cleaned records** (129 Ahmedabad, 93 Gandhinagar) + **54 operational GMRC Metro stations**.
- **City Price Comparison**: Ahmedabad averages **INR 8,849.63/sq ft** (median INR 7,086.17/sq ft) vs Gandhinagar **INR 8,409.83/sq ft** (median INR 6,325.63/sq ft).
- **Top Localities (n >= 3)**: **Bodakdev** (Ahmedabad, INR 13,107.28/sq ft), **GIFT City** (Gandhinagar, INR 12,298.49/sq ft), **Thaltej** (Ahmedabad, INR 12,140.82/sq ft).
- **Historical HPI Growth**: Ahmedabad NHB RESIDEX HPI rose **+16.52%** from Jun 2018 (103.0) to Dec 2025 (120.02).
- **Statistical Relationships**: Area vs Price `r = 0.7451` (`p = 1.44e-40`); Metro Distance vs Price/Sqft `r = -0.2623` (`p = 7.61e-05`).
- **ML Price Prediction**: Linear Regression achieved **Test R² = 0.7323** (MAE = INR 49.69 Lac); Random Forest achieved **5-Fold CV R² = 0.6478**.

## Setup & Usage

```bash
pip install -r 06_Documentation/requirements.txt
```

Open and run notebooks sequentially in `02_Notebooks/` (`01_Data_Collection.ipynb` -> `10_Machine_Learning.ipynb`). Notebooks automatically detect Google Colab (`/content/drive/MyDrive/...`) or local execution paths.
