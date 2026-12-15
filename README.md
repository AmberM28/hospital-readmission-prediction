# Hospital Readmission Prediction

## Overview
This project explores whether historical inpatient encounters for people with diabetes can help identify 30-day readmissions. It connects healthcare analytics with supervised machine learning and demonstrates why accuracy alone can be misleading for imbalanced outcomes.

## Business question
How well do classification models distinguish encounters with a recorded readmission within 30 days, and how does class weighting affect the balance between missed positive cases and false positives?

## Approach
- Analyze the distribution of readmission outcomes, age, medication counts and length of stay.
- Recode missing values and construct the binary target.
- Split observations by patient to avoid placing the same patient's encounters in both training and test datasets.
- Fit preprocessing transformations on training data only.
- Compare a majority-class baseline, standard logistic regression, balanced logistic regression and balanced random forest.
- Evaluate accuracy, precision, recall, F1, ROC-AUC and average precision on the same held-out patients.

## Results
Results below are from the revised notebook executed using the supplied public-dataset-formatted CSV. The notebook contains the full evaluation and visualizations.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | Average precision |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Majority baseline | 89.3% | 0.0% | 0.0% | 0.000 | 0.500 | 0.107 |
| Logistic regression | 89.2% | 40.7% | 1.6% | 0.031 | 0.657 | 0.203 |
| Balanced logistic | 65.6% | 16.5% | 54.8% | 0.254 | 0.655 | 0.202 |
| Balanced random forest | 63.9% | 16.6% | 59.0% | 0.259 | 0.664 | 0.192 |

The majority baseline demonstrates that high accuracy can conceal poor detection of readmissions. Balanced models detect more positive outcomes but produce more false positives. Overall discrimination remains limited; no model is ready for clinical use.

## Getting started
1. Download the dataset from the source documented in [data/README.md](data/README.md) and extract `diabetic_data.csv` into the `data/` folder. Raw records are not bundled.
2. Use Python 3.11 or 3.12 in a virtual environment.
3. From the repository root, run:

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

4. Open [hospital_readmission_prediction.ipynb](hospital_readmission_prediction.ipynb) and select **Run All Cells**. Executed aggregate results and charts are already saved in the notebook. [model_results.csv](model_results.csv) provides the model comparison in tabular form.

## Data and attribution
Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). *Diabetes 130-US Hospitals for Years 1999–2008* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5230J. CC BY 4.0.

## Limitations and responsible use
The data are historical and do not represent modern pediatric care. Readmission capture, eligibility definitions, temporal transportability, fairness and calibration require additional evaluation. This project is educational and is not intended for clinical decisions or individual risk scoring. No hospital production data are used in this repository; the raw source is not republished.

## Skills demonstrated
Python, pandas, exploratory data analysis, data quality, feature engineering, patient-group validation, scikit-learn pipelines, imbalanced classification, classification metrics and healthcare data storytelling.

## Development note
The initial project contained exploratory analysis and logistic regression. The portfolio revision adds a group holdout, class weighting and random forest comparison. Results differ from the original because the validation and feature treatment were revised.
