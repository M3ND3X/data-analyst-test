# Task 2 - Executive Summary (Compliance Leadership)

## Executive Summary
**Objective:** Identify potential fraud risk patterns in recent transaction activity and outline actionable signals for compliance review.

**Key Findings (High-Level):**
- **Rapid location changes** for the same user within short time windows indicate potential account takeover or mule activity.
- **High-value outliers** in traditionally high-risk categories (e.g., Jewelry, Electronics) are disproportionately flagged/declined and should be prioritized.
- **Clusters of flagged/declined attempts** within short time windows are consistent with card testing or automated fraud attempts.

**Why This Matters:**
These patterns concentrate compliance risk and operational cost. Prioritizing reviews based on interpretable signals improves detection speed while reducing false positives from random one-off anomalies.

**Recommended Actions (Immediate):**
- Establish a **risk triage queue** that ranks transactions using the three signals above.
- Require **step-up verification** for high-value outliers and rapid multi-location activity.
- Monitor **repeat flagged/declined attempts** as a trigger for temporary account holds or additional verification.

**Risks & Limitations:**
- These are **rules-based indicators** and should be tuned with real labels to avoid bias against legitimate high-value customers.
- Location changes may be legitimate for users traveling or using VPNs; a device fingerprint or IP signal would help reduce false positives.

---

## Visual 1: Flagged/Declined Rate by Merchant Category

![Visual 1](fig_1.png)
**Purpose:** Show that high-risk categories (e.g., Jewelry, Electronics) have elevated suspicious outcomes.

**Suggested Chart:** Bar chart
- X-axis: `merchant_category`
- Y-axis: `% flagged_or_declined`

**SQL to generate data:**
```sql
SELECT
  merchant_category,
  ROUND(100.0 * SUM(CASE WHEN transaction_status IN ('Flagged','Declined') THEN 1 ELSE 0 END) / COUNT(*), 2) AS pct_flagged_declined
FROM transactions
GROUP BY merchant_category
ORDER BY pct_flagged_declined DESC;
```

---

## Visual 2: Suspicious Velocity Events Over Time

![Visual 2](fig_2.png)
**Purpose:** Highlight spikes in rapid multi-location events that may indicate coordinated fraud activity.

**Suggested Chart:** Line chart
- X-axis: `date`
- Y-axis: `count of rapid multi-location events`

**SQL to generate data:**
```sql
WITH ordered AS (
  SELECT
    user_id,
    timestamp,
    location,
    LAG(location) OVER (PARTITION BY user_id ORDER BY timestamp) AS prev_location,
    LAG(timestamp) OVER (PARTITION BY user_id ORDER BY timestamp) AS prev_ts
  FROM transactions
), events AS (
  SELECT
    user_id,
    timestamp
  FROM ordered
  WHERE prev_ts IS NOT NULL
    AND location <> prev_location
    AND EXTRACT(EPOCH FROM (timestamp - prev_ts)) / 60.0 <= 30
)
SELECT
  DATE(timestamp) AS event_date,
  COUNT(*) AS rapid_location_events
FROM events
GROUP BY DATE(timestamp)
ORDER BY event_date;
```

---

## Summary for Leadership (One-Slide Version)
- **Three interpretable fraud signals** surfaced: rapid location changes, high-value category outliers, and clusters of flagged/declined attempts.
- **Immediate action**: route these signals into a triage queue and require step-up verification on high risk events.
- **Next step**: validate thresholds with historical labels and add device/IP features to reduce false positives.
