# 🌍 Water Security and Industrial Stress (2001–2023 & Forecasts to 2035)

## 📌 Project Overview
This project maps global renewable freshwater resources against sectoral water withdrawals (Agricultural, Industrial, and Municipal) from **2001 to 2023**, with time-series forecasts extending to **2035**. By integrating multi-source environmental datasets into a unified, reproducible Python pipeline, this repository provides clean, analysis-ready data, predictive modeling, and an interactive **Streamlit dashboard** to identify regions heading toward **Critical Water Stress** (UN SDG Indicator 6.4.2).

📄 **Full project report:** [`reports/Project_Report.md`](reports/Project_Report.md) – data, methods, findings, the 2035 forecast and team contributions in one document.

---

## 📂 Repository Structure
```text
data_analysis/
├── dashboard/                # Interactive Streamlit dashboard (World Map, Country View, Countries at Risk)
├── data/
│   ├── raw/                  # Unmodified raw datasets from UNSD, FAOSTAT, OWID & UN SDG
│   └── processed/            # Cleaned & merged datasets (CSV & Multi-sheet Excel) + 2024–2035 forecasts
├── notebooks/
│   ├── 02_eda_and_maps.ipynb           # Exploratory data analysis & geospatial mapping
│   └── 03_forecast_water_stress.ipynb  # Back-tested time-series forecast to 2035 & driver regression
├── reports/                  # Audit outputs, forecast tables, figures/ (PNG) & maps/ (interactive HTML + PNG)
│   └── Project_Report.md     # Final project report
├── src/
│   ├── 01_audit_and_profile.py   # Initial schema inspection & data quality profiling
│   ├── 02_clean_and_merge.py     # Reproducible ETL, entity matching & cleaning pipeline
│   ├── water_forecast.py         # Forecasting models, back-testing & risk functions
│   └── water_maps.py             # Reusable Plotly world-map builders (notebooks & dashboard)
├── requirements.txt          # Python dependencies
└── README.md                 # Project documentation
```

---

## 📊 Data Sources & Integration
All data ingestion, entity matching, and transformations were scripted programmatically in Python (`pandas`, `numpy`, `pycountry`) across **183 countries (2001–2023)** with **zero manual Excel manipulation**:

1. **UN Statistics Division (UNSD):**
   - *Metrics:* Renewable Freshwater Resources & Total Freshwater Abstracted ($10^9\text{ m}^3/\text{year}$).
2. **FAO AQUASTAT Water Use Database:**
   - *Metrics:* Total, Municipal, and Industrial Water Withdrawals alongside data reliability flags (`A`, `E`, `I`, `X`).
3. **Our World in Data (OWID):**
   - *Metrics:* Harmonized agricultural water withdrawal records (re-published FAO AQUASTAT data).
4. **UN SDG Global Database (Indicator 6.4.2):**
   - *Metrics:* Official level of water stress (%), sector contributions, and observation reporting status.

📄 Full source notes (portals, release dates, units, coverage, definitions): [`data/raw/SOURCES.md`](data/raw/SOURCES.md)

### Key Data Engineering & Quality Assurance Steps:
* **Entity & Temporal Alignment:** Standardized entities using **UN M49 numeric codes** (`m49`) and **ISO 3166-1 alpha-3** (`ISO3_Code`) across **2001–2023**.
* **Feature Engineering:**
  * Calculated sectoral withdrawal shares (`Agri_Share_Pct`, `Ind_Share_Pct`, `Mun_Share_Pct`).
  * Merged the official **UN SDG 6.4.2** water stress (`Water_Stress_Total_Pct` = withdrawal ÷ (renewable resources − environmental flow requirements)) and categorized countries into 5 tiers (*No Stress <25%* to *Critical Stress >100%*).
  * Calculated the work-plan pressure indicator `Abstraction_to_Renewable_Pct` (UNSD abstraction ÷ UNSD renewable resources × 100), validated against UNSD's published ratio (36 of 36 countries match).
* **Quality Assurance & Flagging (Country-Year Records):**
  * `Any_Definition_Caveat` (**1,104 records**): Preserved methodological footnote codes (`Footnotes_Reference`) for partial coverage or desalinated water inclusion.
  * `Flag_UNSD_FAO_Mismatch` (**147 records**): Flagged rows where UNSD abstraction and FAO withdrawal differ by more than a factor of 10×.
  * `Flag_Sector_Sum_Exceeds_Total` (**46 records**): Flagged accounting discrepancies between sectoral sums and reported totals.
  * `Flag_Negative_Renewable` (**7 records**): Flagged anomalies in renewable volume estimates.

---

## 📖 Data Dictionary (Processed Dataset)
Full metadata and methodological footnotes are documented inside the `Data_Dictionary` and `Footnotes_Reference` tabs of the processed Excel workbook. Key variables include:

| Column Name | Unit / Values | Description |
| :--- | :--- | :--- |
| `m49` / `ISO3_Code` | Numeric / 3-Letter | Standardized UN M49 and ISO3 country identifiers |
| `Year` | `2001 - 2023` | Calendar year |
| `Renewable_Freshwater_10e9_m3` | $10^9\text{ m}^3/\text{year}$ | Total renewable freshwater resources (UNSD) |
| `Total_Withdrawal_FAO_10e9_m3` | $10^9\text{ m}^3/\text{year}$ | Total water withdrawal across all sectors (FAO) |
| `Agri / Ind / Mun_Withdrawal` | $10^9\text{ m}^3/\text{year}$ | Sector-specific water withdrawals |
| `Water_Stress_Total_Pct` | Percentage (`%`) | Official SDG 6.4.2: withdrawal ÷ (renewable resources − environmental flow requirements) |
| `Abstraction_to_Renewable_Pct` | Percentage (`%`) | Work-plan indicator: UNSD abstraction ÷ UNSD renewable resources |
| `Flag_UNSD_FAO_Mismatch` | `True` / `False` | UNSD abstraction and FAO withdrawal differ by >10× |
| `Water_Stress_Category` | Category `1` to `5` | UN SDG 6.4.2 Stress Classification (*No Stress* to *Critical Stress*) |
| `Stress_Obs_Status` | `A` / `E` / `I` / `O` | UN status of the stress value: Reported, Estimated, Imputed, Missing |
| `Stress_Carried_Forward` | `True` / `False` | Stress value is identical to the previous year (last estimate carried forward) |
| `Stress_Distinct_Values` | Count | Number of distinct stress values the country has over 2001–2023 |
| `Stress_Forecastable` | `True` / `False` | Country has ≥ 5 distinct stress values, enough real variation to fit a trend |
| `Any_Definition_Caveat` | `True` / `False` | Indicates if country data has specific methodological footnotes |

---

## 🚀 How to Run the Pipeline & Dashboard
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd data_analysis
   ```
2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. **Run the audit and data cleaning scripts:**
   ```bash
   python src/01_audit_and_profile.py
   python src/02_clean_and_merge.py
   ```
4. **Run the notebooks** (execute `03` before `02` so the 2035 risk map reads the generated forecast output):
   ```bash
   python -m nbconvert --to notebook --execute --inplace notebooks/03_forecast_water_stress.ipynb
   python -m nbconvert --to notebook --execute --inplace notebooks/02_eda_and_maps.ipynb
   ```
5. **Launch the Interactive Streamlit Dashboard:**
   ```bash
   streamlit run dashboard/app.py
   ```

---

## 🖥️ Interactive Dashboard (`dashboard/`)
Built with **Streamlit** and **Plotly**, the dashboard consolidates historical observations, data freshness/reporting statuses, and 2035 projections into an interactive interface featuring:
* **World Map:** Global distribution of water stress tiers and 2035 critical risk probabilities.
* **Country View:** Deep-dive profile per country showing historical stress trends, reporting status markers (*Reported, Estimated, Imputed*), agricultural share, and 2024–2035 forecast fan charts with 80% uncertainty ranges (e.g., Tunisia reaching 97.0% in 2023 and 97.4% central forecast in 2035).
* **Countries at Risk:** Comparative risk table ranking countries approaching the 75% and 100% stress thresholds.

---

## 🗺️ Exploratory Analysis & Geospatial Mapping
Notebook: `notebooks/02_eda_and_maps.ipynb` · Map functions: `src/water_maps.py`

**Maps** (`reports/maps/`: open the `.html` files in a browser for hover, zoom, and the year slider)

| Map | Shows |
| :--- | :--- |
| `map_01_stress_latest` | UN water stress tier of every country (latest available year) |
| `map_02_stress_animation.html` | Animated 2001–2023 stress map with year slider |
| `map_03_agri_share` | Share of water withdrawn for agriculture |
| `map_04_data_freshness` | Year of each country's latest genuine (non-repeated) observation |
| `map_05_critical_risk_2035` | Chance of Critical stress (>100%) by 2035, from the forecast |

**Key Findings**
* **Data Freshness & Repeats:** **33.8%** of available stress values repeat the previous year's value, and for **46 countries** the latest genuine observation dates back to 2010 or earlier.
* **Global Inequality in Stress:** Across 178 countries at their latest available value, the median stress is **10.1%** (119 countries are below 25%), while **16 countries** exceed the Critical threshold (>100%), clustering across **North Africa, the Arabian Peninsula, and Central Asia**.
* **Panel Stability:** In a balanced panel of 159 countries, the Critical group remained constant in size (**15 countries** in both 2001 and 2023).
* **Sectoral Drivers:** Global withdrawals grew **+6%** (from 3,506 to 3,717 billion $\text{m}^3$/year across 152 countries with complete data). **Agriculture** is the largest user in **107 of 179 countries** (vs. Municipal in 45 and Industry in 27) and drives the majority of stress in **17 of the 20 most water-stressed countries** (exceptions include Gulf states like UAE, Qatar, and Bahrain where municipal/services use dominates).

---

## 👥 Team Members
* **Eman Naeem Jamous** – Data Engineering & ETL Pipeline
* **Mohamed Ghassen Boughalmi** – Exploratory Data Analysis & Geospatial Mapping
* **Péter Kovács** – Project Report ([`reports/Project_Report.md`](reports/Project_Report.md))
* **Afzal Mahmud Nakib Khan** – Interactive Streamlit Dashboard & Visualisation
* **Himel Das** – Project Presentation (Slides)