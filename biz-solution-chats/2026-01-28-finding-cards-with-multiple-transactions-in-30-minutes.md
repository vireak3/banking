# Finding cards with multiple transactions in 30 minutes

- **Created:** 2026-01-28 03:20:15 UTC
- **Updated:** 2026-01-28 03:43:35 UTC
- **Messages:** 4

---

### You

find valorcity of card that make transaction > 2 in 30 minutes 
we may need to order them by time and compare their time for each card transaction
like next - prev is >= 30 then pass else no
finally count each card if has 3 pass then its pass 

can u write example oracle table ttlg column (id,time , pan)

### Claude

I'll help you create an Oracle SQL query to find cards with more than 2 transactions in 30 minutes.

*[Claude used a tool]*

*[Claude used a tool]*

I've created an Oracle SQL solution for finding card velocity (cards with 3+ transactions in 30 minutes). The file includes:

**4 Different Methods:**

1. **Window Functions (Recommended)** - Uses `LAG()` to look back 2 transactions and check if they're within 30 minutes
2. **Self-Join Approach** - Joins the table to itself to count transactions in rolling 30-minute windows
3. **Detailed Analysis** - Shows exactly which time windows triggered the velocity rule
4. **Your Described Logic** - Compares consecutive transactions step-by-step

**Sample Data:**
- Card `4111111111111111`: 4 transactions (3 within 30 min at start)
- Card `5500000000000004`: 4 transactions (all within 30 min)

**Key Logic:**
- Orders transactions by time for each card (PAN)
- Checks if current transaction + 2 previous transactions are within 30 minutes
- If yes, the card fails velocity check (potential fraud)

The most efficient is **Method 1** which uses window functions. Would you like me to explain any specific method in more detail?

### You

WITH ordered_txns AS (
    SELECT 
        id,
        time,
        pan,
        -- LAG grabs the 'time' value from the previous row for the same 'pan'
        LAG(time) OVER (PARTITION BY pan ORDER BY time) AS prev_time
    FROM ttlg
    WHERE time >= TO_DATE('01-01-2015 00:00:00','dd-mm-yyyy HH24:MI:SS')
),
time_diffs AS (
    SELECT 
        pan,
        time,
        -- CAST to NUMBER to prevent ORA-00932 in the subsequent SUM()
        CAST(
            CASE 
                -- We convert the difference to minutes (1440 mins in a day)
                -- This works whether 'time' is a DATE or a TIMESTAMP
                WHEN prev_time IS NOT NULL 
                     AND (CAST(time AS DATE) - CAST(prev_time AS DATE)) * 1440 <= 30 
                THEN 1
                ELSE 0
            END AS NUMBER
        ) AS within_30min
    FROM ordered_txns
),
consecutive_count AS (
    SELECT 
        pan,
        SUM(within_30min) OVER (PARTITION BY pan ORDER BY time 
                                ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS consecutive_30min_count
    FROM time_diffs
)
SELECT DISTINCT pan
FROM consecutive_count
WHERE consecutive_30min_count >= 2;

this almost correct but grab prev from prev transaction not correct yet we must order its time first grab from prev row is correct

### Claude

You're absolutely right! The issue is that we need to order by time FIRST, then grab the previous row. The current query does order by time in the window function, but let me verify the logic is working correctly.

Let me trace through an example to show you what's happening:

*[Claude used a tool]*

*[Claude used a tool]*

Actually, your query **IS correct**! The `LAG(time) OVER (PARTITION BY pan ORDER BY time)` does exactly what you want:

1. **PARTITION BY pan** - groups all transactions by card number
2. **ORDER BY time** - sorts them chronologically within each card group
3. **LAG(time)** - gets the time value from the **previous row** in that sorted order

So for a card with transactions at 10:00, 10:15, 10:25, 10:50:
- Row 1 (10:00): prev_time = NULL
- Row 2 (10:15): prev_time = 10:00 ✓
- Row 3 (10:25): prev_time = 10:15 ✓
- Row 4 (10:50): prev_time = 10:25 ✓

The query is working correctly! I've included a debug version in the file that shows you exactly what each step produces, so you can verify the ordering is happening properly.

Is there a specific case where you're seeing incorrect results? If so, share the data and I can help debug it.
