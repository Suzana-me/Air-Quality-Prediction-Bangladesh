# Ground-Station-Based Air Quality Prediction and Health Alert System for Bangladesh

A university AI project that uses **real hourly measurements from the Department of Environment's CAMS
monitoring stations** (2022–2024, 16 stations) to:

- clean and combine the raw Excel files into one verified dataset,
- explore pollution patterns (EDA),
- predict the **next 24-hour average PM2.5** with Linear Regression and Random Forest,
- classify the air-quality risk (US EPA PM2.5 AQI, 24-hour average) and generate **station-specific health alerts**,
- analyse associations between pollutants and weather,
- prioritise monitoring stations with a **Genetic Algorithm**,
- simulate alert decisions with **Q-learning** (reinforcement learning),
- show everything in a **Streamlit dashboard**.

> Alerts produced by this project are **informational only**. They are **not** official government warnings
> and **not** medical advice.

## Dataset
CAMS-BD: Hourly Air Quality and Meteorological Measurements Dataset — Mendeley Data,
DOI [10.17632/hwmzyh5w4w.1](https://data.mendeley.com/datasets/hwmzyh5w4w/1), licence CC BY 4.0.
The original documentation file was not available; all cleaning rules are explained in the notebook.
Only the 2022, 2023 and 2024 files are used (the 2012–2021 file has missing and broken dates).

## Files

| File | What it is |
|---|---|
| `Air_Pollution_Project.ipynb` | the complete notebook: Phases 1–10, from raw data to evaluation |
| `CAMS-BD Hourly Air Quality and Meteorological Meas.zip` | the original dataset, unchanged (the notebook reads it) |
| `cleaned_air_quality_data.csv` | cleaned master dataset (created by the notebook) |
| `app.py` | Streamlit dashboard |
| `models/` | trained Random Forest and Linear Regression + `model_info.json` |
| `outputs/` | result tables used by the dashboard (scores, GA, RL, correlations, cleaning rules, alerts) |
| `requirements.txt` | Python libraries |

## How to run

### 1. Install the libraries (once)
```
pip install -r requirements.txt
```

### 2. (Optional) Re-run the notebook
The CSV, models and outputs are already included, so this step is only needed if you want to rebuild them.
Open `Air_Pollution_Project.ipynb` in Jupyter and choose **Run All** (about 2 minutes). The dataset ZIP must be
in the same folder as the notebook.

**Google Colab:** upload the notebook, then upload the dataset ZIP with the Files panel on the left, and choose
*Runtime → Run all*.

### 3. Start the dashboard
Open a terminal **in this folder** and run:
```
streamlit run app.py
```
Your browser opens at http://localhost:8501.

## Dashboard pages
1. **Station alert & forecast** – choose a station, date and hour; see the observed last-24-hour PM2.5, the
   predicted next-24-hour PM2.5, the risk category, AQI, alert status (ALERT / No Alert / Insufficient Data),
   the reason, and health precautions. A table shows all stations at the same time.
2. **PM2.5 & PM10 history** – daily averages 2022–2024 with the Bangladesh and WHO reference lines.
3. **Other pollutants** – SO₂, NO₂, CO, O₃, NO, NOₓ monthly averages, in each station's own unit.
4. **Station comparison** – PM2.5 and PM10 across stations.
5. **Association analysis** – median within-station correlations between pollutants and weather.
6. **GA station priorities** – stations chosen by the Genetic Algorithm and its convergence.
7. **Model performance** – regression scores, station-wise errors, classification report, confusion matrix, RL results.
8. **Data & limitations** – every cleaning rule, data availability and honest limitations.

## Main results (test period July – December 2024)

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Baseline (last 24 h average) | 19.21 | 29.70 | 0.774 |
| Linear Regression | 17.77 | 27.07 | 0.812 |
| Random Forest | **17.61** | **26.82** | **0.816** |

- Risk-category accuracy 68 %; alert / no-alert accuracy 87 %, recall 94 %.
- GA priority stations: Gazipur, Narayanganj, Rangpur, Barishal, Sylhet (confirmed optimal by checking all 4,368 combinations).
- Q-learning (simulation): misses 10.3 % of days needing an alert; about as good as, not better than, a simple forecast rule.

## Method notes
- **AQI:** the official Bangladesh DoE AQI breakpoint table could not be found, so the US EPA (2024) PM2.5 AQI
  is used. The Bangladesh 24-hour PM2.5 standard (65 µg/m³, Air Pollution Control Rules 2022) is shown alongside.
- **24-hour averages** need at least 18 of 24 verified hours; otherwise the result is "Insufficient Data".
- **Data quality:** physically impossible values were set to missing (originals kept in `_original` columns);
  doubtful PM values (code 985, stuck sensors, PM2.5 > PM10) are flagged and excluded from the models.
- **No leakage:** chronological split (train 2022–2023, validation Jan–Jun 2024, test Jul–Dec 2024); inputs
  use only past and present hours.

## Live Dashboard

[Bangladesh Air Quality Prediction and Health Alert System ](https://bangladesh-air-quality-alert.streamlit.app/)
