# Sepsis Early Warning System

> For research and education only. Not for clinical use.

Predicting sepsis up to 6 hours before clinical onset from hourly ICU vital signs and lab values.

**Data:** [PhysioNet/CinC Challenge 2019](https://physionet.org/content/challenge-2019/1.0.0/), 40,336 ICU patients from two hospitals (data not stored in this repo).

**Status:** in progress
- [x] Data exploration (`01_explore_data.ipynb`)
- [ ] Challenge utility score
- [ ] Features + patient-level split
- [ ] Gradient-boosting model
- [ ] Hospital A → B test, fairness, calibration, SHAP
- [ ] Alert service (FastAPI, dashboard, Docker, Jenkins)

**First findings:** 7.3% of patients become septic but only 1.8% of hours are positive, so accuracy is misleading. Sepsis rates differ by hospital (A: 8.8%, B: 5.7%).
