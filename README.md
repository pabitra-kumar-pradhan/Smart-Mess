<<<<<<< HEAD
# Smart Mess: ML-Based Food Demand Prediction and Waste-Aware Meal Planning

Predict how many meals a hostel mess should expect for each meal slot, then convert the prediction into a
preparation recommendation that balances food waste against shortage.

**Institute:** Silicon Institute of Technology | **Course:** Machine Learning (class project)

## Team

| Name | Sic | Roll No. |
|---|---|
| Pabitra Kumar Pradhan | 24BCSH28 | 15 |
| Deeptesh Muduli | 24BCSF81 | 33 |

**Instructor:** Likhit Nayak

---

## 1. Folder structure
```
Smart-Mess/
├── README.md
├── requirements.txt              # packages to install
├── .gitignore
├── data/
│   ├── raw/smart_mess_raw.csv    # original dirty dataset (never edited)
│   ├── data_dictionary.csv       # every column + whether it is known before the meal
│   └── processed/                # created by the notebooks (cleaned data, features, predictions)
├── notebooks/                    # run in numeric order
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_modeling.ipynb
│   └── 05_waste_aware_recommendation.ipynb
├── src/generate_dataset.py       # script that generated the synthetic dataset (seed 42)
├── models/                       # saved trained model + buffer table (created by notebooks 04 and 05)
└── reports/                      # tables created by the notebooks
    └── figures/                  # 21 figures
```

## 2. Setup

**Python 3.10 or newer is required.** The project was developed on Python 3.14 (Windows) and the full run was
re-checked on Python 3.13 (Linux) with pandas 3.0, numpy 2.5 and scikit-learn 1.9.

**Windows (PowerShell / CMD)**
```
git clone https://github.com/pabitra-kumar-pradhan/Smart-Mess.git
cd Smart-Mess
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```
If PowerShell blocks the activation script, run `Set-ExecutionPolicy -Scope Process Bypass` once and try again.

**Mac / Linux**
```
git clone https://github.com/pabitra-kumar-pradhan/Smart-Mess.git
cd Smart-Mess
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Packages** (`requirements.txt`): numpy, pandas, scikit-learn, matplotlib, seaborn, joblib, ipykernel, jupyter.
No GPU and no internet are needed after installation.

## 3. How to run
Option A - VS Code: open the `Smart-Mess` folder, open a notebook, choose the `.venv` interpreter as the kernel
(top right), then **Run All**.
Option B - browser: `jupyter notebook`, then open the `notebooks/` folder.

**Run the notebooks in order 01 -> 05.** Each one reads the files saved by the previous one, so nothing else is
needed. All paths are relative, and the folders `data/processed`, `models` and `reports/figures` are created
automatically. Total run time is about 6-10 minutes (notebook 04 takes the longest because of model tuning).

| # | Notebook | Reads | Writes |
|---|---|---|---|
| 01 | Data cleaning | `data/raw/smart_mess_raw.csv` | `data/processed/cleaned_data.csv` |
| 02 | EDA | cleaned data | figures 04-12, `reports/eda_summary.csv` |
| 03 | Feature engineering | cleaned data | `data/processed/features.csv`, `feature_columns.json` |
| 04 | Modelling | features | `models/best_model.joblib`, `data/processed/predictions.csv`, `reports/model_comparison.csv` |
| 05 | Waste-aware recommendation | predictions + features | `reports/recommendation_summary.csv`, `models/buffer_table.json` |

Random seeds are fixed, so results are repeatable. Small differences in the last digits can appear on another
machine or with other library versions.

## 4. Dataset
**Synthetic** - no public hostel-mess dataset with daily meal-level records was found - generated reproducibly by
`src/generate_dataset.py` (`python src/generate_dataset.py --seed 42`).
- 111,313 rows x 33 columns: 15 hostels x 5 years (2021-2025) x 4 meals per day, plus duplicate records.
- Intentionally **dirty**: missing values, outliers and impossible values, junk text in numeric columns, inconsistent
  labels, mixed date formats, wrong weekday/month, exact and near duplicates.
- Full column list with *when each value becomes known*: `data/data_dictionary.csv`.

| Column | Meaning |
|---|---|
| `true_demand` | **TARGET** - students who wanted the meal (served + those who found the food finished) |
| `meals_prepared` | what the kitchen cooked (manager's decision, made before the meal) |
| `meals_consumed` | meals actually served = min(`true_demand`, `meals_prepared`) |
| `meals_short` | students turned away = max(`true_demand` - `meals_prepared`, 0) |
| `food_wasted_kg` | leftovers + plate waste + spoilage |

**Not known before the meal (never used as model inputs, only for evaluation):**
`students_present`, `meals_consumed`, `meals_short`, `food_wasted_kg`, `mess_rating`.

## 5. Method in short
1. **Cleaning (01):** standardise labels, parse four date formats, remove duplicates, convert junk text, fix impossible
   values with domain rules and IQR fences, repair columns using exact relationships, fill missing values from
   meaningful groups. The target is never guessed.
2. **EDA (02):** demand by meal, weekday, season, holiday, exam, vacation, weather, menu and hostel; current kitchen
   waste and shortage; leakage check.
3. **Features (03):** calendar, schedule (day before/after, vacation day number), past-demand lags (always shifted by at
   least one day), encodings. Time-based split: train 2021-2023, validation 2024, test 2025. Automatic tests check that
   no post-meal column is used and that every lag comes from the past.
4. **Models (04):** baselines, Ridge, Random Forest and Gradient Boosting on two targets; tuning on the validation
   year only; ablation and leakage experiment; the test year is scored once.
5. **Waste-aware plan (05):** cooking plan = forecast + safety buffer taken from past forecast errors per (meal,
   vacation) group; compared with what the kitchen actually cooked in 2025.

## 6. Results

### 6.1 Cleaning
| | Rows | Columns |
|---|---|---|
| Raw data | 111,313 | 33 |
| Cleaned data | 108,961 | 35 |

485 rows with an unreadable date and 122 rows whose target could not be recovered were removed, together with the
duplicate meals (1,745 found). After cleaning there are no missing values, no duplicates and no impossible values;
all validation checks pass. Two columns were added: `year` and `meals_prepared_imputed`.

### 6.2 Key findings from EDA
- Demand rate (share of registered students who eat): Dinner about 0.84, Lunch 0.70, Breakfast 0.55, Snacks 0.46.
- **Vacation** has the strongest effect (demand rate 0.19 vs 0.72). Holidays reduce demand (0.40 vs 0.64), exam periods
  and event days raise it (0.79 and 0.73). Weather matters little.
- Demand follows recent history closely (correlation with yesterday's demand 0.90) and falls with the share of
  students who opt out (-0.85 with the demand rate).
- **Current kitchen:** 23.3% of meals end with a shortage and 75.6% with surplus; about 1,972 tonnes of food were
  wasted in 5 years.
- Columns known only after the meal leak the answer (`students_present` correlation 0.998), so they are excluded.

### 6.3 Model comparison (test year 2025, scored once)
| Predictor | MAE (meals) | RMSE | R2 | WAPE % | Bias |
|---|---|---|---|---|---|
| **Gradient Boosting (demand rate target)** | **16.83** | **23.82** | **0.97** | **7.01** | +0.46 |
| Group average (meal x vacation x weekend x holiday) | 26.83 | 35.96 | 0.93 | 11.18 | -0.65 |
| Average of last 7 days | 37.30 | 58.33 | 0.82 | 15.54 | 0.00 |
| Same as yesterday | 39.32 | 56.86 | 0.83 | 16.39 | -0.18 |
| Same as last week | 51.26 | 82.97 | 0.63 | 21.36 | -0.07 |
| Same weekday, last 4 weeks | 59.55 | 91.32 | 0.55 | 24.82 | -0.23 |
| Kitchen plan (for context, not a forecast) | 60.32 | 85.52 | 0.61 | 25.14 | +37.85 |

On the validation year the models scored MAE 16.28 (Gradient Boosting), 16.68 (Random Forest) and 20.27 (Ridge);
the test score is close to the validation score, so the model is not overfitted. Training on the demand rate (share
of registered students) was better than training on raw demand for all three models.

**Ablation and leakage experiment (validation year, Gradient Boosting):**
| Experiment | MAE |
|---|---|
| All pre-meal features (reference) | 17.35 |
| without opt-outs | 22.21 |
| without calendar flags | 18.99 |
| without menu + weather + cost | 18.50 |
| without hostel size | 17.89 |
| without past-demand features | 16.79 |
| LEAK: + `students_present` | 4.96 |
| LEAK: + `meals_consumed` and `meals_short` | 1.11 |

Opt-outs and the calendar flags matter most. The past-demand features did not help once the other features were
present. Adding post-meal columns makes the error collapse, which shows why they must be excluded.

### 6.4 Waste-aware meal plan (test year 2025)
| Plan | Meals with shortage | Students unserved | Surplus meals | Waste (tonnes) | Cost (INR lakh) |
|---|---|---|---|---|---|
| Kitchen today | 22.98% | 226,893 | 1,018,355 | 362.7 | 574.14 |
| Forecast only | 47.06% | 159,130 | 184,665 | 144.6 | 180.89 |
| **Policy A:** same shortage rate (tau = 0.745) | 24.56% | 74,604 | 328,531 | 182.2 | 173.38 |
| **Policy B:** cost-optimal (tau = 0.667) | 31.99% | 99,148 | 270,427 | 167.1 | 169.68 |

Policy A keeps the shortage rate close to the kitchen's, and cuts food waste by about 50%, cost by about 70% and the
number of unserved students by about 67%. The saving stays large (cost 70-80% lower) for every assumed shortage cost
between 0.5 and 10 times a surplus meal. The savings appear for every meal and every hostel, although the shortage
rate rises for some hostels (for example H05 and H08) and falls for others (for example H03 and H06).
The recommendation rule is saved in `models/buffer_table.json`: `meals_to_cook = ceil(forecast + buffer[meal, vacation])`,
capped at the hostel capacity.

## 7. Limitations
- **The data is synthetic.** A model can at best rediscover the rules used to generate it, so the scores show that
  the pipeline works, not real-world accuracy. The kitchen in the data follows a noisy rule created by the
  simulation, so the size of the improvement reflects that simulation and not real kitchens.
- Cost and waste of the new plans are estimates: a surplus meal is charged its full cost (some leftovers are reused
  in practice), the shortage cost multiplier (2x) is an assumption, and the waste in kg comes from a fitted model
  (it reproduced the real 2025 waste within 0.5%).
- Demand is assumed not to change with the amount cooked.
- The model depends strongly on `registered_students`, vacation and opt-outs.
- 6,001 values of `meals_prepared` were missing and were calculated or estimated during cleaning (flagged in
  `meals_prepared_imputed`); those rows are excluded from the comparison with the kitchen in notebook 05.
=======

>>>>>>> 5326f05ac619b34808353a636418a7def5ab0564
