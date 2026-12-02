# Freight Rate Prediction

Predicts the `posted_rate` (total $ for a load) for the 12,000 Nov-Dec 2025 loads in `data/validation.csv`, trained on 48,000 loads from Jan-Oct 2025.

Everything lives in one notebook, [`freight-rate-prediction.ipynb`](freight-rate-prediction.ipynb): data exploration, cleaning, feature engineering, model comparison, final training, predictions and the official scorer.
The committed notebook contains the outputs of the run that produced the submitted files.

- **Video walkthrough (Loom):** <https://www.loom.com/share/5897d662a510418eafaaf877cf3ec52b>
- **Report:** [`report/freight_rate_report.pdf`](report/freight_rate_report.pdf) (also as [`.docx`](report/freight_rate_report.docx))

## Results

| Validation split | MAPE | MAE |
| --- | --- | --- |
| Time fold 1: train Jan-Jun, test Jul-Aug | 1.54% | $35.70 |
| Time fold 2: train Jan-Aug, test Sep-Oct | 1.42% | $33.69 |
| City holdout: 8 cities never seen in training | 1.45% | $35.14 |

Chosen model: **spline ridge + LightGBM on its residuals, with a time trend** (average time-fold MAPE 1.48%, vs 1.82% for plain LightGBM and 3.11% for a lane-average baseline).
All models tried are in [`model/validation_results.csv`](model/validation_results.csv).

![December chart](scorer_results/candidate_december.png)

## Submission files

| File | What |
| --- | --- |
| `validation_predictions.csv` | `load_id,predicted_rate` for all 12,000 validation loads |
| `data/december_chart_inputs.csv` | the 31 December predictions for the fixed Lexington to Fort Wayne load |
| `scorer_results/candidate_december.png` | chart created by `score.py` |
| `report/freight_rate_report.pdf` (and `.docx`) | full report: data findings, data quality, validation and split approach, model choice, results, December chart and notebook screenshots |
| `model/freight_rate_model.joblib` | the trained model |

## How to run

Python 3.10+.

```bash
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace freight-rate-prediction.ipynb
```

Or open the notebook and use Run All. It needs no GPU or internet and takes about 3-5 minutes on a laptop CPU.
It reads the inputs from `data/` and writes `validation_predictions.csv`, `data/december_chart_inputs.csv`, `model/` and `scorer_results/`, then runs the scorer:

```bash
python score.py --predictions validation_predictions.csv --december-predictions data/december_chart_inputs.csv
```

**On Kaggle:** upload `data/train_test.csv`, `data/validation.csv`, `data/validation_predictions_template.csv` and `score.py` as a dataset, add it as input to the notebook and Run All.
The outputs appear under `/kaggle/working`.

## Approach

### Key findings

- Total rate is close to proportional to distance (correlation 0.91), so the model predicts `log(rate per mile)` and multiplies back by distance. Rate per mile falls with distance (fixed cost per load) and differs by equipment.
- `quote_signal` is target leakage: within each month it is an almost exact copy of $/mile, but the sign flips between months and it is pure noise in August and in Nov-Dec. It is dropped.
- Prices follow `market_index` (with a weekly cycle), drift up about 0.6% per month, and rise about 4% over the last four weeks of every quarter.
- 8 validation cities never appear in training. Location effects are smooth across neighbouring cities, so coordinates are used instead of city names.

### Data quality

- Negative weights (sign errors): absolute value. Missing weights: training median plus a flag. Weights at the 47,500 lb cap: flagged.
- Missing `market_index`: that day's mean plus a flag.
- 677 corrupted rates (1.4%), far below or above the normal $/mile for similar loads, removed from training only.

### Validation and model choice

- The task is a forecast for unseen months and includes unseen cities, so a random split would be optimistic. Two forward time folds (each predicting two months ahead) and a city holdout are used instead.
- Tree models cannot extrapolate a time trend: for future dates they predict the last level seen. The hybrid lets a spline ridge model carry the trend forward, and LightGBM learns the remaining non-linear effects from its residuals without seeing the trend.
- The model with the best average time-fold MAPE is selected automatically and refit on all cleaned training data.

**Known limitation:** no holiday effect could be learned from the training months, so holidays such as Christmas are priced like normal days.

## Repository layout

```text
freight-rate-prediction.ipynb   the full pipeline, with outputs
score.py                        provided scorer
requirements.txt
data/                           provided inputs + filled December chart inputs
validation_predictions.csv      submission
scorer_results/                 scorer chart
model/                          trained model + validation scores
report/                         full written report (PDF and DOCX)
```
