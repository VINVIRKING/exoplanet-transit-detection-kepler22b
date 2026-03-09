# 🪐 Exoplanet Transit Detection — Kepler-22b

> Detecting a planet 600 light-years away using pure statistics.

![Python](https://img.shields.io/badge/Python-3.13-blue)
![NASA](https://img.shields.io/badge/Data-NASA%20Kepler-orange)
![Status](https://img.shields.io/badge/Planet-Confirmed%20✓-brightgreen)

## Result
**Z-score = 15.92** — Kepler-22b statistically confirmed.
NASA's confirmation threshold is 7.1. We got double.

## What This Project Does
We analyzed real NASA Kepler telescope brightness data 
to mathematically confirm the existence of Kepler-22b —
a planet the size of Neptune orbiting a Sun-like star.

## Statistical Pipeline

| Module | Technique | Application |
|--------|-----------|-------------|
| I | Gaussian Distribution | Model stellar brightness noise |
| II | Polynomial Regression | Remove stellar drift |
| III | MLE + Confidence Intervals | Estimate orbital period |
| IV | Z-test + F-test | Confirm planet statistically |
| V | PCA + SVD | Remove telescope instrument noise |

## Output
![Dashboard](plot7_final_dashboard.png)

## Dataset
- **Source:** NASA Kepler Mission via [Lightkurve](https://lightkurve.org)
- **Star:** Kepler-22 (KIC 10593626)
- **Data points:** 1,624 brightness measurements
- **Time range:** 2009–2013

## Tools
```
Python · NumPy · SciPy · Scikit-learn · Matplotlib · Lightkurve
```

## How to Run
```bash
pip install lightkurve
jupyter notebook Exoplanet_Transit_Detection.ipynb
```

## Course
Mathematics & Statistics for Machine Learning (24BSCSMA42)  
B.Tech CSE-AIML · JAIN Deemed-To-Be University
