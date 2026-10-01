# ML_for_me

![Python](https://img.shields.io/badge/language-Python-blue)
![scikit-learn](https://img.shields.io/badge/library-scikit--learn-orange)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)

Hands-on machine-learning practice: predicting student final grades (**G3**) with scikit-learn `LinearRegression` on the UCI Student Performance dataset (Math course).

## Features

- Loads `student/student-mat.csv` (`;`-separated) and selects features `G1`, `G2`, `studytime`, `failures`, `absences` to predict `G3`.
- 90/10 train/test split via `train_test_split`.
- Prints R² score, coefficients, intercept, and per-sample predicted vs actual values.
- Ships the dataset, attribute documentation (`student/student.txt`), and the original R merge script (`student/student-merge.R`).
- Conda environment spec (`environment.yml`) for a reproducible Python 3.6 / TF 1.15 / sklearn 0.22 setup.

## Tech Stack

- Python 3.6 (per `environment.yml`)
- pandas, numpy, scikit-learn 0.22.1
- TensorFlow 1.15 / Keras 2.3.1, matplotlib, Jupyter (available in the env, not yet used by `main.py`)
- Dataset: UCI Student Performance (Math: `student-mat.csv`, Portuguese: `student-por.csv`)

## Structure

```text
ML_for_me/
├── main.py                    # full pipeline: load → split → fit → score → print predictions
├── environment.yml            # conda env (ml_me_env)
├── .gitignore
├── linear_regression/
│   ├── main.py                # earlier/partial duplicate of the pipeline (ends after split)
│   └── environment.yml        # same conda env spec
└── student/
    ├── student-mat.csv        # Math course records (used by main.py)
    ├── student-por.csv        # Portuguese course records (reference)
    ├── student.txt            # attribute documentation for both datasets
    └── student-merge.R        # original R script joining the two datasets
```

## Installation

```bash
git clone https://github.com/SHYAMFRANCIS/ML_for_me.git
cd ML_for_me
conda env create -f environment.yml
conda activate ml_me_env
```

> Note: the pinned stack (Python 3.6, TF 1.15, sklearn 0.22) is dated and may not install on newer OS/Python toolchains. For a quick modern run, `pip install pandas numpy scikit-learn` in any Python 3.8+ env is enough for `main.py`'s imports.

## Usage

Run from the repo root (the script uses the relative path `student/student-mat.csv`):

```bash
python main.py
```

Expected output (values vary by random split):

```text
0.87...
coefficient :
 [0.13... 0.85... ...]
intercept :
 [...]
<predicted> <features> <actual>
...
```

## Examples

Core training snippet (`main.py`):

```python
data = pd.read_csv("student/student-mat.csv", sep=";")
data = data[["G1", "G2", "G3", "studytime", "failures", "absences"]]

predict = "G3"
x = np.array(data.drop([predict], 1))
y = np.array(data[predict])

x_train, x_test, y_train, y_test = sklearn.model_selection.train_test_split(x, y, test_size=0.1)

linear = linear_model.LinearRegression()
linear.fit(x_train, y_train)
print(linear.score(x_test, y_test))
```

> Known issues (learning repo, fixes welcome): `data.drop([predict], 1)` uses the old positional-axis form removed in pandas ≥ 1.0 — use `data.drop([predict], axis=1)`. `linear_regression/main.py` additionally unpacks the split into the wrong variable order and stops before fitting.

## Configuration

- `test_size=0.1` in the `train_test_split` call controls the train/test ratio.
- Feature list `["G1","G2","G3","studytime","failures","absences"]` and target `G3` are hardcoded in `main.py`.

## Contributing

1. Fork and create a feature branch.
2. Fixes welcome: modernize the pandas `drop` call, finish `linear_regression/main.py`, add a `requirements.txt`.
3. Open a pull request.

## License

GNU GPLv3 — see [LICENSE](LICENSE).
