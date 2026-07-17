---
title: "Evaluating the Impact of Dual-Threat Quarterbacks"
excerpt: "Econometric analysis of whether quarterback mobility provides independent value beyond traditional passing statistics and team strength."
collection: portfolio
date: 2026-01-01
portfolio_tags: [R, Econometrics, Regression, CFB]
report_url: http://rpubs.com/jakeblum54/1383724
report_label: Full Analysis
header:
  teaser: /images/dualthreat.png
---

As college football offenses have evolved to feature more mobile quarterbacks, the question of whether rushing ability provides *independent* value — beyond what can be explained by passing efficiency and team quality — becomes increasingly important for evaluation and recruiting.

## Overview

Modeled passing QBR as a function of passing efficiency, rushing production, team context, and competition level using game- and season-level data from FBS quarterbacks. The central question: does dual-threat ability show up as a statistically significant independent predictor of performance?

![Dual-Threat Quarterbacks](/images/dualthreat.png)

## Technical Approach

- Assembled a multi-season dataset of FBS quarterback performance using `cfbfastR`
- Engineered features capturing rushing contribution (yards, attempts, scramble rate) distinct from designed passing plays
- Controlled for team offensive line quality, strength of schedule, and opponent pass defense
- Applied multivariate regression with VIF-based multicollinearity checks and LASSO-guided variable selection
- Tested robustness across season-level and game-level samples

## Key Finding

Quarterback mobility contributes measurable independent value in certain game contexts — particularly against elite pass defenses — though the effect size varies significantly by competition level and offensive system.
