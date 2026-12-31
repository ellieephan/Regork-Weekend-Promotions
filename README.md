# Regork | Weekend promotion timing

**Yen (Ellie) Phan** · Retail analytics · Python · Scenario analysis

Should Regork run the same two-hour promotion on Friday, Saturday and Sunday, or choose a different time each day?

[Explore the dashboard](https://ellieephan.github.io/Regork-Weekend-Promotions/index.html) · [Read the analysis](https://ellieephan.github.io/Regork-Weekend-Promotions/report.html) · [Open the notebook](Yen_Phan_Weekend_Timing.ipynb)

![Comparison of shared and flexible schedules for Friday through Sunday](dashboard.svg)

## Why timing matters

A single 21:00–23:00 window covers $18,975.62 in historical sales, just $119.23 below the flexible schedule ($19,094.85). Friday peaks later and Sunday earlier. Saturday has the same window under both plans.

I compared every contiguous two-hour window between 09:00 and midnight. The shared schedule maximizes total recorded alcohol sales across all three days. The flexible schedule picks each day’s highest-sales window independently. Both use six hours per weekend. I also tested three and four hours per day.

## Recommended test

Start with the shared two-hour schedule for a pilot. The gap widens to $751.36 with three hours per day, so reconsider flexible timing for longer events. Randomly assign comparable eligible stores to the shared schedule, flexible schedule or no promotion. Compare full-week gross profit after discounts and staffing costs to detect purchases shifted from other hours.

These are sales summed across the sample, not a forecast, profit estimate or measured promotion effect. Aggregate data cannot establish whether the pattern repeats every weekend. The study excludes windows crossing midnight. Confirm local sales hours and promotion rules before testing.

## Data and attribution

Yen (Ellie) Phan · BANA 4080 · Data Mining · University of Cincinnati. Source: Complete Journey, alcohol sales by weekday and hour from the original notebook.

Run the notebook in Python 3.8+ with no external packages. It includes the 45 hourly totals in cents. The [full Regork report](https://ellieephan.github.io/Regork-Weekend-Promotions/Yen_Phan_Regork.html) documents the underlying data preparation.

[Source notebook](Yen_Phan_Regork.ipynb) · The original household classification can match “No Kids” when searching for “kids.” This scheduling analysis uses only sales by weekday and hour and excludes household segmentation.
