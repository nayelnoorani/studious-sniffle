## 🧩 **Phase 0: Environment & Data Foundations**

### **A. Environment Setup**

**1. Project Directory Initialization**

* Create a project root folder named something like `numpy-pandas-bootcamp`.
* Inside, create the following subfolders:

  ```
  /data
      /raw
      /processed
  /notebooks
  /scripts
  /outputs
  /docs
  ```
* Place your `environment.yml` file in the project root.

**2. Create Conda Environment**

* Create a new Conda environment from the `environment.yml`.
* Verify successful creation and list installed packages.

**3. Activate Environment**

* Activate the environment and ensure correct Python version (3.10 or higher recommended).

**4. Register Jupyter Kernel**

* Install `ipykernel` if not included.
* Register this environment as a kernel for Jupyter notebooks (so it appears in VS Code and JupyterLab).

---

### **B. Package Verification**

**5. Test Imports**

* Open a Jupyter notebook (`notebooks/00_environment_check.ipynb`).
* Test imports for:

  * `numpy`
  * `pandas`
  * `matplotlib.pyplot`
  * `seaborn`
* Print version numbers and run a few sanity checks (`np.__version__`, `pd.__version__`, etc.).

**6. Verify Folder Accessibility**

* In the same notebook, confirm read/write access to:

  * `/data/raw`
  * `/data/processed`
  * `/outputs`
* Create and delete a small test file in each to verify permissions.

---

### **C. Repository Setup**

**7. Initialize Git Repository**

* Initialize a Git repo in your project folder.
* Add a `.gitignore` (include data folders, Jupyter checkpoints, and OS-specific junk files).
* Stage and commit all setup files (environment.yml, folder structure, README, etc.).

**8. Connect to GitHub**

* Create a new GitHub repository.
* Add the remote origin.
* Push the initial commit.
* Verify it appears correctly on GitHub.

---

### **D. Data Familiarization**

**9. Create a `data_catalog.md` in `/docs`**

* This file will summarize:

  * Source name
  * Access URL
  * Download method (API / file)
  * File types
  * Key columns
  * Geographic / temporal coverage
  * Intended uses in later phases

**10. Light Data Exploration (subset samples)**
For each dataset:

* **ACS Tables (API):**

  * Identify 2–3 variables to pull (e.g., median income, education level, poverty rate).
  * Note available years and geographic levels.
* **ACS PUMS Microdata:**

  * Review documentation to understand person- and household-level fields.
  * Note file sizes, variable naming patterns, and weights.
* **TIGER/Line Shapefiles:**

  * Identify tract and county shapefiles.
  * Note join keys (`GEOID`, etc.).
* **Zillow (ZORI):**

  * Inspect metadata and available ZIP-level fields.
* **Redfin:**

  * Review CSV schema and typical file structure (price, sqft, etc.).
* **Freddie Mac PMMS:**

  * Note date range, fields (rate, points, product), and update frequency.

**Goal:**
By the end of this step, you’ll have written short summary notes for each dataset and verified at least one small data sample per source (e.g., one ZIP, one county, or one month).

---

### **E. Data Preparation (Preview Step for Phases 1–10)**

**11. Assemble Practice Subsets**

* Extract or download small representative samples:

  * ACS API: one tract-level subset for a single state.
  * Zillow: ZIP-level rent/value data for one metro.
  * Redfin: 1–2 CSVs for one metro.
  * Freddie Mac: one year of weekly data.
  * TIGER shapefile: single-state boundary + tract shapefiles.
* Store these in `/data/raw/sample_datasets/`.

**12. Save Metadata Snapshots**

* Save variable lists or data dictionaries as CSV or JSON.
* These will be used later when building data dictionaries or preprocessing pipelines.

---

### **F. Documentation**

**13. Update `README.md`**

* Include:

  * Overview of the bootcamp
  * Folder structure
  * Setup steps
  * Environment activation instructions
  * How to run notebooks
  * How to add data
  * GitHub usage notes

**14. Optional: Create a Setup Checklist**

* Save as `/docs/phase0_checklist.md`
* Mark off each step as you complete it before moving to Phase 1.

---

### ✅ **Deliverables at the End of Phase 0**

| Deliverable           | Description                                    |
| --------------------- | ---------------------------------------------- |
| `environment.yml`     | Clean, functioning environment file            |
| `/data` folders       | Raw, processed, and outputs subfolders created |
| `README.md`           | Clear project overview and setup guide         |
| Jupyter kernel        | Registered and functional                      |
| GitHub repo           | First commit pushed and verified               |
| `data_catalog.md`     | Dataset descriptions and notes                 |
| Sample data           | Small, ready-to-use subset of each dataset     |
| `phase0_checklist.md` | Optional progress tracker                      |

---

Would you like me to write out the **exact checklist version** (in Markdown format for your `/docs/phase0_checklist.md`) next — so you can use it as a live tracker while you execute these tasks?
