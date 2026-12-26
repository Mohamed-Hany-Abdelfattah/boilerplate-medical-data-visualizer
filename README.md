# Medical Data Visualizer

freeCodeCamp **Data Analysis with Python** Certification — Project 3.

## Description

Visualize and calculate from medical examination data (`medical_examination.csv`) using pandas, matplotlib, and seaborn, exploring the relationship between cardiovascular disease (`cardio`) and body measurements, blood markers, and lifestyle choices.

## What was done

- Added an `overweight` column: BMI = weight (kg) / height (m)^2, with 1 if BMI > 25, else 0
- Normalized `cholesterol` and `gluc`: value 1 (normal) set to 0 (good), values above 1 set to 1 (bad)
- Categorical plot (`catplot.png`): counts of good/bad outcomes for cholesterol, gluc, smoke, alco, active, and overweight, split by `cardio`, using `pd.melt` + `sns.catplot`
- Heat map (`heatmap.png`): filtered incorrect data (ap_lo > ap_hi, height/weight outside the 2.5th–97.5th percentiles), then plotted the correlation matrix with an upper-triangle mask using `sns.heatmap`

## Run

```bash
pip install seaborn pandas matplotlib
python main.py
```

`main.py` generates `catplot.png` and `heatmap.png` and runs the unit tests in `test_module.py` automatically (4 tests).
