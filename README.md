# NFL Super Bowl Winner Prediction Model

A machine learning project that predicts NFL Super Bowl winners using logistic regression and 10 years of historical game data (2015-2024).

## Overview

This project analyzes NFL regular season performance to predict Super Bowl winners. Using statistical analysis and machine learning, the model identifies key performance indicators that distinguish championship teams from the rest of the league.

**Key Question:** Can we predict Super Bowl winners based on regular season statistics?

## Features

- **Comprehensive Data Analysis:** Processes 10 years of NFL data (320+ team-seasons from 2015-2024)
- **Advanced Feature Engineering:** Creates 10+ derived metrics including:
  - Win percentage and point differential
  - Home/away performance splits
  - Close game performance (wins within 7 points)
  - Blowout wins (14+ point margins)
  - Late-season momentum (weeks 10-17)
  - Strength of schedule
- **Statistical Validation:** Rigorous feature selection using ANOVA F-tests and VIF analysis
- **Real-time Predictions:** Applies trained model to current 2025 season data

## Technologies Used

- **Python 3.12**
- **pandas** - Data manipulation and analysis
- **scikit-learn** - Machine learning (LogisticRegression, StandardScaler)
- **statsmodels** - Statistical testing (VIF analysis)
- **nfl_data_py** - NFL data API
- **NumPy** - Numerical computations

## Installation

1. Clone the repository:
```bash
