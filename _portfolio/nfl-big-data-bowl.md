---
title: "NFL Big Data Bowl 2025 — Play Prediction"
excerpt: "Machine learning submission utilizing XGBoost to predict player movements after the football is thrown using NFL tracking data."
date: 2025-12-12
portfolio_tags: [Python, XGBoost, ML, Tracking Data]
github_url: https://github.com/JakeBlumengarten/NFLBDB
collection: portfolio
header:
  teaser: /images/big-data-bowl-transparent.png
---

Official submission to the NFL's Big Data Bowl 2025 Prediction Competition. The core objective was to predict player movements and end positions on passing plays using pre-snap and in-flight tracking data.

## Overview

Leveraged NFL Next Gen Stats tracking data from the 2023 season to model post-throw player movement patterns (dx, dy) — predicting where receivers and defenders would be at the moment of pass arrival. The challenge required handling high-dimensional spatiotemporal data across thousands of plays.

## Technical Approach

- Sourced and processed player tracking data at 10 frames-per-second for all passing plays in the 2023 NFL season
- Engineered pre-throw features: player velocity, acceleration, separation, route depth, and formation context
- Built and tuned **XGBoost** regression models to predict post-throw movement deltas (dx, dy) for each tracked player
- Generated animated play visualizations directly from the tracking data to illustrate predicted vs. actual outcomes
- Validated predictions using out-of-sample plays with MAE and spatial error metrics
