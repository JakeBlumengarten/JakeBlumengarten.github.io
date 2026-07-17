---
title: "Identifying Elite College Football Teams Statistically"
excerpt: "Regression modeling project analyzing whether elite college football teams can be identified using season-level performance metrics rather than reputation."
collection: portfolio
date: 2025-12-04
portfolio_tags: [R, Regression, Prediction, CFB]
github_url: https://github.com/JakeBlumengarten/College_Football_Stats
app_url: https://jakeblumengarten.shinyapps.io/team_report_random/
app_label: Interactive Team Report
header:
  teaser: /images/predwins.png
---

Can elite college football teams be identified from their statistical fingerprint alone — without relying on rankings, brand, or narrative? This project tests that question using two decades of season-level data.

## Overview

Examined whether a small set of performance metrics can reliably separate genuinely elite programs from pretenders across 20+ years of FBS data. The project was motivated by the practical question of how to evaluate program quality in an era of conference realignment and expanded playoff formats.

![Identifying Elite Teams](/images/predwins.png)

## Technical Approach

- Sourced 2004–2025 CFB season data via the `cfbfastR` package in R
- Modeled total season wins as a function of offensive efficiency, defensive performance, turnover margin, and possession structure
- Applied out-of-sample validation to verify whether statistically identified "elite" teams matched historical outcomes
- Built an interactive Shiny app allowing users to explore team statistical profiles by season and conference

## Key Finding

A small cluster of efficiency metrics — particularly defensive points allowed per drive and offensive success rate — reliably identifies elite programs independent of school size or historical prestige.
