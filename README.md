# 🚗⚡ Driving Towards a Greener Future

**An Exploratory Analysis of Electric Vehicle Adoption in Washington State**

An exploratory data analysis (EDA) project that turns raw Washington State Department of Licensing (DOL) electric vehicle registration records into clear insights about which vehicles, manufacturers, model years and counties lead EV adoption.

## 📌 Project Overview

| Item | Detail |
| --- | --- |
| Domain | Environment and sustainable transport |
| Project type | Exploratory Data Analysis and insights |
| Data source | Electric Vehicle Population Data, Washington State Department of Licensing (DOL), via the Washington State Open Data Portal |
| Coverage | Registered EVs, model years 1999 to 2027 |
| Records | 300,142 registered vehicles, 16 raw variables (19 columns after derived features) |
| Tools | Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Jupyter Notebook (Anaconda) |

## 🎯 Objectives

1. Clean and standardise the raw registration data (missing values, duplicates, data types, outliers).
2. Measure adoption by EV category, manufacturer, model, model year and county.
3. Compare Battery Electric Vehicles (BEV) and Plug-in Hybrid Electric Vehicles (PHEV).
4. Examine electric range: its distribution and how it differs by EV category, model year and manufacturer.
5. Find patterns across several variables together (county, manufacturer, model year, range and EV category).
6. Present the findings with clear visuals and practical recommendations.

## 🔄 Workflow

Data loading → Data understanding → Data cleaning → Feature engineering → EDA (univariate, bivariate, multivariate) → Insights and recommendations

## 🧹 Data Cleaning Summary

| Step | Rule | Records left |
| --- | --- | --- |
| Raw file | Loaded 16 variables | 300,142 |
| Missing values | 924 missing values handled: County, City, Vehicle Location and Electric Utility set to "Unknown"; code columns stored as text; missing Electric Range filled with the median of its EV type | 300,142 |
| Duplicates | Checked, none found | 300,142 |
| Formatting and types | Spaces removed, text case standardised, identifiers stored as text, six columns stored as category | 300,142 |
| Derived features | Created `EV_Category`, `Model_Year_Group` and `Range_Category` (19 columns) | 300,142 |
| Outliers | IQR rule on Electric Range flagged 42,520 records above 80 miles; kept, because they are genuine long-range BEVs | 300,142 |

`Electric Range = 0` means the range was **not recorded**, not that the vehicle cannot move. It is shown separately as "Zero Range Recorded", and range results are also shown for records with range above 0.

## 🔍 Key Findings

- **BEV dominates:** BEV is 80.58% of registrations (241,840) and PHEV is 19.42% (58,302).
- **Tesla leads by a wide margin:** 122,291 registrations (40.74%). Tesla Model Y (66,584) and Model 3 (38,888) are the two most registered models.
- **Adoption is concentrated:** King County has 47.97% of all registrations (143,976). King, Snohomish and Pierce together hold about 69%.
- **Newer model years dominate:** model year 2023 has the most registrations (61,487), followed by 2024 (49,111) and 2026 (38,472).
- **BEV share grew with newer vehicles:** from 61.34% in Older Models to 84.95% in 2021-2023 and 81.91% in 2024 and Above.
- **BEVs go much further:** for records with a range, BEV averages 200.37 miles against 32.28 miles for PHEV.
- **Brands specialise:** Tesla and Rivian have only BEV, Chrysler only PHEV. Toyota leads PHEV (11,015), then BMW (6,918) and Jeep (5,987).
- **Range data gap:** 65.66% of records (197,085) have no recorded range, including almost all BEVs from model year 2021 onward. The apparent drop in average range after 2020 comes from this, not from real vehicles.

## ⚠️ Limitations

- Electric Range is missing (recorded as 0) for 65.66% of records, so range results by model year need care.
- The file includes 789 records registered in other states, so the County column has 255 unique values against 39 Washington counties.
- The data is a snapshot of registered vehicles. Model year is not a registration date, so growth over calendar time cannot be shown.
- Some groups are small (for example model year 2027 has 1,040 records).
- The analysis is descriptive: it shows patterns, not causes.

## 📊 What Is Inside the EDA

20 scenarios (14 core and 6 extra), each with analysis code without charts, a simple-English explanation, a short finding, and one chart.

| Level | Scenarios |
| --- | --- |
| Univariate | 1 to 5, 15, 16 |
| Bivariate | 6 to 10, 17, 18 |
| Multivariate | 11 to 14, 19, 20 |

Charts: 7 Matplotlib, 7 Seaborn and 6 Plotly (20 in total).

## 🛠️ Tech Stack

Python · Pandas · NumPy · Matplotlib · Seaborn · Plotly · Jupyter Notebook

## 📂 Repository Structure

```
ev-adoption-washington-analysis/
├── export(3).csv                              # DOL Electric Vehicle Population Data
├── Electric_Vehicle_Adoption_Analysis.ipynb   # Phases 1 and 2: problem, data loading, cleaning
├── Task3_EDA_20_Scenarios_with_Charts.ipynb   # Phase 3: EDA with 20 scenarios and 20 charts
├── SRS_EV_Adoption_Analysis.pdf               # Software Requirements Specification
└── README.md
```

## ▶️ How to Run

1. Download the project folder.
2. Install the dependencies:

   ```
   pip install -r requirements.txt
   ```

3. Download the Electric Vehicle Population Data from the Washington State Open Data Portal (provided by the DOL) and save it as `export(3).csv`, or use the file included with the project.
4. Open the notebooks in Jupyter and run all cells from top to bottom: first `Electric_Vehicle_Adoption_Analysis.ipynb`, then `Task3_EDA_20_Scenarios_with_Charts.ipynb`.

> The notebooks read the CSV with `pd.read_csv(...)`. Update the file path in the loading cell if your folder layout differs. The EDA notebook expects the cleaned file saved at the end of the first notebook.

**requirements.txt**

```
pandas
numpy
matplotlib
seaborn
plotly
jupyter
```

## 🚀 Future Work

- Filter the data to Washington (State = WA) and compare with the full file.
- Replace unrecorded (zero) ranges with ranges from an external source and repeat the range analysis.
- Build a regression or forecasting model for registrations by county and model year.
- Add registration dates to study growth over calendar time.
- Build an interactive dashboard (Power BI, Tableau or Streamlit).
- Combine with charging station, population and income data.

## 👤 Author

Hanna Farook

## 📄 Data License

The data is public government data published by the Washington State Department of Licensing and is free to use.
