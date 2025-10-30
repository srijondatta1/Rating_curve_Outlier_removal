# Hydrological Rating Curve Analysis Workflow

This project provides a comprehensive Python-based workflow for analyzing hydrological stage-discharge data. The scripts are designed to load raw data, perform extensive preliminary analysis, identify and remove outliers using an optimization-driven approach, fit multiple types of rating curve models, validate results against historical flood data, and generate continuous discharge time series.

The workflow is broken into several modular notebooks, allowing you to run either a full end-to-end analysis or specific parts as needed.

## 🌟 Key Features

* **Preliminary Analysis:** Generates data validation reports, seasonal statistics, and exploratory plots (e.g., hydrographs, FDC, seasonal boxplots).
* **Advanced Outlier Detection:** Includes an optimization module with **15+ statistical and machine learning methods** (e.g., IQR, Z-Score, Isolation Forest, RANSAC, Cook's Distance, EVT) to find the best cleaning method for your specific dataset.
* **Multi-Model Fitting:** Fits **7 different hydrological models** (including standard, modified, and piecewise power-law equations) to the cleaned data.
* **Statistical Diagnostics:** Performs K-Fold Cross-Validation, calculates metrics (R², RMSE, NSE, KGE, PBIAS), and runs advanced diagnostics (Breusch-Pagan, Durbin-Watson) on model residuals.
* **Validation:** Validates the final model's extrapolation accuracy against independent historical flood peak data.
* **Time Series Generation:** Uses the best-fit model(s) to generate a continuous discharge time series from a water level record.
* **Reporting:** Automatically generates detailed summary reports, metadata JSON files, and publication-quality plots for each step.

---

## 🚀 Workflow Options

You can use these scripts in several ways, from a single all-in-one file to a step-by-step modular process.

### Option 1: The Modular "Optimization" Workflow (Recommended)

This is the most thorough approach. You run three scripts in sequence, giving you maximum control and the most optimized result.

* **Step 1: `1_Preliminary_analysis.ipynb`**
    * **Purpose:** Load and explore your raw data.
    * **Action:** Generates validation files, statistical summaries, and exploratory plots. Helps you understand your data's properties (seasonality, gaps, potential issues) *before* analysis.

* **Step 2: `2_Outlier_removal.ipynb`**
    * **Purpose:** Find the best outlier removal method for your data.
    * **Action:** Runs 15+ outlier detection methods. For each method, it saves a cleaned dataset (e.g., `cleaned_IQR.csv`, `cleaned_RANSAC.csv`) to the `optimization_method_csvs` output folder.

* **Step 3: `4_Rating_curve_after_outlier_removal.ipynb`**
    * **Purpose:** Fit all models to all cleaned datasets and find the "best of the best".
    * **Action:** This is a **batch processing** script. It loops through every CSV file created in Step 2, runs the full 7-model fitting analysis on it, and saves the results in a separate folder. Finally, it provides an interactive prompt to help you find which outlier method + model combination produced the best result (e.g., lowest RMSE_CV).

### Option 2: The "All-in-One" Workflow

This workflow uses a single, unified script to perform all steps at once: preliminary analysis, outlier optimization, and model fitting.

* **Run: `6_Extended_workflow_rating_curve_outlier_removal.ipynb`**
    * **Purpose:** A single script for a complete analysis.
    * **Action:** Loads data, runs outlier optimization, fits 6 different models (including Polynomial and Gradient Boosting), performs advanced diagnostics (Durbin-Watson, Breusch-Pagan), validates, and generates a time series, all in one go.
    * *(Note: `5_Extended_worflow_rating_curve_outlier_removal.ipynb` is an earlier version of this script. It has fewer outlier methods (14 vs. 15) and model types (5 vs. 6), and lacks the advanced statistical diagnostics.)*

### Option 3: Simple Model Fitting (No Outlier Removal)

Use this option if you have already cleaned your data or want to see the model results on raw data.

* **Run: `3_Rating_curve_without_outlier_removal.ipynb`**
    * **Purpose:** Fit 7 different hydrological models.
    * **Action:** Loads the `For_rating_curve.xlsx` file directly and fits all 7 models. It does **not** perform any outlier removal.
* **Run: `3_1_Small workflow_rating_curve_without_outlier_removal.ipynb`**
    * **Purpose:** A simplified version for fitting *only* the standard power-law model ($Q = K(H - H0)^m$).

---

## 📂 File Descriptions

* **`1_Preliminary_analysis.ipynb`**: **(Modular Step 1)** Loads all input files for validation, profiling, and exploratory plotting.
* **`2_Outlier_removal.ipynb`**: **(Modular Step 2)** Tests 15+ outlier methods and exports dozens of cleaned CSVs for batch analysis.
* **`3_Rating_curve_without_outlier_removal.ipynb`**: **(Simple Workflow)** Fits 7 models (Power-Law, Fixed/Variable Exponent, Modified Power-Law, Hybrid Log-Quadratic, Exponential, Piecewise) to raw data.
* **`3_1_Small workflow_rating_curve_without_outlier_removal.ipynb`**: **(Simple Workflow)** Fits only the standard power-law model to raw data.
* **`4_Rating_curve_after_outlier_removal.ipynb`**: **(Modular Step 3 - Batch Processor)** Runs the 7 models from script `3` on all cleaned CSVs from script `2`.
* **`5_Extended_worflow_rating_curve_outlier_removal.ipynb`**: **(All-in-One)** An earlier, less feature-rich version of the unified workflow.
* **`6_1_Extended_workflow_rating_curve_outlier_removal.ipynb`**: **(All-in-One - Recommended)** The most advanced all-in-one script (15 outlier methods, 6 fitting models, advanced diagnostics).

---

## ⚙️ Setup & Installation

1.  Ensure you have Python 3.8+ installed.
2.  It is highly recommended to use a virtual environment:
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```
3.  Install the required libraries from the `requirements.txt` file:
    ```bash
    pip install -r requirements.txt
    ```

## 🏃 How to Run

1.  **Place Your Data:**
    * Place your three input files in the folder specified by `INPUT_FOLDER_PATH` in the config.
    * `For_rating_curve.xlsx` (or `.csv`): Must contain Stage and Discharge data.
    * `Water_level.xlsx` (or `.csv`): Must contain continuous daily water levels (MEAN, MAX, MIN).
    * `Floods.xlsx` (or `.csv`): Must contain historical flood peak dates and flows.

2.  **Configure Paths:**
    * Open the `.ipynb` script you want to run (e.g., `1_Preliminary_analysis.ipynb`).
    * Go to the **`USER_CONFIG`** section at the top of the file.
    * Update the `INPUT_FOLDER_PATH` and `OUTPUT_FOLDER_PATH` to match your system.
    * Verify that the column names (e.g., `DISCHARGE_STAGE_COLUMN`) match the headers in your Excel files.

3.  **Run the Notebook:**
    * Run the cells in the notebook from top to bottom.
    * If using the **Modular Workflow (Option 1)**, run the notebooks in order: `1` -> `2` -> `4`. Remember to update the `USER_CONFIG` in each file.

---

## ⚠️ Development Philosophy & AI Acknowledgment

**As the primary maintainer, my goal for this project was to develop a robust, production-ready scientific pipeline for complex hydrological analysis.**

The development of this workflow was assisted by Large Language Models (LLMs), including **Gemini, ChatGPT, Claude, and Copilot**, in addition to standard open-source documentation and web resources. This approach facilitated the orchestration of complex Python libraries (like `pandas`, `scikit-learn`, and `statsmodels`) and the refinement of the core data processing logic, demonstrating a modern, efficient method for building scientific software.
