# Hotel Booking Cancellation Analysis
### A practical predictive analytics project for hotel revenue and operations

This project analyzes **119,390 hotel bookings** from a city hotel and a resort hotel to understand cancellation patterns and build a simple model that flags bookings with elevated cancellation risk.

**Business question:** Which booking characteristics are associated with cancellations, and how could hotel teams use that information to plan follow-up and occupancy?

> Academic portfolio project using historical data from 2015–2017. The model is an analytical aid, not a production booking or overbooking system.

## Key findings

- **Overall cancellation rate:** 37.0% of the 119,390 bookings were canceled.
- **Lead time matters:** bookings made more than 180 days before arrival had a 57.0% cancellation rate, compared with 9.6% for bookings made within 7 days.
- **Deposit type is associated with cancellations:** the Non Refund category showed a 99.4% cancellation rate across 14,587 bookings. This unusual pattern should be investigated with operational context before any policy conclusion.
- **Market segment matters:** Group bookings had a 61.1% cancellation rate across 19,811 bookings. The Undefined segment is excluded from the chart because it contains only two bookings.

![Hotel booking cancellation insights](cancellation_insights.svg)

## Analytics workflow

1. **Data inspection:** review data shape, selected-field completeness, and target distribution.
2. **Exploratory analysis:** compare cancellation rates by lead-time bands, deposit type, and market segment.
3. **Feature preparation:** use four explainable booking-time predictors — lead time, average daily rate (ADR), market segment, and deposit type.
4. **Leakage prevention:** exclude reservation status and reservation-status date because they describe the final outcome. The Decision Tree keeps numeric features in their original units so its rules are easier to interpret.
5. **Modeling:** compare Logistic Regression and a shallow Decision Tree with a majority-class baseline.
6. **Evaluation:** use a stratified 80/20 holdout split and report Accuracy, Precision, Recall, F1, ROC-AUC, and a confusion matrix.

The notebook computes the final model metrics when run. Accuracy is not treated as the only success measure: Recall shows how many actual cancellations are identified, while Precision shows how often a booking flagged by the model is actually canceled.

## Business recommendations

- Prioritize confirmation and reminder workflows for bookings with long lead times.
- Review group-booking terms, block-release timing, and confirmation processes.
- Investigate the Non Refund deposit pattern before changing deposit policy.
- Treat model predictions as a review aid. Do not automate overbooking decisions from this model alone.

## Project files

- [Hotel_Booking_Cancellation_Analysis.ipynb](Hotel_Booking_Cancellation_Analysis.ipynb) — complete, reproducible analysis and model evaluation.
- [cancellation_insights.svg](cancellation_insights.svg) — summary of the main descriptive findings.
- [Original course notebook](Copy_of_github_portfolio_predictive_analytics_storytelling.ipynb) — original ISOM 835 coursework file.

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Google Colab

## Data source

[TidyTuesday — Hotel Booking Demand dataset (2020-02-11)](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11)

## How to run

Open the notebook in Google Colab or Jupyter and run all cells from top to bottom. The notebook downloads the public CSV directly and uses a fixed random seed (42) for a reproducible train/test split.

## Limitations

The records are historical (2015–2017) and cover two hotels. The findings are observational, not causal. The evaluation uses a stratified random holdout split; a time-based holdout would be needed to estimate performance on future bookings. The dataset does not include the actual financial impact of cancellations or the outcome of interventions, so this project does not claim a verified revenue increase.
