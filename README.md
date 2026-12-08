# CENG 463 – Take-Home Midterm (Enes Başkurt, 300201083)

## Contents
- `CENG463_Midterm.ipynb` – notebook
- `main.tex`, `main.pdf` – LaTeX report source and compiled report
- `figures/`, `tables/` – outputs
- `requirements.txt`, `environment.txt`

## Data
- Classification (Q1, Q2, Q4, Q5): Adult Income, OpenML (name="adult", version=2), stratified subsample of 10,000 rows (seed 42)
- Regression (Q3): California Housing (scikit-learn `fetch_california_housing`)
- Both datasets are downloaded by the notebook on the first run.

## Reproduce
1. Open the notebook in Google Colab (or Jupyter after `pip install -r requirements.txt`).
2. Run all cells in order.
3. Outputs are written to `figures/` and `tables/`.

Random seed: 42. The test set is used only in Q5(e).

To rebuild the report, keep `figures/` next to `main.tex` and compile `main.tex` with LaTeX (for example, `tectonic main.tex`).
