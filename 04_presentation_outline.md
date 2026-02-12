# Task 4 - Brief Presentation Outline

## Slide 1 - Objective & Data
- Objective: identify interpretable fraud risk patterns and recommend monitoring improvements.
- Data: synthetic 6-month transaction dataset + messy legacy user table.
- Outcomes: 3 risk indicators, exec summary, and monitoring dashboard concept.

## Slide 2 - Approach
- Cleaned and profiled transaction data.
- Designed 3 interpretable fraud signals.
- Validated signals with descriptive statistics and trend views.
- Reviewed legacy table for data quality risks.

## Slide 3 - Key Findings
- **Rapid location changes** in short windows (velocity + geo anomaly).
- **High-value outliers** in Electronics/Jewelry are high risk.
- **Repeat flagged/declined attempts** indicate card testing or automated attacks.

## Slide 4 - Recommendations
- Implement a **risk triage queue** using the 3 signals.
- Require **step-up verification** for high-risk events.
- Create **real-time monitoring dashboard** with alerts and trend lines.

## Slide 5 - Data Quality & Infrastructure Improvements
- Standardize delimiter, casing, and null handling in legacy data.
- Enforce schema validation and data contracts.
- Produce daily data quality reports.

## Slide 6 - Tradeoffs & Next Steps
- Rule-based signals are interpretable but may miss complex fraud patterns.
- Thresholds require tuning to minimize false positives.
- Next step: add device/IP features and train a risk model with labels.

## Q&A Talking Points
- How thresholds were selected (initial heuristics; will be tuned).
- Expected impact on false positives and manual review load.
- How to prioritize alerts when volume spikes.
