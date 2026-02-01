# Traffic Accident Analysis in Victoria

Live Interactive Demo  
https://public.tableau.com/views/victoria-traffic-accident-analysis/TrafficAccidentAnalysisinVictoria

An interactive Tableau dashboard analysing when, where, and how road traffic accidents occur across Victoria.

---

## Author

Clara Pan  
Master of Information Technology  
University of Melbourne  

---

## Overview

This project explores road traffic accident data in Victoria through an interactive dashboard.

The dashboard allows users to look at accident patterns from different angles, including time, location, accident type, weather conditions, and injury severity.

It is designed as an exploratory analysis tool and presented as a portfolio project demonstrating practical use of Tableau for data analysis and visualisation.

---

## Key Features

- Filters for key variables, including:
  - Year, Month, and Day of Week
  - Speed zone
  - Vehicle type
- Summary indicators showing:
  - Total accidents
  - Total people injured
  - Total fatalities
- Hourly accident trend to highlight peak risk periods
- Interactive map showing accident locations and regional concentration
- Comparison of accident types under different weather conditions
- Breakdown of accident types using proportional bubble charts
- Injury severity distribution by accident type
- Linked views that update dynamically based on selected filters

---

## Design Rationale

The dashboard follows an “overview first, zoom and filter, then details on demand” approach.

- Overall accident impact is shown first through summary indicators
- Time and location views help identify broad patterns
- Filters allow users to narrow the analysis to specific scenarios
- Supporting charts provide context on accident characteristics and severity

The layout focuses on clarity and ease of use rather than complex interaction.

---

## Data Source

Victoria Road Crash Dataset  
Source: State Government of Victoria (open data)

The dataset contains records of reported road traffic accidents, including time, location, weather conditions, vehicle involvement, and injury severity.

---

## Tech Stack

- Visualisation Tool: Tableau Desktop, Tableau Public  
- Techniques:
  - Interactive filtering
  - Coordinated multiple views
  - Map-based analysis
