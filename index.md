---
title: Xi Yuhang | Data Science Portfolio
---

# Xi Yuhang

I work with Python, pandas and Jupyter to make data cleaning, exploratory analysis and visualization easier to review. My featured case study is a collaborative project about taxi travel in Jinan.

## Taxi travel in Jinan

**Research question** Where did observed taxi pickups concentrate in Jinan from 12 to 18 September 2013, and how did hourly trip volumes differ between weekdays and weekends?

**Project status** Ongoing. The pickup map comes from slide 10 of the Team 03 work-in-progress presentation. The hourly chart was rebuilt and checked against the team's exported counts.

![Log-scale grid of observed Jinan taxi pickups](images/pickups-by-cell.png)

**Figure 1.** Observed pickups cluster along central corridors. The map's scale is logarithmic.

![Average trips by hour for weekdays and weekends](images/weekday-weekend-trips.png)

**Figure 2.** At 17:00 Beijing time, the study week averaged **7,566.6 trips per weekday** and **9,512.5 per weekend day**. From 16:00 to 17:00 the averages fell by **19.24%** and **8.69%**, respectively. The cause of the dip remains untested. Both profiles reached about 13,000 trips at 21:00.

## My contribution

I prepared the first meeting minutes, worked on the introductory video and shared lead development on cleaning, trip extraction and dashboard verification. The analysis and figures were team outputs.

## Limitations

The study covers one week of recorded occupied trips. Unserved demand is outside the dataset, and there are no driver-shift records to test what caused the dip. The sample describes that week in September 2013.

## Project repository

[Jinan taxi GPS analysis and reproducibility files](https://github.com/xiyuhang2003/data-science-project)

## CISC7204 coursework

- [Assignment 01: Housing prices and insurance charges](https://github.com/xiyuhang2003/cisc7204-assignment-01). An executed Python notebook compares regression models and distinguishes fit on the full dataset from held-out evaluation.
- [Assignment 02: Wildfire and automobile sales dashboards](https://github.com/xiyuhang2003/cisc7204-assignment-02). The repository includes two Dash applications, executed chart notebooks, and screenshots of the dashboard controls in use.
