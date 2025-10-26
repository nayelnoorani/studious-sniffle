## 🧭 **NumPy + Pandas Curriculum → Phase Mapping**

---

### **Phase 0 – Setup & Environment Prep**

**Purpose:** ensure all tooling works and students can move from zero → data ingestion quickly.

**Focus Areas**

* Installing Python, Conda envs, VS Code, Jupyter
* Project folder layout (`raw / processed / outputs`)
* Installing NumPy, Pandas, Matplotlib, SQLAlchemy
* Git + version control
* CLI basics + environment variables
* Mini exercise: download & verify Census and Zillow CSVs

*(No new NumPy/Pandas yet — just setup.)*

---

### **Phase 1 – Python Foundations for Data Work**

**Goal:** strong Python core before NumPy/Pandas.

**Included Concepts**

* Syntax, variables, data types (int, float, list, dict, tuple)
* Control flow: if/else, loops, break/continue
* Comprehensions & lambda functions (→ vectorization foundation)
* Functions, scope, and return values
* File I/O (read/write CSV, JSON, text)
* Working with directories & `os` / `pathlib`
* Exception handling & basic logging
* Virtual env management & Jupyter workflow
* Debugging (`pdb`, `print`, VS Code debugger)
* Profiling (`%timeit`, `cProfile`)

*(Sets up skills for NumPy arrays and Pandas dataframes later.)*

---

### **Phase 2 – NumPy Core Concepts**

**Goal:** fluency in ndarrays and array operations.

**NumPy Modules**

* Array creation (`np.array`, `np.arange`, `np.linspace`, `np.zeros`, `np.ones`)
* Attributes (`ndim`, `shape`, `size`, `dtype`)
* Indexing & slicing basics
* Broadcasting basics + vectorization concept
* Arithmetic ops (+, –, *, /, %, ** etc.)
* Aggregations (`sum`, `mean`, `min`, `max`)
* Random arrays (`default_rng`, `rng.normal`, `rng.choice`)
* Reproducibility (seeding)
* Elementwise comparisons and boolean masks
* Saving & loading arrays (`save`, `load`)

---

### **Phase 3 – Advanced NumPy & Performance**

**Goal:** efficient, memory-aware numerical processing.

**NumPy Modules**

* Fancy indexing & boolean selection
* Structured arrays (heterogeneous fields)
* Linear algebra (`dot`, `matmul`, `linalg.solve`, `svd`)
* Statistical ops (`std`, `var`, `corrcoef`, `cov`)
* Handling NaNs (`np.isnan`, `nanmean`, `nan_to_num`)
* Views vs copies, `reshape`, `ravel`, `flatten`
* Broadcasting rules (advanced)
* Memory optimization (`itemsize`, `nbytes`, `astype`)
* Vectorized UFuncs (`exp`, `log`, `power`, `clip`)
* Profiling performance & avoiding Python loops

---

### **Phase 4 – Pandas Basics & DataFrame Mastery**

**Goal:** build comfort with DataFrame structure & core ops.

**Pandas Modules**

* Creating Series & DataFrames
* Inspecting data (`info`, `describe`, `shape`, `head`, `tail`)
* Index management (`set_index`, `reset_index`)
* Selecting data (`loc`, `iloc`, boolean masking)
* Column access and assignment
* Reading and writing CSV/Excel/JSON files
* Basic summary stats & value counts
* Column renaming & reordering
* Intro to data types & type casting
* Integrating NumPy ops within DataFrames

---

### **Phase 5 – Data Cleaning & Transformation**

**Goal:** clean, normalize, and prepare raw datasets.

**Pandas Modules**

* Handling missing data (`isna`, `fillna`, `dropna`)
* Removing duplicates (`duplicated`, `drop_duplicates`)
* Standardizing column names and types
* String operations (`.str.lower`, `.str.extract`, regex)
* Conditional column creation (`np.select`, `.where`, `.apply`)
* Combining datasets (`concat`, `merge`, `join`)
* Outlier handling & winsorization
* Type conversion (`convert_dtypes`, `astype('category')`)
* Applying functions (`apply`, `map`, `applymap`)
* Data validation (duplicate keys, null ratios)

---

### **Phase 6 – Exploratory Data Analysis (EDA)**

**Goal:** discover patterns and relationships.

**Pandas Modules**

* Descriptive statistics (`mean`, `median`, `quantile`, `std`)
* `groupby` and aggregations (`agg`, `transform`)
* `pivot_table`, `crosstab`
* Correlations (`corr`, `cov`)
* Sorting & ranking (`sort_values`, `rank`)
* Value distributions (`value_counts`, `cut`, `qcut`)
* Simple visualization (`plot`, `hist`, `boxplot`)
* Integrating NumPy stats functions
* Outlier detection and summary tables

---

### **Phase 7 – Advanced Pandas Operations**

**Goal:** handle complex indexes and reshape data.

**Pandas Modules**

* MultiIndex creation and slicing
* Hierarchical aggregations by level
* Reshaping (`melt`, `stack`, `unstack`, `pivot`)
* Rolling & expanding windows (`rolling`, `expanding`, `ewm`)
* Cumulative operations (`cumsum`, `cumprod`)
* Custom aggregations with `agg` and `apply`
* Category management (`Categorical`, ordered categories)
* Time series basics (`to_datetime`, resample, shift)
* Rank-based analytics and window ranking

---

### **Phase 8 – Large-Scale & Efficient Data Handling**

**Goal:** master scaling and memory optimization.

**Pandas & NumPy Modules**

* Chunked processing (`chunksize` in `read_csv`)
* Memory profiling (`memory_usage`) and downcasting
* Using categorical dtypes for compression
* Parquet / Feather I/O (`read_parquet`, `to_parquet`)
* Vectorization vs apply benchmarking
* Parallel execution (Modin/Dask)
* Arrow backend (`mode.dtype_backend = 'pyarrow'`)
* Efficient joins and merges on large datasets
* Writing efficient ETL pipes with `pipe()`
* Interoperability with NumPy & Arrow

---

### **Phase 9 – Integration & Automation**

**Goal:** productionize data flows and interfaces.

**Pandas & Python Modules**

* Pulling data from APIs (Census API, Redfin API)
* Automating reads / transforms / writes
* SQL integration (`read_sql`, `to_sql`, SQLAlchemy)
* Incremental updates and append-only storage
* Logging and error handling in data jobs
* Scheduling (Cron, Prefect, Airflow lite)
* Data validation before load
* Versioning and audit logging (Git + DVC)
* Testing transformations (`assert_frame_equal`)
* Basic reporting (`Styler`, `to_excel`, email reports)

---

### **Phase 10 – Capstone (Data Engineering Project)**

**Goal:** unify NumPy + Pandas into a robust ETL pipeline.

**Integrates Everything**

1. **Ingestion:** automated pull from Census API + Zillow/Redfin feeds
2. **Transformation:** cleaning, joins, derived features (rent-to-income ratios, price growth lags)
3. **Storage:** SQL + Parquet outputs
4. **Computation:** rolling averages, time-lag correlations with NumPy vectorization
5. **Automation:** scheduled ETL job + logging + profiling
6. **Output:** dashboard-ready summary + pipeline documentation

Deliverables: scripts + docs + metrics on performance and data quality.

---

✅ **Cross-check summary:**

* **NumPy Phases = 2–3** (core → advanced)
* **Pandas Phases = 4–9** (fundamentals → engineering)
* **Python fundamentals = Phase 1**
* **System / workflow / deployment = Phases 0 & 10**

---

Here’s a **visual dependency map** (concept flow) for the **NumPy + Pandas Bootcamp**, showing how each set of skills builds on the last. Think of it as a *knowledge graph* spanning Phases 0 → 10 — every arrow (“→”) represents a skill dependency or conceptual leap.

---

## 🧩 **NumPy + Pandas Concept Dependency Map**

```
PHASE 0 — ENVIRONMENT SETUP
    |
    └──> Tooling Foundations
           → (Conda, Jupyter, VS Code, Git)
           → Ensures stable, reproducible runtime for all later phases
    |
PHASE 1 — PYTHON FOUNDATIONS
    |
    ├──> Core Syntax → Data Structures → Functions/Lambdas
    ├──> File I/O → OS/Pathlib → Logging/Debugging
    └──> Profiling → sets stage for performance mindset
    |
    └──> Enables comprehension of array/vector operations
    |
PHASE 2 — NUMPY CORE CONCEPTS
    |
    ├──> Arrays & Dtypes
    │       → Broadcasting (basic)
    │       → Indexing/Slicing
    │       → UFuncs
    │       → Aggregations
    |
    ├──> Random sampling → reproducibility
    └──> Array persistence → np.save / np.load
    |
    └──> Feeds into Pandas numeric engine
    |
PHASE 3 — ADVANCED NUMPY + PERFORMANCE
    |
    ├──> Fancy Indexing & Masking
    ├──> Linear Algebra & Statistics
    ├──> NaN handling & Masked Arrays
    ├──> Memory optimization → dtype management
    └──> Vectorization vs Python loops
    |
    └──> Feeds “vectorized thinking” into Pandas apply/transform
    |
PHASE 4 — PANDAS BASICS & DATAFRAME MASTERY
    |
    ├──> Series & DataFrame creation
    ├──> Indexing (.loc / .iloc)
    ├──> I/O (CSV, Excel, JSON)
    ├──> Basic aggregations, summaries
    └──> Integration with NumPy arrays
    |
    └──> Enables cleaning + joining + analysis stages
    |
PHASE 5 — DATA CLEANING & TRANSFORMATION
    |
    ├──> Missing values (isna, fillna)
    ├──> String ops (regex, extract)
    ├──> Column engineering (apply, map)
    ├──> Merging/Concatenating data
    ├──> Outlier handling
    └──> Type normalization
    |
    └──> Output = clean, joined datasets
    |
PHASE 6 — EXPLORATORY DATA ANALYSIS
    |
    ├──> Descriptive stats, groupby, pivot
    ├──> Correlation & covariances (NumPy reuse)
    ├──> Visualization basics
    ├──> Feature relationships (rent ↔ income)
    └──> Outlier discovery
    |
    └──> Feeds metrics → advanced analysis
    |
PHASE 7 — ADVANCED PANDAS OPERATIONS
    |
    ├──> MultiIndex & hierarchical grouping
    ├──> Rolling / Expanding / Window ops
    ├──> Reshaping (melt, stack, unstack)
    ├──> Custom agg & transform
    └──> Time series resampling
    |
    └──> Enables modeling-style and temporal analytics
    |
PHASE 8 — LARGE-SCALE & EFFICIENT HANDLING
    |
    ├──> Chunked reads / memory profiling
    ├──> Downcasting, categorical dtypes
    ├──> Parquet / Feather I/O
    ├──> Arrow backend, Dask/Modin
    ├──> Vectorization benchmarking
    └──> Efficient joins (hash vs sort merge)
    |
    └──> Feeds performance mindset for ETL automation
    |
PHASE 9 — INTEGRATION & AUTOMATION
    |
    ├──> API ingestion (Census, Redfin)
    ├──> SQL integration (read_sql, to_sql)
    ├──> ETL chaining (pipe, apply)
    ├──> Logging, validation, error recovery
    ├──> Scheduling (Cron / Prefect)
    ├──> Versioning (Git + DVC)
    └──> Testing (assert_frame_equal)
    |
    └──> Creates production-ready workflows
    |
PHASE 10 — CAPSTONE (DATA ENGINEERING PIPELINE)
    |
    ├──> Combine all skills: ingestion → transform → storage → reporting
    ├──> Apply vectorization + optimization on full datasets
    ├──> Produce reproducible, automated pipeline
    └──> Document, log, and validate full lifecycle
```

---

### 🔁 **Concept Flow Summary**

| Concept Family                | Builds On            | Leads To                                 |
| ----------------------------- | -------------------- | ---------------------------------------- |
| **Python Foundations**        | —                    | NumPy, Pandas                            |
| **NumPy Arrays**              | Python loops & lists | Pandas numerical ops, vectorization      |
| **Broadcasting & UFuncs**     | Array fundamentals   | Pandas `.apply`, `.transform` efficiency |
| **Indexing & Masking**        | Array creation       | DataFrame filtering                      |
| **Linear Algebra & Stats**    | Arrays               | Correlation & EDA                        |
| **DataFrame Basics**          | NumPy                | Cleaning & EDA                           |
| **Cleaning & Transformation** | DataFrame ops        | Feature engineering & pipelines          |
| **GroupBy & Aggregation**     | Cleaning             | Advanced analytics, multi-index          |
| **Rolling/Reshaping**         | GroupBy              | Time-series modeling                     |
| **Large-Scale Handling**      | Optimization         | Production ETL                           |
| **Integration & Automation**  | All above            | Final Capstone Pipeline                  |

---

### 🧠 **Key Pedagogical Dependencies**

* **Broadcasting → Vectorization → apply/transform → ETL scaling**
* **Indexing → Filtering → GroupBy → Window functions → Time Series**
* **Dtypes → Memory optimization → Efficient joins → Parquet pipelines**
* **NumPy performance habits → Pandas production readiness**

---

Here’s the **full technical stack** for the NumPy + Pandas Bootcamp, designed for a **Conda-based, GitHub-published workflow**. 

---

## 🧠 **NumPy + Pandas Bootcamp Tech Stack**

---

### **1. Core Environment**

| Component               | Tool / Package                      | Purpose                                                  |
| ----------------------- | ----------------------------------- | -------------------------------------------------------- |
| **Python Interpreter**  | `Python 3.12+`                      | Latest stable version compatible with Conda              |
| **Environment Manager** | `Conda` (via Miniconda or Anaconda) | Virtual environment + dependency isolation               |
| **Version Control**     | `Git`                               | Track code, notebooks, and data changes                  |
| **Repository Hosting**  | `GitHub`                            | Public or private bootcamp repo for publishing materials |
| **IDE / Editor**        | `VS Code`                           | Primary coding & debugging environment                   |
| **Notebook Interface**  | `JupyterLab` or `Jupyter Notebook`  | Interactive exploration + in-class exercises             |

---

### **2. Core Python Libraries**

| Category                 | Packages                                       | Purpose                                    |
| ------------------------ | ---------------------------------------------- | ------------------------------------------ |
| **Numerical Computing**  | `numpy`, `scipy`                               | Arrays, math, stats, and numerical ops     |
| **Data Manipulation**    | `pandas`                                       | DataFrames, cleaning, transformations      |
| **Visualization**        | `matplotlib`, `seaborn`                        | Quick EDA and inline charts                |
| **Performance**          | `numba`, `modin`, `pyarrow`, `dask[dataframe]` | Acceleration, parallelism, efficient I/O   |
| **Data I/O**             | `openpyxl`, `sqlalchemy`, `requests`           | Excel, SQL, and API integration            |
| **Serialization**        | `pyarrow`, `fastparquet`, `h5py`               | Parquet/Feather/HDF5 storage               |
| **Testing & Validation** | `pytest`, `pandas-testing`                     | Automated testing of notebooks and scripts |
| **Logging & Config**     | `loguru`, `python-dotenv`, `pydantic`          | Structured logging, config management      |

---

### **3. Dataset Management**

| Function                       | Tool / Method                                         | Purpose                                         |
| ------------------------------ | ----------------------------------------------------- | ----------------------------------------------- |
| **Raw Data Storage**           | `/data/raw/` folder in repo (Git-ignored large files) | Holds downloaded Census & Real Estate datasets  |
| **Processed Data**             | `/data/processed/`                                    | Cleaned, intermediate files                     |
| **Data Versioning (Optional)** | `DVC` (Data Version Control)                          | Track changes to datasets and processed outputs |
| **API Access**                 | `requests`, `aiohttp` (optional async)                | Pull Census API, Redfin, Zillow data            |
| **ETL Jobs**                   | Python scripts (`src/etl/*.py`)                       | Extraction + cleaning pipelines                 |
| **Scheduling (Optional)**      | `cron`, `Prefect`, or `Airflow-lite`                  | Automate weekly data refresh for Phase 9–10     |

---

### **4. Project Structure (Recommended Layout)**

```
bootcamp/
│
├── environment.yml          ← Conda environment spec
├── README.md                ← Overview and setup instructions
├── .gitignore               ← Ignore data/output files
├── data/
│   ├── raw/
│   ├── processed/
│   └── outputs/
│
├── notebooks/
│   ├── phase01_python_basics.ipynb
│   ├── phase02_numpy_core.ipynb
│   ├── phase03_numpy_advanced.ipynb
│   ├── phase04_pandas_basics.ipynb
│   ├── ...
│
├── src/
│   ├── etl/
│   │   ├── census_api.py
│   │   ├── real_estate_merge.py
│   │   └── utils/
│   ├── analytics/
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
```

---

### **5. Environment Configuration Example**

**`environment.yml`**

```yaml
name: numpy_pandas_bootcamp
channels:
  - conda-forge
  - defaults
dependencies:
  - python=3.12
  - numpy
  - pandas
  - matplotlib
  - seaborn
  - scipy
  - numba
  - pyarrow
  - dask
  - modin
  - sqlalchemy
  - requests
  - openpyxl
  - loguru
  - python-dotenv
  - jupyterlab
  - ipykernel
  - pytest
  - pandas-testing
  - fastparquet
  - pydantic
  - pip
  - pip:
      - dvc
      - prefect
```

---

### **6. GitHub Integration**

| Feature                   | Tool / Setup                          | Purpose                                                        |
| ------------------------- | ------------------------------------- | -------------------------------------------------------------- |
| **Repository Hosting**    | GitHub (public or private)            | Code + notebooks + docs                                        |
| **Branch Strategy**       | `main` (stable) + `dev` (in-progress) | Organized collaboration                                        |
| **Data Exclusion**        | `.gitignore` → `/data/raw/*`          | Keep repo lightweight                                          |
| **Automation (Optional)** | GitHub Actions                        | Linting, environment tests, notebook validation                |
| **Documentation**         | GitHub Pages / MkDocs                 | Publish docs (`/docs`) as course site                          |
| **Environment Repro**     | Upload `environment.yml`              | Recreate environment via `conda env create -f environment.yml` |

---

### **7. Optional Enhancements**

| Category                | Tool                         | Use Case                                       |
| ----------------------- | ---------------------------- | ---------------------------------------------- |
| **Documentation Site**  | `MkDocs` or `Sphinx`         | Host curriculum & guides                       |
| **Data Visualization**  | `Plotly`, `Altair`           | Interactive dashboards for Phase 10            |
| **Experiment Tracking** | `Weights & Biases`, `MLflow` | Optional logging of metrics                    |
| **Containerization**    | `Docker`                     | Run identical setup in cloud environments      |
| **Notebooks → Scripts** | `jupytext`                   | Version-control notebooks as plain `.py` files |
| **Code Quality**        | `ruff`, `black`, `mypy`      | Auto-formatting and linting                    |

---

### **8. Publishing to GitHub Workflow**

1. **Initialize Repo**

   ```bash
   git init
   git remote add origin https://github.com/<user>/numpy-pandas-bootcamp.git
   ```

2. **Environment Setup**

   ```bash
   conda env create -f environment.yml
   conda activate numpy_pandas_bootcamp
   ```

3. **Notebook Kernel Registration**

   ```bash
   python -m ipykernel install --user --name numpy_pandas_bootcamp
   ```

4. **Version Control Workflow**

   ```bash
   git add .
   git commit -m "Initial curriculum setup"
   git push origin main
   ```

5. **Optional: GitHub Pages for Docs**

   * Add `mkdocs.yml` and deploy using GitHub Actions
   * Docs auto-update when pushing to `main`

---

### **9. Security & Reproducibility Practices**

* Keep secrets (API keys for Census/Redfin) in `.env` (gitignored)
* Enforce reproducibility via pinned versions in `environment.yml`
* Use `.gitattributes` for LF line endings
* Add `README.md` with setup, data download, and run instructions

---