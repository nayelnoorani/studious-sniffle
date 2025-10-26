# 🧮 NumPy + Pandas Bootcamp  
**Hands-On Data Analysis & Engineering with the U.S. Census and Real Estate Datasets**

---

## 📘 Overview

Welcome to the **NumPy + Pandas Bootcamp**, a fully hands-on, 10-month program designed to turn you into a proficient **data analyst** and **data engineer**.  
You’ll learn by working directly with **real datasets** — the U.S. Census and Real Estate Market Data — through guided notebooks, practical assignments, and an end-to-end data engineering capstone.

This course emphasizes **practical data fluency**:
- Minimal theory, maximum hands-on work  
- Learning directly from the documentation  
- Realistic data cleaning, transformation, and automation tasks  
- Professional project structure and GitHub workflows  

---

## 🧭 Curriculum at a Glance

| Phase | Focus Area | Core Skills |
|:------|:------------|:------------|
| **0** | Environment Setup | Conda, Jupyter, Git, project scaffolding |
| **1** | Python Foundations | Syntax, functions, loops, profiling |
| **2** | NumPy Core Concepts | Arrays, broadcasting, ufuncs |
| **3** | Advanced NumPy | Memory, linear algebra, vectorization |
| **4** | Pandas Basics | Series, DataFrames, indexing |
| **5** | Data Cleaning | Missing values, merges, transformation |
| **6** | Exploratory Data Analysis | GroupBy, correlations, visualization |
| **7** | Advanced Pandas | MultiIndex, reshaping, rolling windows |
| **8** | Performance & Scalability | Chunked reads, Parquet, Dask/Modin |
| **9** | Automation & Integration | APIs, SQL, ETL scheduling |
| **10** | Capstone Project | Full pipeline: Census + Real Estate |

---

## ⚙️ Tech Stack

| Layer | Tool / Library | Purpose |
|-------|----------------|----------|
| **Core Language** | Python 3.12+ | Primary language |
| **Environment** | Conda | Environment management |
| **Editor** | VS Code / JupyterLab | Development & notebooks |
| **Data Libraries** | NumPy, Pandas | Analysis & transformation |
| **Visualization** | Matplotlib, Seaborn | EDA & charts |
| **Performance** | Numba, Dask, Modin, PyArrow | Parallelization & optimization |
| **I/O & APIs** | SQLAlchemy, Requests, OpenPyXL | SQL & external data |
| **Data Storage** | Parquet, Feather, CSV | Efficient data storage |
| **Automation** | Prefect, DVC (optional) | Pipeline orchestration |
| **Testing** | Pytest, pandas-testing | Validation & unit testing |
| **Logging & Config** | Loguru, python-dotenv | Reproducibility & debugging |

---

## 🧩 Project Structure

```

bootcamp/
│
├── environment.yml            # Conda environment file
├── README.md                  # This file
├── .gitignore                 # Ignore data and cache files
│
├── data/
│   ├── raw/                   # Original Census + Real Estate data
│   ├── processed/             # Cleaned / transformed data
│   └── outputs/               # Aggregates, reports, charts
│
├── notebooks/                 # Interactive labs
│   ├── phase01_python_basics.ipynb
│   ├── phase02_numpy_core.ipynb
│   ├── phase03_numpy_advanced.ipynb
│   ├── phase04_pandas_basics.ipynb
│   ├── ...
│
├── src/
│   ├── etl/                   # Data ingestion & cleaning
│   │   ├── census_api.py
│   │   ├── real_estate_merge.py
│   │   └── utils/
│   ├── analytics/             # Analysis & reporting scripts
│   │   ├── rent_income_ratios.py
│   │   ├── growth_trends.py
│   │   └── visualization.py
│
├── tests/
│   ├── test_numpy_ops.py
│   ├── test_pandas_transforms.py
│
└── docs/
├── syllabus.md
├── datasets.md
├── setup_instructions.md

````

---

## 🧰 Setup Instructions

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/numpy-pandas-bootcamp.git
cd numpy-pandas-bootcamp
````

### 2️⃣ Create and Activate the Conda Environment

```bash
conda env create -f environment.yml
conda activate numpy_pandas_bootcamp
```

### 3️⃣ Register Jupyter Kernel

```bash
python -m ipykernel install --user --name numpy_pandas_bootcamp
```

### 4️⃣ Launch JupyterLab

```bash
jupyter lab
```

### 5️⃣ Verify Installation

Run the setup notebook:

```
notebooks/phase00_environment_check.ipynb
```

You should see confirmations for NumPy, Pandas, and Matplotlib.

---

## 🗃️ Datasets

This bootcamp focuses on **two real-world, open datasets**:

1. **U.S. Census (ACS + API)**

   * [Census Data API](https://api.census.gov/data.html)
   * Demographic, income, and housing data by county or tract.

2. **Real Estate Market Data**

   * [Zillow Research Data](https://www.zillow.com/research/data/)
   * [Redfin Data Center](https://www.redfin.com/news/data-center/)
   * Property values, rent trends, and transaction records.

Students will merge, clean, and analyze these datasets through every phase — from raw ingestion to a fully automated ETL pipeline.

---

## 🧱 Capstone: Data Engineering Pipeline

In **Phase 10**, you’ll build a complete, production-style data pipeline that:

1. **Ingests**: Census API + Zillow/Redfin CSVs
2. **Cleans & Transforms**: Handle nulls, join datasets, compute rent-to-income ratios
3. **Stores**: Write optimized Parquet and SQL tables
4. **Automates**: Run weekly ETL with Prefect or Cron
5. **Reports**: Output dashboard-ready CSVs or charts

Deliverables include:

* Clean, modular Python scripts
* Reproducible environment (`environment.yml`)
* Logs, validation tests, and a concise report

---

## 🧪 Testing

Use **pytest** to validate scripts and transformations:

```bash
pytest -v
```

Tests are organized by library:

* `test_numpy_ops.py` → Core NumPy logic
* `test_pandas_transforms.py` → Data cleaning & joins

---

## 📦 Publishing to GitHub

Typical workflow:

```bash
# Stage and commit changes
git add .
git commit -m "Phase 3 notebooks and updates"

# Push to GitHub
git push origin main
```

Optionally enable:

* **GitHub Actions** → Run linting & tests automatically
* **GitHub Pages / MkDocs** → Publish docs from `/docs`

---

## 🧹 Data Hygiene & Security

* All large datasets live under `/data/raw` and are **.gitignored**
* API keys (for Census or Redfin) stored in `.env` → **never** committed
* Always document data source, download date, and transformations in `/docs/datasets.md`
* Keep processed data reproducible via script, not manual edits

---

## 🧭 Recommended Learning Flow

1. Work sequentially through `notebooks/phaseXX_*.ipynb`
2. Consult the [NumPy Docs](https://numpy.org/doc/stable/) and [Pandas Docs](https://pandas.pydata.org/docs/) constantly
3. Recreate examples from the documentation using your dataset
4. Progressively automate your workflows (ETL scripts → pipelines)
5. Finalize your capstone project and publish it to your portfolio

---

## 🤝 Contributing

Pull requests, improvements, and dataset integrations are welcome!
If you’re an instructor or student extending the bootcamp:

* Fork the repository
* Create a new branch (`feature/new-module`)
* Submit a PR with a concise description

---

## 📄 License

This bootcamp is distributed under the **MIT License**.
See `LICENSE` for details.

---

**© 2025 NumPy + Pandas Bootcamp**
Designed for hands-on learning, data engineering fluency, and real-world relevance.