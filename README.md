# Chicago Inspection Failure Predictor

If the Chicago Department of Public Health could only complete 75% of its routine food inspections, which food establishments should it visit?

This project uses the Food Inspections dataset from Chicago Open Data Portal to fit a simple logistic regression that ranks food establishments using information such as risk level, location, facility type, and violation history. 

## Results

Tested on 01-01-2026 to 12-20-2026 inspections. At 75% capacity:

- Random selection: *75% of failures caught*
- Ranked by past failures, then risk level: *81.5% of failures caught*
- Logistic Regression with L2 penalty: *85% of failures caught*

## Limitations

- Only establishments that have an inspection history can be reliably evaluated
- Assumes no opening or closing of establishments over the course of the year at limited capacity
- Assumes establishments stay the same in regard to things such as management

## Data Source
[Food Inspections, Chicago Data Portal](https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5/about_data) - downloaded 12-20-2026
