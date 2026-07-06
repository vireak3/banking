# Analyzing Suspicious ATM Transactions

- **Created:** 2024-12-23 07:42:42 UTC
- **Updated:** 2024-12-23 07:57:36 UTC
- **Messages:** 18

---

### You

WITH
            REVERSALS AS(
                SELECT t.revrequestid 
                FROM a4m.TTLG T 
                where t.branch=1 and  
                t.respcode = 1 and t.type =420
                and t.termclass=1 
                and t.termpsname='ABOA'                
                AND t.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
                AND t.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS') + 14
            ),
            AllTransactions AS (
                SELECT
                    ROW_NUMBER() OVER (PARTITION BY tt.id ORDER BY tt.code) as GET_ORDER,
                    tt.id,
                    tt.pan,
                    tt.termname,
                    tt.time,
                    CASE 
                        WHEN tt.currency = 116 THEN tt.amount / 4000 
                        ELSE tt.amount 
                    END AS amount,
                    tt.termcity,
                    tt.trancode,
                    tt.type,
                    tt.termpsname,
                    tt.authpsname,
                    tt.respcode,
                    tt.issuercountry,
                    TRUNC (tt.time) AS transaction_date,
                    try.name AS country_name
                FROM
                    a4m.ttlg tt
                    JOIN A4M.treferencecountry try ON tt.issuercountry = try.code
                WHERE tt.branch =1
                    AND tt.trancode = '10' -- Withdrawal
                    AND tt.type = 200 -- Financial Transaction
                    AND tt.termpsname = 'ABOA'
                    AND tt.authpsname <> 'ABOA'
                    AND tt.respcode = 1 -- Approve
                    AND tt.issuercountry IN (764, 608, 710, 156, 704, 784, 418, 586, 136, 120)
                    AND tt.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
                    AND tt.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS')
                    AND tt.REVREQUESTID IS NULL
                    AND tt.id NOT IN(SELECT revrequestid from REVERSALS)
            ),
            
            TransactionCounts AS (
                SELECT 
                    bt.*,
                    COUNT(*) OVER (PARTITION BY bt.termname) as terminal_total_transactions,
                    COUNT(*) OVER (
                        PARTITION BY bt.termname, bt.pan, bt.transaction_date
                    ) as daily_transaction_count
                FROM AllTransactions bt
                WHERE GET_ORDER = 1
            )
            SELECT
                at.id,
                at.termname,
                at.pan,
                at.time,
                at.amount,
                at.termcity,
                at.country_name as name,
                at.terminal_total_transactions as TOTAL
            FROM
                TransactionCounts at
            WHERE
                (:termName IS NULL OR at.termname = :termName)
                AND GET_ORDER = 1
                AND (
                    at.amount >= 8000
                    OR at.daily_transaction_count > 5
                )

can u explain

### Claude

I'll break down this SQL query step by step. It appears to be monitoring ATM transactions for potentially suspicious activity.

1. First CTE - `REVERSALS`:
```sql
REVERSALS AS(
    SELECT t.revrequestid 
    FROM a4m.TTLG T 
    where t.branch=1 and  
    t.respcode = 1 and t.type =420
    and t.termclass=1 
    and t.termpsname='ABOA'                
    AND t.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
    AND t.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS') + 14
)
```
This collects all reversal request IDs within a date range (plus 14 days) for approved transactions from ABOA terminals.

2. Second CTE - `AllTransactions`:
- Selects withdrawal transactions that are:
  - Approved (respcode = 1)
  - From ABOA terminals but authorized by other institutions
  - From specific issuer countries (codes 764, 608, etc.)
  - Not reversed (checked against REVERSALS CTE)
- Handles currency conversion (divides by 4000 if currency code is 116)
- Includes row numbering to handle potential duplicates
- Joins with country reference table to get country names

3. Third CTE - `TransactionCounts`:
- Builds upon AllTransactions
- Calculates two metrics:
  - `terminal_total_transactions`: Total transactions per terminal
  - `daily_transaction_count`: Transactions per terminal per card per day

4. Final SELECT:
```sql
SELECT
    at.id,
    at.termname,
    at.pan,
    at.time,
    at.amount,
    at.termcity,
    at.country_name as name,
    at.terminal_total_transactions as TOTAL
FROM
    TransactionCounts at
WHERE
    (:termName IS NULL OR at.termname = :termName)
    AND GET_ORDER = 1
    AND (
        at.amount >= 8000
        OR at.daily_transaction_count > 5
    )
```

The final query appears to be looking for suspicious transactions based on two criteria:
1. Large withdrawals (amount >= 8000)
2. Multiple transactions (more than 5) from the same card at the same terminal in one day

This query seems designed for fraud monitoring or risk management, filtering for:
- High-value transactions
- Frequent usage patterns
- International cards (specific country codes)
- Excluding reversed transactions
- Optional filtering by terminal name

Parameters used:
- `:startDate` and `:endDate`: Date range for transaction search
- `:termName`: Optional terminal name filter

Would you like me to explain any specific part in more detail?

### You

for daily_transaction_count > 5 can we filter in alltransaction instead

### Claude

Yes, we can move that filter to the AllTransactions CTE for better performance since we're filtering earlier in the process. Here's the modified query:

```sql
WITH 
    REVERSALS AS(
        SELECT t.revrequestid 
        FROM a4m.TTLG T 
        where t.branch=1 and  
        t.respcode = 1 and t.type =420
        and t.termclass=1 
        and t.termpsname='ABOA'                
        AND t.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
        AND t.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS') + 14
    ),
    AllTransactions AS (
        SELECT
            ROW_NUMBER() OVER (PARTITION BY tt.id ORDER BY tt.code) as GET_ORDER,
            tt.id,
            tt.pan,
            tt.termname,
            tt.time,
            CASE 
                WHEN tt.currency = 116 THEN tt.amount / 4000 
                ELSE tt.amount 
            END AS amount,
            tt.termcity,
            tt.trancode,
            tt.type,
            tt.termpsname,
            tt.authpsname,
            tt.respcode,
            tt.issuercountry,
            TRUNC (tt.time) AS transaction_date,
            try.name AS country_name,
            COUNT(*) OVER (
                PARTITION BY tt.termname, tt.pan, TRUNC(tt.time)
            ) as daily_transaction_count
        FROM
            a4m.ttlg tt
            JOIN A4M.treferencecountry try ON tt.issuercountry = try.code
        WHERE tt.branch =1
            AND tt.trancode = '10'
            AND tt.type = 200
            AND tt.termpsname = 'ABOA'
            AND tt.authpsname <> 'ABOA'
            AND tt.respcode = 1
            AND tt.issuercountry IN (764, 608, 710, 156, 704, 784, 418, 586, 136, 120)
            AND tt.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
            AND tt.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS')
            AND tt.REVREQUESTID IS NULL
            AND tt.id NOT IN(SELECT revrequestid from REVERSALS)
    ),
    TransactionCounts AS (
        SELECT 
            bt.*,
            COUNT(*) OVER (PARTITION BY bt.termname) as terminal_total_transactions
        FROM AllTransactions bt
        WHERE GET_ORDER = 1
        AND (bt.amount >= 8000 OR bt.daily_transaction_count > 5)
    )
SELECT
    at.id,
    at.termname,
    at.pan,
    at.time,
    at.amount,
    at.termcity,
    at.country_name as name,
    at.terminal_total_transactions as TOTAL
FROM
    TransactionCounts at
WHERE
    (:termName IS NULL OR at.termname = :termName)
    AND GET_ORDER = 1;
```

Key changes made:
1. Moved the `daily_transaction_count` calculation to the AllTransactions CTE
2. Added the filter `(bt.amount >= 8000 OR bt.daily_transaction_count > 5)` to the TransactionCounts CTE
3. Removed these conditions from the final WHERE clause since they're now handled earlier

This should be more efficient as it filters out non-matching transactions earlier in the query execution process. Would you like me to explain any specific part of these changes?

### You

i mean here AllTransactions can we filter there

### Claude

Ah yes, we can further optimize by filtering for high transaction counts directly in the AllTransactions CTE. Here's how we can do it:

```sql
WITH 
    REVERSALS AS(
        SELECT t.revrequestid 
        FROM a4m.TTLG T 
        where t.branch=1 and  
        t.respcode = 1 and t.type =420
        and t.termclass=1 
        and t.termpsname='ABOA'                
        AND t.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
        AND t.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS') + 14
    ),
    AllTransactions AS (
        WITH PreFilter AS (
            SELECT 
                tt.*,
                try.name AS country_name,
                COUNT(*) OVER (
                    PARTITION BY tt.termname, tt.pan, TRUNC(tt.time)
                ) as daily_transaction_count
            FROM a4m.ttlg tt
            JOIN A4M.treferencecountry try ON tt.issuercountry = try.code
            WHERE tt.branch =1
                AND tt.trancode = '10'
                AND tt.type = 200
                AND tt.termpsname = 'ABOA'
                AND tt.authpsname <> 'ABOA'
                AND tt.respcode = 1
                AND tt.issuercountry IN (764, 608, 710, 156, 704, 784, 418, 586, 136, 120)
                AND tt.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
                AND tt.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS')
                AND tt.REVREQUESTID IS NULL
                AND tt.id NOT IN(SELECT revrequestid from REVERSALS)
        )
        SELECT
            ROW_NUMBER() OVER (PARTITION BY id ORDER BY code) as GET_ORDER,
            id,
            pan,
            termname,
            time,
            CASE 
                WHEN currency = 116 THEN amount / 4000 
                ELSE amount 
            END AS amount,
            termcity,
            trancode,
            type,
            termpsname,
            authpsname,
            respcode,
            issuercountry,
            TRUNC(time) AS transaction_date,
            country_name
        FROM PreFilter
        WHERE daily_transaction_count > 5
    ),
    TransactionCounts AS (
        SELECT 
            bt.*,
            COUNT(*) OVER (PARTITION BY bt.termname) as terminal_total_transactions
        FROM AllTransactions bt
        WHERE GET_ORDER = 1
        AND bt.amount >= 8000
    )
SELECT
    at.id,
    at.termname,
    at.pan,
    at.time,
    at.amount,
    at.termcity,
    at.country_name as name,
    at.terminal_total_transactions as TOTAL
FROM
    TransactionCounts at
WHERE
    (:termName IS NULL OR at.termname = :termName)
    AND GET_ORDER = 1;
```

Key changes:
1. Added a nested CTE `PreFilter` inside `AllTransactions` to calculate daily_transaction_count first
2. Filter for `daily_transaction_count > 5` is now applied in AllTransactions
3. Only the amount >= 8000 condition remains in TransactionCounts

This approach should be more efficient as it:
- Filters out low-frequency transactions earlier in the process
- Reduces the number of rows that need to be processed in subsequent CTEs
- Maintains the same logic but processes it more efficiently

Would you like me to explain any part of these changes in more detail?

### You

now the query are complex

### Claude

You're right, let's simplify it. The main issue is we want to filter transactions where the same card is used more than 5 times per day at a terminal, or has large amounts. Here's a cleaner version:

```sql
WITH 
REVERSALS AS(
    SELECT t.revrequestid 
    FROM a4m.TTLG T 
    where t.branch=1 and  
    t.respcode = 1 and t.type =420
    and t.termclass=1 
    and t.termpsname='ABOA'                
    AND t.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
    AND t.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS') + 14
),
AllTransactions AS (
    SELECT
        tt.id,
        tt.pan,
        tt.termname,
        tt.time,
        CASE 
            WHEN tt.currency = 116 THEN tt.amount / 4000 
            ELSE tt.amount 
        END AS amount,
        tt.termcity,
        try.name AS country_name,
        COUNT(*) OVER (PARTITION BY tt.termname) as terminal_total_transactions,
        COUNT(*) OVER (PARTITION BY tt.termname, tt.pan, TRUNC(tt.time)) as daily_transaction_count
    FROM a4m.ttlg tt
    JOIN A4M.treferencecountry try ON tt.issuercountry = try.code
    WHERE tt.branch = 1
        AND tt.trancode = '10'
        AND tt.type = 200
        AND tt.termpsname = 'ABOA'
        AND tt.authpsname <> 'ABOA'
        AND tt.respcode = 1
        AND tt.issuercountry IN (764, 608, 710, 156, 704, 784, 418, 586, 136, 120)
        AND tt.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
        AND tt.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS')
        AND tt.REVREQUESTID IS NULL
        AND tt.id NOT IN(SELECT revrequestid from REVERSALS)
)
SELECT
    id,
    termname,
    pan,
    time,
    amount,
    termcity,
    country_name as name,
    terminal_total_transactions as TOTAL
FROM AllTransactions 
WHERE (:termName IS NULL OR termname = :termName)
AND (amount >= 8000 OR daily_transaction_count > 5);
```

Key changes:
1. Removed unnecessary CTEs and row numbering
2. Combined all calculations in AllTransactions
3. Simplified the final WHERE clause
4. Kept only essential columns

The query still does the same thing - finds transactions where:
- Amount is >= 8000 OR
- Same card used > 5 times per day at same terminal

Is this clearer?

### You

so we must use cte or else we cant use count for the condition?

### Claude

Yes, we need to use a CTE (Common Table Expression) or a subquery in this case because of how SQL processes data. Here's why:

1. We want to filter based on a COUNT calculation (daily_transaction_count > 5)
2. This COUNT needs to be calculated using a window function (COUNT() OVER...)
3. You cannot use window functions directly in a WHERE clause

So you have two main options:

1. Using CTE (what we did above):
```sql
WITH AllTransactions AS (
    SELECT 
        *,
        COUNT(*) OVER (...) as daily_transaction_count
    FROM table
)
SELECT * FROM AllTransactions 
WHERE daily_transaction_count > 5
```

2. Using a subquery:
```sql
SELECT * FROM (
    SELECT 
        *,
        COUNT(*) OVER (...) as daily_transaction_count
    FROM table
) 
WHERE daily_transaction_count > 5
```

Both achieve the same thing - they let you:
1. First calculate the COUNT using window functions
2. Then filter based on that COUNT

Without either a CTE or subquery, you couldn't write something like:
```sql
-- This won't work:
SELECT *
FROM table
WHERE COUNT(*) OVER (...) > 5   -- Can't use window functions in WHERE
```

Would you like me to explain more about why window functions can't be used directly in WHERE clauses?

### You

if we dont use window function can we use count for condition withiut cte

### Claude

Yes, you can use COUNT with a HAVING clause without needing a CTE or window function. Here's an example:

```sql
SELECT 
    tt.id,
    tt.pan,
    tt.termname,
    tt.time,
    CASE 
        WHEN tt.currency = 116 THEN tt.amount / 4000 
        ELSE tt.amount 
    END AS amount,
    tt.termcity,
    try.name AS country_name
FROM a4m.ttlg tt
JOIN A4M.treferencecountry try ON tt.issuercountry = try.code
WHERE tt.branch = 1
    AND tt.trancode = '10'
    AND tt.type = 200
    AND tt.termpsname = 'ABOA'
    AND tt.authpsname <> 'ABOA'
    AND tt.respcode = 1
    AND tt.issuercountry IN (764, 608, 710, 156, 704, 784, 418, 586, 136, 120)
    AND tt.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
    AND tt.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS')
    AND tt.REVREQUESTID IS NULL
    AND tt.id NOT IN(SELECT revrequestid from REVERSALS)
GROUP BY 
    tt.id, tt.pan, tt.termname, tt.time, tt.amount, 
    tt.currency, tt.termcity, try.name, TRUNC(tt.time)
HAVING COUNT(*) > 5 OR amount >= 8000
```

The key differences are:
1. Use GROUP BY to group the rows
2. Use HAVING instead of WHERE for the count condition
3. No need for window functions or CTEs

However, note that GROUP BY requires you to include all non-aggregated columns you want to select.

### You

can having use window function

### Claude

No, HAVING cannot use window functions. HAVING is used with GROUP BY aggregate functions (like COUNT, SUM, AVG, etc.) but not with window functions (like COUNT OVER, ROW_NUMBER, etc.).

Here's why:
- HAVING works on grouped results after GROUP BY
- Window functions work on result sets across rows without grouping

Example that works (with HAVING):
```sql
SELECT column1 
FROM table 
GROUP BY column1 
HAVING COUNT(*) > 5
```

Example that won't work (window function in HAVING):
```sql
SELECT column1 
FROM table 
GROUP BY column1 
HAVING COUNT(*) OVER (PARTITION BY column2) > 5  -- This will fail
```

For window functions, you need to use either:
1. CTE (WITH clause)
2. Subquery
3. Derived table

This is why we needed the CTE in our previous query to use COUNT OVER for daily transaction counts.

### You

so having is count entire result

### Claude

Yes, HAVING applies to the entire grouped result set. Let me explain with a simple example:

```sql
SELECT department, COUNT(*) as emp_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 10
```

Here's how it works:
1. First it groups all employees by department
2. Then counts employees in each group
3. HAVING filters only departments with more than 10 employees

Whereas with window functions like:
```sql
SELECT department, 
       COUNT(*) OVER (PARTITION BY department) as dept_count
FROM employees 
```
The count is calculated for each row while maintaining individual rows.

So in our original query context:
- If we use HAVING COUNT(*) > 5, it would count all transactions for each group
- When we used COUNT(*) OVER (PARTITION BY termname, pan, TRUNC(time)), it counted transactions per card per terminal per day while keeping each transaction row

That's why we needed the window function with CTE - to keep individual transactions while still checking frequency patterns.

### You

can we use having to count terminalname that have more than 5 pan its mean have more than 5 transaction

### Claude

Yes, we can use HAVING to find terminals that have processed more than 5 different cards (PANs). Here's how:

```sql
SELECT 
    tt.termname,
    COUNT(DISTINCT tt.pan) as unique_cards
FROM a4m.ttlg tt
WHERE tt.branch = 1
    AND tt.trancode = '10'
    AND tt.type = 200
    AND tt.termpsname = 'ABOA'
    AND tt.authpsname <> 'ABOA'
    AND tt.respcode = 1
    AND tt.issuercountry IN (764, 608, 710, 156, 704, 784, 418, 586, 136, 120)
    AND tt.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
    AND tt.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS')
GROUP BY tt.termname
HAVING COUNT(DISTINCT tt.pan) > 5;
```

This query:
1. Groups transactions by terminal
2. Counts distinct PANs (cards) per terminal using COUNT(DISTINCT)
3. Shows only terminals that processed more than 5 different cards

You can also include date in grouping to get per-day stats:
```sql
SELECT 
    tt.termname,
    TRUNC(tt.time) as trans_date,
    COUNT(DISTINCT tt.pan) as unique_cards
FROM a4m.ttlg tt
WHERE tt.branch = 1
    AND tt.trancode = '10'
    AND tt.type = 200
    AND tt.termpsname = 'ABOA'
    AND tt.authpsname <> 'ABOA'
    AND tt.respcode = 1
    AND tt.issuercountry IN (764, 608, 710, 156, 704, 784, 418, 586, 136, 120)
    AND tt.time >= TO_DATE(:startDate, 'DD/MM/YYYY HH24:MI:SS')
    AND tt.time <= TO_DATE(:endDate, 'DD/MM/YYYY HH24:MI:SS')
GROUP BY tt.termname, TRUNC(tt.time)
HAVING COUNT(DISTINCT tt.pan) > 5;
```

This shows terminals that processed more than 5 different cards in a single day.
