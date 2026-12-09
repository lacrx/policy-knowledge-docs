---
title: Measuring Whether Families Stay in a Neighborhood
topics:
  - land-use-analysis
  - family-housing
  - school-enrollment
  - neighborhood-ranking
summary: >
  Two methods from the 2026 San Diego kids ranking. Pool school enrollment by
  catchment so new campuses and boundary moves cancel out, and adjust a tract's
  change in child share for its starting share before calling it "kids staying".
aliases:
  - school stability
  - enrollment stability
  - kids staying
  - family flight
  - child share change
related:
  - fiscal-productivity
  - yimby-policy-framework
last-updated: 2026-12-08
---

# Measuring Whether Families Stay in a Neighborhood

These methods come from a blind ranking of 730 San Diego County tracts, built in December 2026. The code is in `lacrx/buy`, under `analysis/kids-ranking/`. Each method fixes a measure that gives a wrong answer when used raw.

## School stability: pool by catchment, not by nearest school

### The problem

The enrollment trend at the nearest school mixes two things. One is families leaving the area. The other is students moving between schools, which says nothing about families leaving. Examples from San Diego, 2014 to 2025:

- **New campuses:** Logan Memorial took about 700 high-school students from San Diego High. Jonas Salk, Double Peak and Pacific Trails did the same to their neighbors.
- **Grade moves:** a district moved 6th grade out of 17 elementary schools in 2024.
- **Mergers and closures:** small schools folded into a parent campus, and closed schools dropped out of current data.

A single-school measure scored all of these as collapse.

### The method

1. Build a school-by-grade-by-year table that keeps closed schools. Drop charters, virtual-only, court, and district-office rows.
2. For each tract, pool every school within a radius. The radii are 3 km for elementary, 5 km for middle and 6 km for high. Widen the radius until the base-year pool reaches a floor of 1,500 elementary, 1,500 middle or 3,000 high-school students.
3. Compute from pool totals:
   - **Trend:** compound annual change.
   - **Volatility:** year-to-year noise.
4. Compute **carry** (cohort survival, such as 1st to 5th grade) from same-school cells only. Drop a cell if next-year enrollment falls outside 0.4 to 1.6 times this year's.
5. Turn each part into a percentile and weight elementary 2, middle 1, high 1.

Moves between schools inside the pool cancel out. Families leaving the pool still lower the score.

### Checks that held

- Equal weights versus 2:1:1: rank correlation 0.98.
- Dropping any one part: 0.87 to 0.93.
- Radii of 2/4/5 km or 4/6/8 km: 0.90 or more.
- Rural and edge areas move most, because their pools are thin.

### What it found

In San Diego, low stability tracks walkability (R² 0.30). Income, charter growth and openness to new housing add nothing once walkability is in the model. Walkable areas keep a class from 1st to 5th grade as well as car suburbs do (about 0.92 to 1.03). They lose more entering kindergartners: elementary enrollment fell 21 to 23% there against 13% in car suburbs. Families leave walkable areas for space and price, not because the schools fail. The cause is the housing stock. In the most walkable quartile, 31% of homes have 3+ bedrooms. In the least walkable, 74% do.

## Kids staying: adjust for the starting share

### The problem

The change in a tract's child share from 2010 to 2024 depends strongly on its 2010 share. Tracts that started with many kids lose share, and tracts that started with few gain it. In San Diego, the slope is about -0.29 points per point of 2010 share. A raw change score therefore rewards adult-heavy tracts and penalizes family tracts.

### The method

1. Regress the change in child share on the 2010 share, weighted by population. Use tracts with at least 1,500 residents.
2. Use the residual's percentile as "kids staying". A high score means the tract kept or gained more kids than its starting point predicts.

The residual ranks family pockets above walkable rental cores. In North Park, tract 42 scored 94 and the busiest walkable tracts scored 1 to 5.

### Two-layer use

Choose the area on the main measures, then rank its tracts on a family layer. In the family layer, adjusted kids staying carries 20 of 115 points. Child share carries 15, and 3+ bedroom homes and ownership carry 15 together. Keep the layers apart. Folding family weights into the county score pulls the area choice toward car suburbs.

## Limits

- ACS child counts for small tracts carry wide error margins.
- Neither measure predicts adult outcomes. Against the Opportunity Atlas (adult income of kids from low-income families), the area ranking correlated at about 0. Those kids were born in 1978–83, though, so that data is old.
- The pool radii are a judgment call; check that results hold under other radii.
