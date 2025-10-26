Here are **5 minimal-yet-complete dataset bundles** (one per theme) that can carry learners through Phases 1–9 (ingest → clean → transform → EDA → advanced Pandas/NumPy → large-scale handling → SQL/ETL → automation). Each bundle keeps the number of sources small while still enabling joins, time series, categoricals, geospatial, chunked/big-data work, and API automation.

### 1) Cryptocurrency (on-chain + markets)

* **Google BigQuery Public Blockchain** (Bitcoin/Ethereum, etc.) — block/tx data for joins, windows, heavy groupbys, partitioned queries. ([Google Cloud][1])
* **CoinGecko API** — prices, market caps, volumes (historical + live) for time-series joins to on-chain activity; free tier available. ([CoinGecko API][2])

> Minimal, powerful combo: on-chain (BigQuery) + market API (CoinGecko) covers everything from vectorized feature creation to automated daily refresh jobs.

---

### 2) U.S. Census (tabular + microdata + geospatial)

* **ACS Tables via Census Data API** — tract→state indicators (income, education, housing, etc.) for joins/pivots/time-series. ([Census.gov][3])
* **ACS PUMS Microdata** — person/household-level files for column engineering, weights, and large-file chunking. ([Census.gov][4])
* **TIGER/Line Shapefiles/Geodatabases** — geographies (tract, county, place) to practice spatial keys and merges. ([Census.gov][5])

> Three sources suffice to practice stitching: API pulls (automation), microdata (big/columnar), and shapes (joins/aggregation by geography).

---

### 3) IoT (environment + traffic + weather)

* **OpenAQ API** — air-quality sensor readings (PM2.5, NO₂, etc.) for streaming-style pulls and time windows. ([OpenAQ Docs][6])
* **City of Austin Traffic Sensors (Socrata API)** — counts/speeds from road detectors; perfect for API paging, dirty timestamps, and device joins. ([City of Austin Open Data Portal][7])
* **NOAA Integrated Surface Database (ISD)** — hourly weather from 20k+ stations; large, messy, ideal for chunked ingest and feature lags. ([NCEI][8])

> This trio enables multi-source time-alignments (AQ ↔ traffic ↔ weather), rolling windows, and robust pipeline orchestration.

---

### 4) Retail (transactions + products + households)

* **dunnhumby — The Complete Journey** — multi-table retail basket data (households, transactions, products, promos) for classic joins and customer analytics. ([dunnhumby][9])
* **Instacart 2017 Online Grocery** — 3M+ orders to push vectorization, market-basket features, and performance tuning. ([tech-at-instacart][10])
* *(Optional swap/augment)* **UCI Online Retail II** — 1M+ transaction rows including cancellations/returns for data cleaning pitfalls. ([UCI Machine Learning Repository][11])

> Two datasets already cover “wide & deep”; add UCI OR-II only if you want gnarly cleaning and invoice-level edge cases.

---

### 5) Healthcare (synthetic EHR + hospitals + codes)

* **Synthea Synthetic Patients** (CSV/FHIR) — encounters, conditions, meds, labs; rich relational joins without PHI barriers. ([synthetichealth.github.io][12])
* **CMS Care Compare (Hospitals)** — facility attributes/outcomes to enrich Synthea by location and perform facility-level aggregations. ([CMS Data][13])
* **ICD-10-CM Code Files** — authoritative diagnosis code lookups for dimensional joins and data validation. ([CDC][14])

> This set supports end-to-end EHR-style analytics (patient-level ↔ facility-level), controlled vocabularies, and repeatable ETL jobs.

---

If you want, I’ll map each bundle to specific **Phase-by-Phase exercises** (e.g., which tables/endpoints to use for GroupBy labs, rolling/lag labs, chunked Parquet ETL, and scheduled API pulls) next.

[1]: https://cloud.google.com/blog/topics/public-datasets/bitcoin-in-bigquery-blockchain-analytics-on-public-data?utm_source=chatgpt.com "Bitcoin in BigQuery: blockchain analytics on public data"
[2]: https://docs.coingecko.com/?utm_source=chatgpt.com "CoinGecko API: Introduction"
[3]: https://www.census.gov/programs-surveys/acs/data/data-via-api.html?utm_source=chatgpt.com "American Community Survey Data via API"
[4]: https://www.census.gov/programs-surveys/acs/microdata/documentation.html?utm_source=chatgpt.com "PUMS Documentation"
[5]: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html?utm_source=chatgpt.com "TIGER/Line Shapefiles"
[6]: https://docs.openaq.org/?utm_source=chatgpt.com "OpenAQ Docs: OpenAQ API Docs"
[7]: https://data.austintexas.gov/Transportation-and-Mobility/Radar-Traffic-Counts/i626-g7ub?utm_source=chatgpt.com "Radar Traffic Counts | Open Data | City of Austin, Texas"
[8]: https://www.ncei.noaa.gov/products/land-based-station/integrated-surface-database?utm_source=chatgpt.com "Global Hourly - Integrated Surface Database (ISD)"
[9]: https://www.dunnhumby.com/source-files/?utm_source=chatgpt.com "dunnhumby Source Files"
[10]: https://tech.instacart.com/3-million-instacart-orders-open-sourced-d40d29ead6f2?utm_source=chatgpt.com "3 Million Instacart Orders, Open Sourced | by Jeremy Stanley"
[11]: https://archive.ics.uci.edu/ml/datasets/online%2Bretail%2BII?utm_source=chatgpt.com "Online Retail II"
[12]: https://synthetichealth.github.io/synthea/?utm_source=chatgpt.com "Synthea - GitHub Pages"
[13]: https://data.cms.gov/provider-data/topics/hospitals?utm_source=chatgpt.com "Hospitals | Provider Data Catalog"
[14]: https://www.cdc.gov/nchs/icd/icd-10-cm/files.html?utm_source=chatgpt.com "ICD-10-CM Files | Classification of Diseases, Functioning, ..."


Excellent — you’re asking for a **real-estate-focused dataset bundle** that can substitute the healthcare one and still span all 9 technical phases (cleaning, joins, time series, automation, etc.), *without* reusing ACS/Census data.

Here’s the replacement option, constructed carefully for maximum realism, public accessibility, and technical breadth with minimal sources:

---

### **5) Real Estate & Rental Markets (property values, rents, transactions)**

#### **Primary Datasets**

1. **Zillow Research Data (ZTRAX + Zillow Observed Rent Index, ZORI)**

   * **Content:** Monthly median rent values and property value estimates by ZIP, city, and metro.
   * **Use Cases:**

     * Time-series manipulation (resampling, rolling averages, pct change)
     * Geographic merges (ZIP ↔ city ↔ county)
     * Visualization of trends and correlations
   * **Access:** [https://www.zillow.com/research/data/](https://www.zillow.com/research/data/)

2. **Redfin Data Center (Home Sales & Price Index)**

   * **Content:** Transaction-level and summary data (price, sq ft, DOM, property type).
   * **Use Cases:**

     * Joining to Zillow rent/value data
     * Outlier cleaning (extreme DOM or price/sq ft)
     * Deriving ROI metrics for property markets
   * **Access:** [https://www.redfin.com/news/data-center/](https://www.redfin.com/news/data-center/)

3. **Freddie Mac PMMS / Housing Affordability Data**

   * **Content:** Weekly mortgage rate and affordability index data.
   * **Use Cases:**

     * Time alignment with price trends
     * Correlation and lag analysis between rates and values
   * **Access:** [https://www.freddiemac.com/pmms](https://www.freddiemac.com/pmms)

---

#### **Why this trio works for Phases 1–9**

| Phase | Core Learning Element           | Dataset Involved                                    |
| ----- | ------------------------------- | --------------------------------------------------- |
| 2–3   | NumPy vectorization, window ops | Zillow & Redfin price arrays                        |
| 4–5   | Cleaning, joining, merging      | Zillow ↔ Redfin ↔ Freddie Mac                       |
| 6     | EDA & correlation               | Rent vs. mortgage rates                             |
| 7     | Rolling & time-lag analysis     | Freddie Mac weekly → Zillow monthly                 |
| 8     | Large-scale chunked CSVs        | Zillow & Redfin historical archives                 |
| 9     | Automation / APIs               | Scheduled pulls from Redfin & Freddie Mac endpoints |

---

#### **Optional Enhancers (for Phase 9+)**

* **FRED API** – Housing Starts & CPI for contextual macro-data ([https://fred.stlouisfed.org/](https://fred.stlouisfed.org/))
* **OpenStreetMap (OSM) extracts** – For optional geospatial joins (latitude/longitude to ZIP or tract).

---

This minimal three-dataset setup gives you:

* Temporal (monthly + weekly) variation,
* Geographic depth (ZIP → City → Metro),
* Relational joins (price ↔ rent ↔ mortgage),
* Large-file handling (Zillow’s archives), and
* API-based automation (Redfin/Freddie Mac).

Would you like me to now **map all five bundles** (Crypto, Census, IoT, Retail, Real Estate) to **specific hands-on activities per phase** (e.g., “Phase 5 cleaning task: detect rent outliers in Zillow ZORI”)?
