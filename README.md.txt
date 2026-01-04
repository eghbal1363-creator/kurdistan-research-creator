# COVID-19 SEIR Modeling in Kurdistan Province (Updated)

This repository contains updated code and synthetic data to reproduce the SEIR model results from the revised study on COVID-19 epidemic dynamics in Kurdistan Province, Iran (Feb–Apr 2020).

## Updates in this Version
- Uses absolute numbers instead of population ratios for clearer interpretation.
- Added 95% confidence interval (CI) for the Infected compartment using Monte Carlo simulation (300 simulations with beta variability).
- Marked intervention onset on day 25 (March 16, 2020) with a dashed line.
- Improved plot aesthetics for publication quality.

## Files
- `seir_arima_analysis.py`: Python script for SEIR model, Monte Carlo CI, and figure generation.
- `covid19_kurdistan_seir.jpg`: High-resolution generated figure showing S, E, I (with 95% CI), R, and intervention onset.
- `synthetic_hospitalizations.csv`: Synthetic daily hospitalization data preserving trends of the original anonymized series (for potential ARIMA analysis).
- `requirements.txt`: Exact package versions for reproducibility.

## Instructions to Reproduce
1. Create a virtual environment (recommended):
