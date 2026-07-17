---
title: "Superstore Sales & Profitability Dashboard"
excerpt: "Decision-focused Tableau dashboard analyzing sales, profit, order volume, and shipping performance to surface operational inefficiencies."
collection: portfolio
date: 2026-01-01
portfolio_tags: [Tableau, Data Viz, Business Analytics]
app_url: https://public.tableau.com/app/profile/jake.blumengarten/viz/shared/F88DMHZD9
app_label: Live Tableau Dashboard
header:
  teaser: /images/Sales.png
---

A decision-focused Tableau dashboard built to identify where a retail business is leaving money on the table — surfacing the gap between high-revenue products and genuinely profitable ones.

## Overview

Built around a Superstore retail dataset, this dashboard was designed to answer the questions a business leader would actually ask: Which products drive revenue vs. profit? Which markets are underperforming? Where is shipping eating into margins? The emphasis was on clarity and actionability over visual complexity.

![Superstore Dashboard](/images/Sales.png)

## Technical Approach

- Designed the full dashboard layout and visual hierarchy in Tableau Public
- Built calculated fields for profit margin, average order value, and YoY growth comparisons
- Created a state-level geographic profit map with conditional color encoding to expose regional variance
- Implemented dynamic filters for category, sub-category, region, and ship mode

## Key Findings

- A small number of sub-categories (**Phones, Chairs, Storage**) drive a disproportionate share of revenue while several high-volume categories run near-zero margins
- High-revenue states (California, New York) contain meaningful pockets of unprofitable orders masked by volume
- Shipping mode selection is a controllable variable with measurable margin impact — same-day shipping correlates with negative profit on orders below a threshold order value
