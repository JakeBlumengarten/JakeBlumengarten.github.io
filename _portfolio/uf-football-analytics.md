---
title: "UF Football Analytics Platform"
excerpt: "End-to-end analytics system supporting transfer portal evaluation and opponent preparation for UF Football's personnel and strategy departments."
date: 2026-05-01
featured: true
portfolio_tags: [Python, Streamlit, Azure, PyTorch, Keras, SQL, ML]
header:
  teaser: /images/gators.png
collection: portfolio
---

An end-to-end analytics system built to support UF Football's personnel and strategy departments across the full recruiting and game-preparation cycle.

## Transfer Portal Pipeline

Automated pipeline delivering live-updated, multi-source enriched player profiles to personnel staff throughout portal days. The system aggregates data from multiple sources with intelligent caching and fallback strategies to ensure reliability during high-traffic portal windows.

## Interactive Scouting Dashboard

Interactive player scouting dashboard (Streamlit, deployed on Azure) providing coaching and scouting staff real-time access to:
- Player profile cards with consolidated evaluation data
- Position leaderboards for comparative player assessment
- Snap count breakdowns and roster composition analytics

## Opponent Advance Report Automation

Weekly automated opponent advance reports translating play-by-play data into:
- Coverage tendency tables and defensive scheme breakdowns
- Personnel grouping usage and formation tendencies
- Run/pass split analysis by down, distance, and field zone

## ML Analysis

Machine learning models (PyTorch, Keras) for route concept recognition and route prediction analysis, providing additional quantitative signal for opponent scouting.

### Analytics Grading — Sample Output

Player grades are computed from tracking data across multiple performance dimensions. The chart below shows an example closing grade visualization — measuring a safety's acceleration, closing speed, and distance to receiver from the receiver's route break through pass arrival.

![S Closing Grade example — tracking data visualization](/images/analytics_grade_example.png)

## Tech Stack

Python · Streamlit · Azure · SQL · Google Sheets · PyTorch · Keras · pandas

---

## Documentation

- [Analytics Grades Documentation (2025)](/files/analytics_grades_documentation_2025.pdf) — methodology behind the player grading system built on tracking data
- [Route Concept Model Documentation](/files/routes_concept_model_documentation.pdf) — methodology and design behind the ML route concept and prediction models
- [Forty Times Correlation Analysis](/files/forty_times_correlation.pdf) — analysis correlating combine forty times with on-field performance metrics

## Demo Videos

- [OL Run Blocking Tracking Data](https://youtu.be/PUy2uqKLgvc) — player tracking visualization for offensive line run blocking evaluation
- [S Box Tackling](https://youtu.be/PS6Qxpb1JTE) — safety box tackling analysis using tracking data
- [S Reaction Times](https://youtu.be/PZ--IQvmd5A) — safety reaction time measurement from snap to movement initiation
