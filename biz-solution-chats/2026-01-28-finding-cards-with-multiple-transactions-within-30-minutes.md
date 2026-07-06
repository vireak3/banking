# Finding cards with multiple transactions within 30 minutes

- **Created:** 2026-01-28 03:10:11 UTC
- **Updated:** 2026-01-28 03:14:45 UTC
- **Messages:** 4

---

### You

find valorcity of card that make transaction > 2 in 30 minutes 
we may need to order them by time and compare their time for each card transaction
if they 30 minutes or below in between its pass then count transaction does its more than 2

transaction or not  that  if so its pass
can u write example oracle table ttlg column (id,time , pan)

write it step by step easy to understand

### Claude

I'll help you create an Oracle SQL query to find cards (PANs) that made more than 2 transactions within any 30-minute window.

Let me break this down step by step:

## Problem Understanding

We need to:
1. Look at each card's transactions ordered by time
2. Check if any 3+ transactions happened within 30 minutes
3. Flag those cards as suspicious

## Step-by-Step Solution

### Step 1: Sample Table Creation

```sql
CREATE TABLE ttlg (
    id NUMBER,
    time TIMESTAMP,
    pan VARCHAR2(16)
);

-- Insert sample data
INSERT INTO ttlg VALUES (1, TIMESTAMP '2024-01-28 10:00:00', '1234567812345678');
INSERT INTO ttlg VALUES (2, TIMESTAMP '2024-01-28 10:15:00', '1234567812345678');
INSERT INTO ttlg VALUES (3, TIMESTAMP '2024-01-28 10:25:00', '1234567812345678');
INSERT INTO ttlg VALUES (4, TIMESTAMP '2024-01-28 11:00:00', '1234567812345678');
INSERT INTO ttlg VALUES (5, TIMESTAMP '2024-01-28 10:00:00', '9876543210987654');
INSERT INTO ttlg VALUES (6, TIMESTAMP '2024-01-28 12:00:00', '9876543210987654');
COMMIT;
```

### Step 2: Simple Approach - Count transactions within 30 minutes of each transaction

```sql
SELECT DISTINCT t1.pan
FROM ttlg t1
JOIN ttlg t2 ON t1.pan = t2.pan
    AND t2.time BETWEEN t1.time AND t1.time + INTERVAL '30' MINUTE
GROUP BY t1.pan, t1.id, t1.time
HAVING COUNT(*) > 2;
```

**How this works:**
- For each transaction (t1), find all transactions (t2) of the same card within next 30 minutes
- Count them
- If more than 2, that card is flagged

### Step 3: Advanced Approach - Using Window Functions (More Efficient)

```sql
WITH ranked_transactions AS (
    SELECT 
        id,
        time,
        pan,
        -- Get the time of transaction 2 rows before (3rd transaction back)
        LAG(time, 2) OVER (PARTITION BY pan ORDER BY time) AS time_2_before
    FROM ttlg
)
SELECT DISTINCT pan
FROM ranked_transactions
WHERE time_2_before IS NOT NULL
  AND time - time_2_before <= INTERVAL '30' MINUTE;
```

**How this works:**
1. `PARTITION BY pan` - Group by card number
2. `ORDER BY time` - Sort transactions by time
3. `LAG(time, 2)` - Look back 2 transactions
4. If current transaction and the one 2 steps back are ≤30 minutes apart, we have 3+ transactions in 30 minutes

### Step 4: Complete Solution with Details

```sql
WITH transaction_windows AS (
    SELECT 
        t1.pan,
        t1.id AS transaction_id,
        t1.time AS transaction_time,
        COUNT(*) AS transactions_in_window
    FROM ttlg t1
    JOIN ttlg t2 ON t1.pan = t2.pan
        AND t2.time >= t1.time 
        AND t2.time < t1.time + INTERVAL '30' MINUTE
    GROUP BY t1.pan, t1.id, t1.time
)
SELECT 
    pan AS card_number,
    MAX(transactions_in_window) AS max_transactions_in_30min,
    CASE 
        WHEN MAX(transactions_in_window) > 2 THEN 'SUSPICIOUS'
        ELSE 'NORMAL'
    END AS status
FROM transaction_windows
GROUP BY pan
ORDER BY max_transactions_in_30min DESC;
```

## Testing the Query

```sql
-- This should show PAN '1234567812345678' as suspicious
-- because it has 3 transactions within 30 minutes (10:00, 10:15, 10:25)
```

## Performance Tip

For large tables, create an index:

```sql
CREATE INDEX idx_ttlg_pan_time ON ttlg(pan, time);
```

Would you like me to explain any specific part in more detail or show you how to modify this for different time windows?

### You

can u write it just one table maybe sub query write its like  data structure what ever to show clear step

### Claude

I'll create a single query that shows each step clearly using subqueries and CTEs, displaying the data transformation at each stage.

```sql
WITH 
-- STEP 1: Show all transactions ordered by card and time
step1_ordered_transactions AS (
    SELECT 
        id,
        pan,
        time,
        'Step 1: Original data ordered' AS step_description
    FROM ttlg
    ORDER BY pan, time
),

-- STEP 2: For each transaction, look back at the previous 2 transactions
step2_look_back AS (
    SELECT 
        id,
        pan,
        time,
        LAG(time, 1) OVER (PARTITION BY pan ORDER BY time) AS prev_transaction_1,
        LAG(time, 2) OVER (PARTITION BY pan ORDER BY time) AS prev_transaction_2,
        'Step 2: Added previous transaction times' AS step_description
    FROM ttlg
),

-- STEP 3: Calculate time difference between current and 2nd previous transaction
step3_calculate_difference AS (
    SELECT 
        id,
        pan,
        time,
        prev_transaction_1,
        prev_transaction_2,
        CASE 
            WHEN prev_transaction_2 IS NOT NULL 
            THEN ROUND((time - prev_transaction_2) * 24 * 60, 2) -- Convert to minutes
            ELSE NULL 
        END AS minutes_from_2nd_prev,
        'Step 3: Calculated time difference in minutes' AS step_description
    FROM step2_look_back
),

-- STEP 4: Mark which transactions are part of a suspicious pattern
step4_flag_suspicious AS (
    SELECT 
        id,
        pan,
        time,
        prev_transaction_1,
        prev_transaction_2,
        minutes_from_2nd_prev,
        CASE 
            WHEN minutes_from_2nd_prev IS NOT NULL 
                 AND minutes_from_2nd_prev <= 30 
            THEN 'YES - 3 transactions in 30 min'
            WHEN minutes_from_2nd_prev IS NULL
            THEN 'N/A - Less than 3 transactions'
            ELSE 'NO - More than 30 minutes'
        END AS is_suspicious_pattern,
        'Step 4: Flagged suspicious patterns' AS step_description
    FROM step3_calculate_difference
),

-- STEP 5: Summarize by card
step5_summary AS (
    SELECT 
        pan,
        COUNT(*) AS total_transactions,
        COUNT(CASE WHEN is_suspicious_pattern LIKE 'YES%' THEN 1 END) AS suspicious_transaction_count,
        MAX(CASE WHEN is_suspicious_pattern LIKE 'YES%' THEN 1 ELSE 0 END) AS has_suspicious_activity,
        'Step 5: Summary by card' AS step_description
    FROM step4_flag_suspicious
    GROUP BY pan
)

-- FINAL OUTPUT: Show all steps together
SELECT 
    'STEP 4: DETAIL VIEW' AS report_section,
    s4.pan,
    s4.id,
    TO_CHAR(s4.time, 'YYYY-MM-DD HH24:MI:SS') AS transaction_time,
    TO_CHAR(s4.prev_transaction_1, 'YYYY-MM-DD HH24:MI:SS') AS prev_time_1,
    TO_CHAR(s4.prev_transaction_2, 'YYYY-MM-DD HH24:MI:SS') AS prev_time_2,
    s4.minutes_from_2nd_prev,
    s4.is_suspicious_pattern
FROM step4_flag_suspicious s4
ORDER BY s4.pan, s4.time

UNION ALL

SELECT 
    'STEP 5: SUMMARY VIEW' AS report_section,
    s5.pan,
    NULL AS id,
    'Total: ' || s5.total_transactions AS transaction_time,
    'Suspicious: ' || s5.suspicious_transaction_count AS prev_time_1,
    NULL AS prev_time_2,
    NULL AS minutes_from_2nd_prev,
    CASE WHEN s5.has_suspicious_activity = 1 
         THEN '⚠️ ALERT: Card has suspicious activity' 
         ELSE '✓ Normal activity' 
    END AS is_suspicious_pattern
FROM step5_summary s5
ORDER BY report_section, pan;
```

## Simpler Version - Just Show the Logic:

```sql
SELECT 
    t.pan AS card_number,
    t.id AS transaction_id,
    t.time AS current_transaction,
    LAG(t.time, 1) OVER (PARTITION BY t.pan ORDER BY t.time) AS previous_trans_1,
    LAG(t.time, 2) OVER (PARTITION BY t.pan ORDER BY t.time) AS previous_trans_2,
    
    -- Calculate minutes between current and 2nd previous
    ROUND(
        (t.time - LAG(t.time, 2) OVER (PARTITION BY t.pan ORDER BY t.time)) * 24 * 60, 
        2
    ) AS minutes_difference,
    
    -- Check if it's within 30 minutes
    CASE 
        WHEN LAG(t.time, 2) OVER (PARTITION BY t.pan ORDER BY t.time) IS NULL 
        THEN 'Not enough transactions yet'
        
        WHEN (t.time - LAG(t.time, 2) OVER (PARTITION BY t.pan ORDER BY t.time)) * 24 * 60 <= 30
        THEN '⚠️ SUSPICIOUS: 3 trans in 30 min'
        
        ELSE '✓ OK: More than 30 minutes'
    END AS verdict
    
FROM ttlg t
ORDER BY t.pan, t.time;
```

## Example Output:

```
CARD_NUMBER       | TRANS_ID | CURRENT_TRANS       | PREVIOUS_1          | PREVIOUS_2          | MINUTES | VERDICT
------------------|----------|---------------------|---------------------|---------------------|---------|------------------
1234567812345678  | 1        | 2024-01-28 10:00:00 | NULL                | NULL                | NULL    | Not enough yet
1234567812345678  | 2        | 2024-01-28 10:15:00 | 2024-01-28 10:00:00 | NULL                | NULL    | Not enough yet
1234567812345678  | 3        | 2024-01-28 10:25:00 | 2024-01-28 10:15:00 | 2024-01-28 10:00:00 | 25      | ⚠️ SUSPICIOUS
1234567812345678  | 4        | 2024-01-28 11:00:00 | 2024-01-28 10:25:00 | 2024-01-28 10:15:00 | 45      | ✓ OK
```

This clearly shows:
1. **Each transaction** in order
2. **Previous 2 transactions** for context
3. **Time calculation** between them
4. **Final verdict** if suspicious or not

Would you like me to explain any specific part?
