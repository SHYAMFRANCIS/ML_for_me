# Project Context: ml_me

## Overview
This repository appears to be a personal workspace for Machine Learning experiments and learning (`ml_me`). The current focus is on **Linear Regression** using the Student Performance Data Set.

## Directory Structure

*   **`linear_regression/`**: Contains the source code and environment configuration for the linear regression experiments.
    *   **`main.py`**: The entry point script. Currently set up to load the student dataset using Pandas and perform initial data inspection.
    *   **`environment.yml`**: Conda environment specification file.
    *   **`student/`**: Directory containing the dataset files (`student-mat.csv`, `student-por.csv`) and documentation (`student.txt`).

## Environment Setup
The project relies on a **Conda** environment named `ml_me_env`.

**Note:** The specified Python version is **3.6**, and it uses older versions of libraries (TensorFlow 1.15, Keras 2.3.1, scikit-learn 0.22.1).

### Installation
To set up the environment, run:
```bash
cd linear_regression
conda env create -f environment.yml
conda activate ml_me_env
```

## Running the Code
The main script can be executed directly via Python:
```bash
python linear_regression/main.py
```

## Current Status & Observations
*   **`linear_regression/main.py`**:
    *   The script imports `pandas`, `numpy`, and `sklearn`.
    *   **Potential Issue**: There is a syntax error in the column selection logic.
        *   Current: `data = [["G1", ...]]` (creates a list of strings).
        *   Likely Intended: `data = data[["G1", ...]]` (selects columns from the DataFrame).
    *   The script attempts to call `.head()` on the list object, which will raise an `AttributeError`.

## Dataset Info
*   **Source**: Student Performance Data Set.
*   **Goal**: Predict student performance (likely `G3` - final grade) based on various attributes like study time, failures, and absences.
*   **Attributes**: Detailed in `linear_regression/student/student.txt`.
