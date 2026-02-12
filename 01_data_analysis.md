# Task 1 - Data Analysis & Insight Generation

## Assumptions
- Table name: `transactions`
- `timestamp` is stored as a TIMESTAMP (or can be cast to one).
- `amount` is stored as a numeric type.
- `transaction_status` values are `Approved`, `Declined`, `Flagged`.
- Location strings follow `City_State` or `City_Country` and can be compared as raw strings.
- For velocity checks, a 30-minute window is a reasonable starting point for suspicious rapid activity.
- For high-value outliers, the 99th percentile by merchant category is a reasonable threshold.

## Indicator 1: Rapid multi-location activity per user (velocity + geo)
**Goal:** detect users transacting in multiple locations within a short window, which can indicate account takeover or mule activity.

```sql
WITH ordered AS (
  SELECT
    user_id,
    timestamp,
    location,
    LAG(location) OVER (PARTITION BY user_id ORDER BY timestamp) AS prev_location,
    LAG(timestamp) OVER (PARTITION BY user_id ORDER BY timestamp) AS prev_ts
  FROM transactions
), diffs AS (
  SELECT
    user_id,
    timestamp,
    location,
    prev_location,
    EXTRACT(EPOCH FROM (timestamp - prev_ts)) / 60.0 AS minutes_since_prev
  FROM ordered
  WHERE prev_ts IS NOT NULL
)
SELECT
  user_id,
  timestamp,
  location,
  prev_location,
  minutes_since_prev
FROM diffs
WHERE location <> prev_location
  AND minutes_since_prev <= 30
ORDER BY user_id, timestamp;
```

**Interpretation:** If the same user appears in different locations within 30 minutes, it is unlikely to be genuine travel. These events can be prioritized for review.

## Indicator 2: High-value outliers by merchant category
**Goal:** identify transactions that are extreme relative to typical behavior for a given merchant category, which can signal fraud or testing behavior.

```sql
WITH category_p99 AS (
  SELECT
    merchant_category,
    PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY amount) AS p99_amt
  FROM transactions
  GROUP BY merchant_category
)
SELECT
  t.transaction_id,
  t.user_id,
  t.timestamp,
  t.amount,
  t.merchant_category,
  t.transaction_status
FROM transactions t
JOIN category_p99 c
  ON t.merchant_category = c.merchant_category
WHERE t.amount >= c.p99_amt
ORDER BY t.amount DESC;
```

**Interpretation:** Transactions above the 99th percentile within a category (e.g., Jewelry, Electronics) should be treated as higher risk and triaged.

## Indicator 3: Repeated flags/declines in short windows per user
**Goal:** detect concentrated suspicious activity, often associated with compromised cards or automated attempts.

```sql
WITH recent_attempts AS (
  SELECT
    user_id,
    timestamp,
    transaction_status,
    COUNT(*) OVER (
      PARTITION BY user_id
      ORDER BY timestamp
      RANGE BETWEEN INTERVAL '1 hour' PRECEDING AND CURRENT ROW
    ) AS attempts_last_hour,
    SUM(CASE WHEN transaction_status IN ('Flagged','Declined') THEN 1 ELSE 0 END) OVER (
      PARTITION BY user_id
      ORDER BY timestamp
      RANGE BETWEEN INTERVAL '1 hour' PRECEDING AND CURRENT ROW
    ) AS bad_last_hour
  FROM transactions
)
SELECT
  user_id,
  timestamp,
  attempts_last_hour,
  bad_last_hour
FROM recent_attempts
WHERE bad_last_hour >= 2
ORDER BY user_id, timestamp;
```

**Interpretation:** Multiple flagged/declined attempts in a short window often indicate card testing, brute force, or stolen credentials.

## Methodology Notes
- These indicators are intentionally conservative and interpretable for a first-pass fraud triage.
- Thresholds (30 minutes, 99th percentile, 2 bad events within 1 hour) should be tuned against historical outcomes and false positive rates.
- For production, each indicator should be scored and combined into a risk model, not used as hard rules.
