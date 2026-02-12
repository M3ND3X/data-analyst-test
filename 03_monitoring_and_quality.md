# Task 3 - Monitoring Dashboard Concept & Data Quality Issues

## Monitoring Dashboard Concept
**Goal:** Provide near real-time visibility into fraud risk and operational workload, with interpretable metrics that compliance can act on quickly.

### Core Metrics (with rationale)
- **Flagged/Declined Rate (%)** by category, device type, and location
  - Identifies spikes in suspicious activity; helps isolate risky segments.
- **High-Value Outlier Count** by category (e.g., > 99th percentile)
  - Focuses on transactions most likely to generate losses.
- **Velocity Alerts** (multi-location or high frequency per user)
  - Detects account takeover, mule behavior, and scripted attacks.
- **Repeat Attempt Rate** per user (e.g., 2+ flagged/declined within 24h)
  - Surfaces card testing and repeated abuse attempts.
- **New Device Ratio** per user / cohort
  - High new-device volume can indicate credential stuffing or takeover.
- **Geo-Drift Events** per user (location changes outside typical footprint)
  - Flags anomalous geographic behavior.

### Dashboard Layout (suggested)
- **Top Row:** Overall KPIs (Total TXNs, % Flagged/Declined, Total High-Value Outliers)
- **Middle:** Trend lines (flagged rate over time, velocity alerts over time)
- **Bottom:** Drill-down tables (top users by risk signals, top categories/locations)

### Alerting Thresholds (initial)
- Flagged/Declined rate > 2x 7-day baseline for any category or location.
- > 3 velocity alerts for a user within 24 hours.
- High-value outliers exceeding daily baseline by 50%.

---

## Data Quality Issues (Legacy Table)
**Issue 1: Mixed Delimiters and Column Inconsistency**
- Problem: Records use both `,` and `|`, causing inconsistent parsing.
- Fix: Standardize to one delimiter (CSV with commas) and enforce schema.

**Issue 2: Inconsistent Casing and Value Standardization**
- Problem: `user_status` and `verification_status` have mixed casing (e.g., `ACTIVE`, `active`, `Active`).
- Fix: Normalize to lowercase or standardized enums; enforce validation rules.

**Issue 3: Null & Missing Value Representation**
- Problem: Uses `NULL`, empty strings, and trailing whitespace inconsistently.
- Fix: Standardize null representation (e.g., actual NULL in database) and apply ingest cleaning.

**Issue 4: Timestamp Formatting Issues**
- Problem: `last_login` contains embedded spaces and inconsistent formatting.
- Fix: Store as a proper TIMESTAMP field and parse during ingestion with strict format rules.

---

## Suggested Improvements (Implementation)
- Create a **data contract** with explicit field types, accepted enums, and null handling.
- Add **ingestion validation** with schema checks and rejection logging.
- Run a **daily data quality report** (null rates, invalid enums, parse errors).
