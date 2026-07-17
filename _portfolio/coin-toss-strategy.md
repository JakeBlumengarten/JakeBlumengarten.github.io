---
title: "Coin Toss Strategy in College Football"
excerpt: "Statistical modeling project evaluating the strategic decision of whether to receive the opening kickoff using drive-level logistic regression."
date: 2025-06-12
portfolio_tags: [R, Logistic Regression, Shiny, CFB]
github_url: https://github.com/JakeBlumengarten/CoinToss
app_url: https://jakeblumengarten.shinyapps.io/final_report/
app_label: Interactive Report
collection: portfolio
header:
  teaser: images/cointoss.png
---

Evaluated the strategic decision of whether to receive the opening kickoff in college football — a question that sounds simple but has meaningful implications for drive efficiency, scoring probability, and game-planning.

## Overview

Using multi-season play-by-play data from the `cfbfastR` package, this project modeled drive-level scoring probabilities as a function of initial possession conditions. The goal was to give coaching staff a data-backed framework for making coin toss decisions against specific opponents.

![Coin Toss Strategy](/images/cointoss.png)

## Technical Approach

- Sourced and cleaned multi-season CFB play-by-play data in R using `cfbfastR`
- Built **drive-level logistic regression models** incorporating starting field position, opponent defensive efficiency, and game-situation variables
- Achieved **over 90% accuracy** in assessing scoring probabilities given initial possession conditions
- Generated interactive dashboard reports in R/Shiny for direct delivery to football staff
- Produced opponent-specific game prep reports (e.g., Florida vs. Alabama pre-game analysis)

## Key Finding

Receiving the kickoff is not uniformly advantageous — opponent defensive efficiency and field position variance under different kicking conditions create meaningful edge cases where deferring is the statistically optimal choice.
