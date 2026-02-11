# Do NBA Teams Pay a Premium for Scoring?

## Overview
This project investigates whether NBA teams pay players more for scoring (points per game) beyond what is explained by advanced impact metrics and role size.

## Research Question
Does scoring carry an independent salary premium after controlling for efficiency and overall player impact?

## Data
- 2022–23 NBA player salaries and performance data (Kaggle)
- 388 rotation-level players (MP > 10)

## Methodology
1. Filtered to meaningful rotation players.
2. Built ridge regression model predicting salary using:
   - Minutes per game (MP)
   - True shooting percentage (TS%)
   - PER
   - BPM
   - VORP
   - Win Shares (WS)
3. Computed residuals as an overpay index.
4. Conducted multivariate regression including PTS.
5. Compared R² with and without PTS.

## Results
- Base model R²: 0.53
- Model with PTS R²: 0.55
- PTS coefficient ≈ $696,000 per additional PPG (p < 0.001)

## Interpretation
Scoring has a statistically significant independent association with salary, though its incremental explanatory power is modest. This suggests scoring carries a measurable market premium beyond advanced impact metrics.

## Limitations
- Single-season data
- Contract timing effects not modeled
- No playoff data
- Marketability effects not directly measured
