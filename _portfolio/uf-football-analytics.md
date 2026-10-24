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

## 1. Defensive Performance Analytics & Opponent Advance Scouting

* **Automated Opponent Advance Reports:** Architected a weekly automated system to translate raw play-by-play data into comprehensive opponent scouting profiles, eliminating hours of manual compilation.
* **Defensive Output Metrics:** Designed workflows to calculate and track defensive yards-per-play (YPP) allowed and success rates, segmenting performance across defensive packages, coverages, and personnel groupings.
* **Formation-Based Concept Analysis:** Developed multi-layered visualizations that map pass concept frequency and effectiveness (Yards per Target) against specific offensive formations and defensive alignments, helping coaches spot schematic vulnerabilities.

---

## 2. Interactive Scouting & Integrated Film Review Platform

* **Interactive Scouting Dashboard:** Designed and deployed a Streamlit dashboard on Azure, giving coaches and personnel staff real-time access to player profiles, snaps, and roster composition metrics.
* **Integrated Film Review Tool:** Engineered a custom video interface linking statistical data tables directly to game film. Staff can filter defensive tables for specific scenarios (e.g., third-down success rate in nickel packages) and immediately watch the associated play-by-play film.

---

## 3. Advanced Player Tracking & Deployed Grading Systems

* **Florida Deployed Player Grading System:** Co-engineered the official 30-to-100 grading system used by Florida Football staff to evaluate FBS prospects and roster performance. The system automatically ingests Zelus IDM tracking data (80%) and Teamworks telemetry metrics (20%), applying SRS-style schedule adjustments and Bayesian shrinkage to resolve sample-size volatility.
* **Spatial Run-Blocking Analysis:** Implemented Voronoi-based spatial modeling to evaluate offensive line performance, measuring each lineman's "area of influence" and win rates during run-blocking assignments.
* **High-Complexity Tracking Prototypes (R&D):** Sourced and processed telemetry data to model defender reaction times and closing acceleration. Built high-complexity prototypes to measure safety reactions from snap to movement initiation and closing velocity from the receiver's route break.

### Telemetry Modeling Prototype (R&D Example)
Below is an R&D prototype of a safety closing grade tracking visualization. While not deployed in the final weekly database, it illustrates how raw telemetry data was modeled to measure reaction times, closing acceleration, and distance to target from the route break to pass arrival.

![S Closing Grade example — tracking data visualization](/images/analytics_grade_example.png)

---

## 4. Transfer Portal & Roster Operations

* **Predictive Movement Modeling:** Constructed an analytics pipeline to monitor and predict potential athlete portal entry using eligibility status, historical trends, and roster depth charts.
* **Automated Personnel Management:** Developed data normalization scripts to manage, clean, and synchronize extensive collegiate rosters and scouting databases, maintaining 100% data integrity for high-volume personnel evaluation.

---

## Tech Stack

Python · Streamlit · Azure · SQL · Google Sheets API · PyTorch · Keras · pandas · R

---

## Documentation & Methodology Papers

- [Route Concept Model Documentation](/files/routes_concept_model_documentation.pdf) — Design and architecture of the ML route concept models.
- **Analytics Grades V1.0** — Comprehensive objective 30-to-100 player grading system, including opponent adjustment (SRS-style), Bayesian shrinkage for small samples, and position-specific rubrics built from tracking data (Zelus IDM & Telemetry).
  - *Skills & Methodologies:* Bayesian shrinkage, SRS-style opponent/schedule adjustments, sports telemetry & tracking data integration (Zelus IDM & Teamworks), multi-factor rubric design, min-max normalization, SQL, Python (pandas, NumPy).
- **Forty Times Correlation Analysis** — Study correlating combine metrics with on-field velocity.
  - *Skills & Methodologies:* Linear regression & Pearson correlation analysis, exploratory data analysis (EDA), combine athletic testing vs. on-field GPS tracking validation, position-specific stratification (DB/WR), Python & R.

## Interactive Visualizations & Demos

- [OL Run Blocking Spatial Demo (Voronoi)](https://youtu.be/PUy2uqKLgvc) — Dynamic tracking visualization for offensive line run blocking evaluation.
- [Safety Box Tackling Analysis](https://youtu.be/PS6Qxpb1JTE) — Defensive secondary pursuit and box tackling evaluation.
- [Safety Reaction Time Tracking](https://youtu.be/PZ--IQvmd5A) — Measure of safety reaction times from snap to movement initiation.
