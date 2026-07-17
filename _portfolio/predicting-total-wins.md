---
title: "College Football Total Wins Prediction Model"
excerpt: "Season-level linear regression model using LASSO, VIF analysis, and AIC backward elimination to predict CFB team wins from efficiency metrics."
collection: portfolio
date: 2025-12-12
portfolio_tags: [R, LASSO, Linear Regression, CFB]
app_url: https://jakeblumengarten.shinyapps.io/predict_total_wins/
app_label: Wins Predictor
app_url_2: https://jakeblumengarten.shinyapps.io/team_report_random/
app_label_2: Team Report
header:
  teaser: /images/winsmodel.png
---

A rigorous season-level prediction model spanning 20+ years of college football data, built to identify which offensive and defensive efficiency metrics are the strongest predictors of total wins — and to give users an interactive tool for exploring those relationships.

## Overview

The model was designed not just to predict wins but to expose *which* metrics actually matter — separating noise statistics from genuine performance signal. The emphasis on principled feature selection (LASSO, VIF, AIC elimination) mirrors the methodological standards of applied econometrics.

![Total Wins Prediction Model](/images/winsmodel.png)

## Technical Approach

- Automated data ingestion, cleaning, and aggregation using the `cfbfastR` API in R, covering 2004–2025
- Applied **LASSO regression** for initial feature selection, shrinking noise predictors to zero
- Used **Variance Inflation Factors (VIF)** to diagnose and eliminate multicollinearity between correlated efficiency metrics
- Performed **AIC-based backward elimination** to arrive at a parsimonious, interpretable final model
- Deployed two interactive Shiny apps: a standalone wins predictor and a full team profile report

## Key Finding

Offensive explosiveness (EPA per play) and defensive yards-per-play allowed are the two dominant predictors of total wins, with turnover margin serving as a meaningful secondary predictor. Traditional yardage totals add little predictive value once efficiency is controlled for.
