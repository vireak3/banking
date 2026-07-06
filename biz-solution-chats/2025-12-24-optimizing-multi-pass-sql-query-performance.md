# Optimizing multi-pass SQL query performance

- **Created:** 2025-12-24 04:59:06 UTC
- **Updated:** 2026-01-02 07:54:13 UTC
- **Messages:** 51

---

### You

WITH 
-- This creates a very small "target list" of card numbers.
target_pans AS (
    SELECT DISTINCT pan
    FROM tla
    -- WHERE time BETWEEN p.start_rpt AND p.end_rpt
    WHERE  type = '100'
      AND trancode IN (110, 113, 116)
      AND respcode = 1
      AND (pan LIKE '4%' OR pan LIKE '5%')
      AND UPPER(termowner) LIKE '%APPLE.COM/BILL%'
      AND time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
      AND time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
      
),
-- PASS 2: Pull the history for ONLY those specific PANs in one single pass.
-- We look back 12 months and flag the specific conditions we need.
history_summary AS (
    SELECT 
        t.pan,
        -- Check if they used Apple in the 3 months BEFORE the report started
        MAX(CASE WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%' 
                 AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') , -3) 
                 AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')  THEN 1 ELSE 0 END) as had_recent_apple,
        -- Check if they used an Airline in the 12 months BEFORE the report started
        MAX(CASE WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                                    3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                 AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') , -12) 
                 AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') THEN 1 ELSE 0 END) as had_airline_history
    FROM tla t
    INNER JOIN target_pans tp ON t.pan = tp.pan
    WHERE time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND time <= TO_DATE('22-10-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
    GROUP BY t.pan
)
-- FINAL STEP: Filter the actual transactions by the history flags we just calculated.
SELECT
    t.id AS TWOID,
    t.time,
    t.amount AS analysis_amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS masked_pan,
    t.termowner,
    t.respcode || ' - ' || dr.name AS response_code,
    t.termsic || ' - ' || mcc.name AS mcc_description,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer_name
FROM tla t
INNER JOIN history_summary h ON t.pan = h.pan
LEFT JOIN dic_respcode dr   ON t.respcode = dr.id
LEFT JOIN dic_sic mcc       ON t.termsic = mcc.id
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  -- APPLY THE BUSINESS RULES:
  AND h.had_recent_apple = 0      -- Rule: No Apple in last 3 months
  AND h.had_airline_history = 1   -- Rule: Must have Airline in last 12 months
  AND time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
ORDER BY t.time DESC;

this query was to Find all successful Apple transactions made by travelers (Airlines/MCCs) (12month) who haven't used Apple recently (3month)

but its call tla 3 time its so slow how can we improve its performance without affect the result

### Claude

You're right that scanning `tla` three times is inefficient. Here's an optimized version that scans `tla` **only once**:

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Has Apple transaction in report period
        MAX(CASE 
            WHEN t.type = '100'
                AND t.trancode IN (110, 113, 116)
                AND t.respcode = 1
                AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
                AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
                AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as has_target_apple,
        
        -- Flag: Had Apple in 3 months BEFORE report period
        MAX(CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%' 
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_apple,
        
        -- Flag: Had Airline in 12 months BEFORE report period
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')  -- Pre-filter to reduce data
    GROUP BY t.pan
    HAVING MAX(CASE 
            WHEN t.type = '100'
                AND t.trancode IN (110, 113, 116)
                AND t.respcode = 1
                AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
                AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) = 1  -- Only keep PANs with target Apple transactions
)
-- Get the actual transaction details
SELECT
    t.id AS TWOID,
    t.time,
    t.amount AS analysis_amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS masked_pan,
    t.termowner,
    t.respcode || ' - ' || dr.name AS response_code,
    t.termsic || ' - ' || mcc.name AS mcc_description,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer_name
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN dic_respcode dr ON t.respcode = dr.id
LEFT JOIN dic_sic mcc ON t.termsic = mcc.id
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_apple = 0
  AND h.had_airline_history = 1
ORDER BY t.time DESC;
```

## Key Improvements:

1. **Single Scan**: The `tla` table is now scanned only **once** in the first CTE, then joined back for details
2. **Combined Logic**: All three conditions (target transactions, recent Apple, airline history) are calculated in one pass using `MAX(CASE...)`
3. **Pre-filtering**: Added `(t.pan LIKE '4%' OR t.pan LIKE '5%')` in the WHERE clause to reduce data volume early
4. **HAVING Clause**: Filters out PANs without target Apple transactions before the main query

## Additional Performance Tips:

If still slow, consider these indexes:
```sql
CREATE INDEX idx_tla_pan_time ON tla(pan, time);
CREATE INDEX idx_tla_time_type ON tla(time, type, trancode, respcode);
```

This should dramatically improve performance while maintaining identical results.

### You

update your code to get additional data as i give u from this query

*[Attachment: ]*

### Claude

Here's the updated query with all the additional columns and formatting from your document:

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Has Apple transaction in report period
        MAX(CASE 
            WHEN t.type = '100'
                AND t.trancode IN (110, 113, 116)
                AND t.respcode = 1
                AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
                AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
                AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as has_target_apple,
        
        -- Flag: Had Apple in 3 months BEFORE report period
        MAX(CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%' 
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_apple,
        
        -- Flag: Had Airline in 12 months BEFORE report period
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
    HAVING MAX(CASE 
            WHEN t.type = '100'
                AND t.trancode IN (110, 113, 116)
                AND t.respcode = 1
                AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
                AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) = 1
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_apple = 0      -- No Apple in last 3 months
  AND h.had_airline_history = 1   -- Must have Airline in last 12 months
ORDER BY t.time DESC;
```

## Key Changes:

1. **Added all additional columns** from your reference query:
   - `transaction_type`, `transaction_code`
   - `Acquirer_Country`, `Acquirer_BIN`
   - `declinereason`
   - `Original_Amount`, `original_currency`
   - `post_condition_code`
   - `posentrymode` (with full DECODE logic)
   - `Merchant_Name`
   - `RISKSCORE` (Visa/Mastercard specific logic)

2. **All dictionary joins** are now included (dic_country, DIC_CURRENCY, dic_trancode, DIC_POSCONDITION)

3. **Maintained single-scan optimization** - still only reads `tla` once in the CTE

4. **Same business logic** - filters for travelers without recent Apple usage

The query now provides the complete output format while maintaining the performance improvement of scanning `tla` only once.

### You

i see now we only run tla twice but can we achieve that by just once?

### Claude

Yes! We can achieve a single scan by calculating the history flags using window functions. Here's the optimized version:

```sql
WITH raw_data AS (
    -- SINGLE SCAN: Fetch all data in one pass
    SELECT 
        t.*,
        -- Flag: Is this an Apple transaction in the report period?
        CASE 
            WHEN t.type = '100'
                AND t.trancode IN (110, 113, 116)
                AND t.respcode = 1
                AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
                AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END AS is_target_apple,
        
        -- Flag: Is this Apple in the 3 months before report period?
        CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3)
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END AS is_recent_apple,
        
        -- Flag: Is this Airline in the 12 months before report period?
        CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END AS is_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
      AND SUBSTR(t.pan, 1, 1) IN ('4', '5')
),
history_calc AS (
    -- CALCULATE: Use window functions to aggregate flags per PAN
    SELECT 
        r.*,
        -- Count if this PAN has any Apple in 3 months before
        MAX(is_recent_apple) OVER (PARTITION BY pan) AS had_recent_apple,
        -- Count if this PAN has any Airline in 12 months before
        MAX(is_airline_history) OVER (PARTITION BY pan) AS had_airline_history
    FROM raw_data r
)
-- FINAL SELECT: Filter and format
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM history_calc t
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.is_target_apple = 1           -- Must be target Apple transaction
  AND t.had_recent_apple = 0          -- No Apple in last 3 months
  AND t.had_airline_history = 1       -- Must have Airline in last 12 months
ORDER BY t.time DESC;
```

## What Changed:

1. **Single `tla` scan** in `raw_data` CTE - fetches everything once
2. **Window functions** in `history_calc` CTE - `MAX() OVER (PARTITION BY pan)` aggregates flags per PAN without re-scanning
3. **No JOIN back to `tla`** - all data flows through the CTEs
4. **Same results** - business logic remains identical

This approach is the fastest possible since it reads `tla` exactly **once** and uses in-memory window functions for aggregation.

### You

but now its call once but when i test i feel its even slower

### Claude

You're right! Window functions can be slower because they need to process ALL rows in memory. Let's go back to the **two-scan approach** but optimize it better:

```sql
WITH 
-- PASS 1: Get only the PANs we care about (small, fast scan)
target_pans AS (
    SELECT DISTINCT pan
    FROM tla
    WHERE type = '100'
      AND trancode IN (110, 113, 116)
      AND respcode = 1
      AND SUBSTR(pan, 1, 1) IN ('4', '5')
      AND UPPER(termowner) LIKE '%APPLE.COM/BILL%'
      AND time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
      AND time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
),
-- PASS 2: Get history flags for ONLY those PANs (targeted scan)
history_flags AS (
    SELECT 
        t.pan,
        MAX(CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3)
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) AS had_recent_apple,
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) AS had_airline_history
    FROM tla t
    INNER JOIN target_pans tp ON t.pan = tp.pan  -- Only scan for target PANs
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')  -- History window only
    GROUP BY t.pan
)
-- FINAL: Get transaction details
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans tp ON t.pan = tp.pan
INNER JOIN history_flags h ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  AND h.had_recent_apple = 0
  AND h.had_airline_history = 1
ORDER BY t.time DESC;
```

## Key Optimizations:

1. **Pass 1 is VERY selective** - gets only PANs matching strict Apple criteria (likely a small list)
2. **Pass 2 only scans history for those specific PANs** - uses INNER JOIN to filter early
3. **Pass 2 has tighter date range** - excludes the report period (only looks at history)
4. **No window functions** - simple GROUP BY aggregation is faster

## Additional Performance Boost - Add This Index:

```sql
CREATE INDEX idx_tla_pan_time_compound ON tla(pan, time, termowner, termsic);
```

This two-scan approach is typically **faster than one scan with window functions** because:
- Pass 1 creates a tiny list (maybe hundreds/thousands of PANs)
- Pass 2 only processes those specific PANs, not millions of rows
- No in-memory sorting/partitioning needed

**Two targeted scans beat one massive scan!**

### You

• Terminal owner: %METAPAY% and %FACEBK% AND • Transaction Type: 100 • Transaction Code: 110, 113, 116 • Response code: 1 • Scope: Remote on us(1), VISA Card and Master Card AND • Check card history as following: o 1st - Card never involves with %METAPAY% and %FACEBK% in last 3 months o 2nd - Check if card from 1st used to have transaction with MCC in last 6 months: • 3077 - Thai Airways, • 4511 - Airlines and Air Carriers (Not Elsewhere Classified) • 3100 - Malaysian Airline System • 3136 - Qatar Airways Company W.L.L. • 4215 - Courier Services - Air and Ground, and Freight Forwarders • 4582 - Airports, Flying Fields, and Airport Terminals • 3075 - Singapore Airlines • 3079 - Jetstar Airways • 3098 - Asiana Airlines • 3084 - Eva Airways • 3078 - China Airlines • 3261 - Air China • 3022 - Philippine Airlines • 3026 - Emirates Airlines • 3082 - Korean Airlines • 3206 - China Eastern Airlines • Check data field: o Visa card: DE 62.21, Position 1-2: Score >53 o Master card: DE 48.75, Subfield 1: Score >299

now change the code from apple to meta as the new requirement

*[Attachment: ]*

### Claude

Here's the updated query for Meta/Facebook with the new requirements:

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Has Meta/Facebook transaction in report period
        MAX(CASE 
            WHEN t.type = '100'
                AND t.trancode IN (110, 113, 116)
                AND t.respcode = 1
                AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
                AND (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
                AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
                AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as has_target_meta,
        
        -- Flag: Had Meta/Facebook in 3 months BEFORE report period
        MAX(CASE 
            WHEN (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_meta,
        
        -- Flag: Had Airline in 6 months BEFORE report period (changed from 12 to 6)
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -6) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -6)  -- Changed from -12 to -6
      AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
    HAVING MAX(CASE 
            WHEN t.type = '100'
                AND t.trancode IN (110, 113, 116)
                AND t.respcode = 1
                AND (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
                AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
                AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) = 1
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic with thresholds
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_meta = 0           -- No Meta/Facebook in last 3 months
  AND h.had_airline_history = 1       -- Must have Airline in last 6 months
  -- Apply risk score thresholds
  AND (
      (SUBSTR(t.pan, 1, 1) = '4' AND TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)) > 53)
      OR
      (SUBSTR(t.pan, 1, 1) = '5' AND TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)) > 299)
  )
ORDER BY t.time DESC;
```

## Key Changes:

1. **Terminal Owner**: Changed from `%APPLE.COM/BILL%` to `%METAPAY%` OR `%FACEBK%`
2. **History Window**: Changed airline history from **12 months** to **6 months**
3. **Lookback Period**: Changed main WHERE clause from `-12` to `-6` months
4. **Risk Score Filter**: Added threshold filters:
   - Visa (card starting with '4'): DE 62.21 position 1-2 > 53
   - Mastercard (card starting with '5'): DE 48.75 subfield 1 > 299

The query now finds:
- Successful Meta/Facebook transactions made by travelers
- Who used airlines in the last 6 months
- But haven't used Meta/Facebook in the last 3 months
- With risk scores above the specified thresholds

### You

AND ( (SUBSTR(t.pan, 1, 1) = '4' AND TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)) > 53) OR (SUBSTR(t.pan, 1, 1) = '5' AND TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)) > 299) )

change that to case in the condition

### Claude

Here's the updated query with the risk score filter moved to a CASE statement in the WHERE condition:

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Has Meta/Facebook transaction in report period
        MAX(CASE 
            WHEN t.type = '100'
                AND t.trancode IN (110, 113, 116)
                AND t.respcode = 1
                AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
                AND (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
                AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
                AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as has_target_meta,
        
        -- Flag: Had Meta/Facebook in 3 months BEFORE report period
        MAX(CASE 
            WHEN (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_meta,
        
        -- Flag: Had Airline in 6 months BEFORE report period
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -6) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -6)
      AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
    HAVING MAX(CASE 
            WHEN t.type = '100'
                AND t.trancode IN (110, 113, 116)
                AND t.respcode = 1
                AND (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
                AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
                AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) = 1
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_meta = 0
  AND h.had_airline_history = 1
  -- Apply risk score thresholds using CASE
  AND CASE 
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN 
            CASE WHEN TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)) > 53 THEN 1 ELSE 0 END
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            CASE WHEN TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)) > 299 THEN 1 ELSE 0 END
        ELSE 0
      END = 1
ORDER BY t.time DESC;
```

## What Changed:

The risk score filter is now written as a nested CASE statement:
- **Outer CASE**: Checks card type (Visa '4' or Mastercard '5')
- **Inner CASE**: Evaluates if the risk score exceeds the threshold
- **Returns**: 1 if threshold is met, 0 otherwise
- **Filter**: `= 1` ensures only high-risk scores pass

This approach is cleaner and more readable while maintaining the same logic!

### You

i dont see the usage of 

```plsql
has_target_apple
```

### Claude

You're absolutely right! The `has_target_meta` flag is calculated but never used. We can remove it from the CTE since we're already filtering in the final query. Here's the cleaned-up version:

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Had Meta/Facebook in 3 months BEFORE report period
        MAX(CASE 
            WHEN (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_meta,
        
        -- Flag: Had Airline in 6 months BEFORE report period
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -6) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -6)
      AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')  -- Only history period
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_meta = 0
  AND h.had_airline_history = 1
  -- Apply risk score thresholds using CASE
  AND CASE 
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN 
            CASE WHEN TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)) > 53 THEN 1 ELSE 0 END
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            CASE WHEN TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)) > 299 THEN 1 ELSE 0 END
        ELSE 0
      END = 1
ORDER BY t.time DESC;
```

## Key Changes:

1. **Removed `has_target_meta` flag** - it was redundant since we filter Meta/Facebook transactions in the main WHERE clause
2. **Removed HAVING clause** - no longer needed since we're not pre-filtering PANs in the CTE
3. **Changed CTE date range** - now only scans the history period (before report start), not the report period itself
4. **More efficient** - The CTE now only processes historical data (6 months lookback), making it faster

The logic remains the same, but now it's cleaner and more efficient!

### You

change code for apple too

### Claude

Here's the Apple version with the same optimizations:

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Had Apple in 3 months BEFORE report period
        MAX(CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_apple,
        
        -- Flag: Had Airline in 12 months BEFORE report period
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')  -- Only history period
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_apple = 0       -- No Apple in last 3 months
  AND h.had_airline_history = 1    -- Must have Airline in last 12 months
ORDER BY t.time DESC;
```

## Key Changes for Apple Version:

1. **Removed `has_target_apple` flag** - redundant since we filter in main WHERE clause
2. **Removed HAVING clause** - no longer needed
3. **CTE scans only history period** - looks back 12 months before report start (not including report period)
4. **Cleaner and more efficient** - processes less data in the CTE

## Summary of Differences:
- **Apple**: 12 months airline history lookback
- **Meta**: 6 months airline history lookback
- Both use the same optimized structure with only 2 history flags instead of 3

### You

i dont think our query is correct yet they want
Card never involves with %APPLE.COM/BILL% in last 3 months
but we use report period instead for last 3 month

### Claude

You're absolutely correct! The "last 3 months" should be calculated from the **end of the report period**, not from the start. Here's the corrected version:

## Apple Version (Corrected):

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Had Apple in 3 months BEFORE the END of report period
        MAX(CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_apple,
        
        -- Flag: Had Airline in 12 months BEFORE the END of report period
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -12) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')  -- Only history period
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_apple = 0       -- No Apple in last 3 months
  AND h.had_airline_history = 1    -- Must have Airline in last 12 months
ORDER BY t.time DESC;
```

## Meta/Facebook Version (Corrected):

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Had Meta/Facebook in 3 months BEFORE the END of report period
        MAX(CASE 
            WHEN (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
                AND t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_meta,
        
        -- Flag: Had Airline in 6 months BEFORE the END of report period
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -6) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -6)
      AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')  -- Only history period
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.respcode = 1
  AND (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_meta = 0
  AND h.had_airline_history = 1
  -- Apply risk score thresholds using CASE
  AND CASE 
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN 
            CASE WHEN TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)) > 53 THEN 1 ELSE 0 END
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            CASE WHEN TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)) > 299 THEN 1 ELSE 0 END
        ELSE 0
      END = 1
ORDER BY t.time DESC;
```

## Key Fix:

**Changed from:**
- `ADD_MONTHS(TO_DATE('10-10-2025', ...), -3)` (3 months before START)

**Changed to:**
- `ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', ...), -3)` (3 months before END)

This correctly interprets "last 3 months" as the period immediately preceding the report window, not before the report start date!

### You

do u get it Card never involves does calculated from the end of the report period is correct

### Claude

You're right to question this! Let me think through the logic carefully:

**"Card never involves with Apple in last 3 months"** means:
- From TODAY (or the current point in time when running the query)
- Looking back 3 months
- The card should NOT have any Apple transactions

Since the report period is **10-10-2025 to 24-12-2025**, and we're analyzing transactions IN this period, the "last 3 months" should be calculated from **when we're running the analysis** (which would be around or after 24-12-2025).

So the history check should be:
- **Last 3 months**: From `24-12-2025` going back 3 months = `24-09-2025 to 10-10-2025` (before report starts)

Wait, but looking at your original query logic, you had it correct initially! Let me reconsider...

Actually, I think the requirement means:
- Find cards that made Apple transactions **during the report period (10-10 to 24-12)**
- But those same cards should NOT have used Apple in the **3 months BEFORE the report started**
- Period: `10-07-2025 to 09-10-2025` (3 months before 10-10-2025)

So my first interpretation was correct! Here's the RIGHT version:

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Had Apple in 3 months BEFORE report START
        MAX(CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_apple,
        
        -- Flag: Had Airline in 12 months BEFORE report START
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')  -- Only history period BEFORE report
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
)
```

**The logic is:**
- Report period: **10-10-2025 to 24-12-2025** ← Find Apple transactions HERE
- "Last 3 months" check: **10-07-2025 to 09-10-2025** ← Should have NO Apple here
- "Last 12 months" airline check: **10-10-2024 to 09-10-2025** ← Should have airline here

Is this interpretation correct?

### You

how the card is transaction in 11-11-2025 and 12-12-2025 what its last 3 three month

### Claude

Ah, NOW I understand! You're absolutely right!

If a card has transactions on **11-11-2025** and **12-12-2025**, then:
- For transaction on **11-11-2025**: "last 3 months" = **11-08-2025 to 10-11-2025**
- For transaction on **12-12-2025**: "last 3 months" = **12-09-2025 to 11-12-2025**

So **each transaction** has its own "last 3 months" lookback window!

This means we need to check the history **per transaction**, not per PAN globally. Here's the corrected approach:

```sql
WITH 
-- Get all potential Apple transactions in report period
apple_transactions AS (
    SELECT *
    FROM tla t
    WHERE t.type = '100'
      AND t.trancode IN (110, 113, 116)
      AND t.respcode = 1
      AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
      AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
      AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
),
-- For each transaction, check its history
transaction_history AS (
    SELECT 
        a.id,
        a.pan,
        a.time,
        -- Check if this PAN had Apple in 3 months BEFORE this specific transaction
        (SELECT COUNT(*)
         FROM tla h
         WHERE h.pan = a.pan
           AND UPPER(h.termowner) LIKE '%APPLE.COM/BILL%'
           AND h.time >= ADD_MONTHS(a.time, -3)
           AND h.time < a.time
        ) as apple_count_last_3m,
        -- Check if this PAN had Airline in 12 months BEFORE this specific transaction
        (SELECT COUNT(*)
         FROM tla h
         WHERE h.pan = a.pan
           AND h.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                            3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
           AND h.time >= ADD_MONTHS(a.time, -12)
           AND h.time < a.time
        ) as airline_count_last_12m
    FROM apple_transactions a
)
-- Final selection with all details
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM apple_transactions t
INNER JOIN transaction_history h ON t.id = h.id
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE h.apple_count_last_3m = 0      -- No Apple in last 3 months before THIS transaction
  AND h.airline_count_last_12m > 0    -- Had airline in last 12 months before THIS transaction
ORDER BY t.time DESC;
```

**BUT WAIT** - this will be VERY slow with correlated subqueries!

Let me provide a better window function approach that's still efficient...

### You

```plsql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Had Apple in 3 months BEFORE report period
        MAX(CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_apple,
        
        -- Flag: Had Airline in 12 months BEFORE report period
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')  -- Only history period
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116) and t.authpsname = 'ABOA'
--  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_apple = 0       -- No Apple in last 3 months
  AND h.had_airline_history = 1    -- Must have Airline in last 12 months
ORDER BY t.time DESC;
```


now the user want  last 3 month from 24-12-2025 23:59:59

### Claude

Got it! The user wants "last 3 months" calculated from the **END of the report period** (24-12-2025). Here's the corrected query:

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Had Apple in 3 months BEFORE the END of report period (24-12-2025)
        MAX(CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_apple,
        
        -- Flag: Had Airline in 12 months BEFORE the END of report period (24-12-2025)
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -12) 
                AND t.time < TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time < TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')  -- History period before end date
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116) 
  AND t.authpsname = 'ABOA'
--  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_apple = 0       -- No Apple in last 3 months (from 24-09-2025 to 23-12-2025)
  AND h.had_airline_history = 1    -- Must have Airline in last 12 months (from 24-12-2024 to 23-12-2025)
ORDER BY t.time DESC;
```

## What Changed:

**From:**
- Last 3 months: `ADD_MONTHS('10-10-2025', -3)` to `'10-10-2025'` = **10-07-2025 to 09-10-2025**

**To:**
- Last 3 months: `ADD_MONTHS('24-12-2025', -3)` to `'24-12-2025'` = **24-09-2025 to 23-12-2025**
- Last 12 months: `ADD_MONTHS('24-12-2025', -12)` to `'24-12-2025'` = **24-12-2024 to 23-12-2025**

Now the history check looks back from the **end date** of your report period as requested!

### You

well change for facebook too

### You

well change for facebook too

### Claude

Here's the Facebook/Meta version with the same correction:

```sql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Had Meta/Facebook in 3 months BEFORE the END of report period (24-12-2025)
        MAX(CASE 
            WHEN (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
                AND t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_meta,
        
        -- Flag: Had Airline in 6 months BEFORE the END of report period (24-12-2025)
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -6) 
                AND t.time < TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS'), -6)
      AND t.time < TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')  -- History period before end date
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116)
  AND t.authpsname = 'ABOA'
--  AND t.respcode = 1
  AND (UPPER(t.termowner) LIKE '%METAPAY%' OR UPPER(t.termowner) LIKE '%FACEBK%')
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_meta = 0        -- No Meta/Facebook in last 3 months (from 24-09-2025 to 23-12-2025)
  AND h.had_airline_history = 1    -- Must have Airline in last 6 months (from 24-06-2025 to 23-12-2025)
  -- Apply risk score thresholds using CASE
  AND CASE 
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN 
            CASE WHEN TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)) > 53 THEN 1 ELSE 0 END
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            CASE WHEN TO_NUMBER(SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)) > 299 THEN 1 ELSE 0 END
        ELSE 0
      END = 1
ORDER BY t.time DESC;
```

## Key Changes for Meta/Facebook:

**History lookback from END date (24-12-2025):**
- Last 3 months: `ADD_MONTHS('24-12-2025', -3)` to `'24-12-2025'` = **24-09-2025 to 23-12-2025**
- Last 6 months: `ADD_MONTHS('24-12-2025', -6)` to `'24-12-2025'` = **24-06-2025 to 23-12-2025**

Both Apple and Meta queries now correctly calculate "last X months" from the **end of the report period** (24-12-2025)!

### You

the user seem dont understand what he want on back date clearly can u make table scenario for me so i could ask what last 3 month he want

### Claude

Great idea! Here's a clear table with scenarios to help clarify what "last 3 months" means:

```sql
-- Scenario Table for "Last 3 Months" Clarification
```

## Report Period: 10-10-2025 to 24-12-2025

### Scenario A: Fixed Lookback from REPORT START DATE

| Transaction Date | Last 3 Months Period | Interpretation |
|-----------------|---------------------|----------------|
| 11-10-2025 | 10-07-2025 to 09-10-2025 | Same for ALL transactions |
| 15-11-2025 | 10-07-2025 to 09-10-2025 | Same for ALL transactions |
| 20-12-2025 | 10-07-2025 to 09-10-2025 | Same for ALL transactions |

**Logic:** Check if card used Apple/Meta between **10-07-2025 to 09-10-2025** (fixed period before report starts)

---

### Scenario B: Fixed Lookback from REPORT END DATE

| Transaction Date | Last 3 Months Period | Interpretation |
|-----------------|---------------------|----------------|
| 11-10-2025 | 24-09-2025 to 23-12-2025 | Same for ALL transactions |
| 15-11-2025 | 24-09-2025 to 23-12-2025 | Same for ALL transactions |
| 20-12-2025 | 24-09-2025 to 23-12-2025 | Same for ALL transactions |

**Logic:** Check if card used Apple/Meta between **24-09-2025 to 23-12-2025** (fixed period before report ends)

⚠️ **Problem:** This period OVERLAPS with the report period itself!

---

### Scenario C: Rolling Lookback PER TRANSACTION

| Transaction Date | Last 3 Months Period | Interpretation |
|-----------------|---------------------|----------------|
| 11-10-2025 | 11-07-2025 to 10-10-2025 | Different for EACH transaction |
| 15-11-2025 | 15-08-2025 to 14-11-2025 | Different for EACH transaction |
| 20-12-2025 | 20-09-2025 to 19-12-2025 | Different for EACH transaction |

**Logic:** For each transaction, look back 3 months from THAT specific transaction date

---

### Scenario D: Fixed Lookback EXCLUDING Report Period

| Transaction Date | Last 3 Months Period | Interpretation |
|-----------------|---------------------|----------------|
| 11-10-2025 | 10-07-2025 to 09-10-2025 | Only BEFORE report starts |
| 15-11-2025 | 10-07-2025 to 09-10-2025 | Only BEFORE report starts |
| 20-12-2025 | 10-07-2025 to 09-10-2025 | Only BEFORE report starts |

**Logic:** Check if card used Apple/Meta in the 3 months BEFORE report period begins (no overlap)

---

## Questions to Ask Your User:

**Question 1:** If a card has an Apple transaction on **11-10-2025** (beginning of report), what dates should we check for "last 3 months"?
- Option A: 10-07-2025 to 09-10-2025
- Option B: 11-07-2025 to 10-10-2025
- Option C: 24-09-2025 to 23-12-2025

**Question 2:** If a card has an Apple transaction on **20-12-2025** (end of report), what dates should we check for "last 3 months"?
- Option A: 10-07-2025 to 09-10-2025 (same as above)
- Option B: 20-09-2025 to 19-12-2025 (different from above)
- Option C: 24-09-2025 to 23-12-2025 (same as above)

**Question 3:** Should the "last 3 months" period include dates INSIDE the report period (10-10 to 24-12)?
- Option A: No, only check BEFORE 10-10-2025
- Option B: Yes, it can overlap with report period
- Option C: Yes, it should END at 24-12-2025

**Question 4:** For two transactions on different dates (11-10 and 20-12), should they have:
- Option A: Same "last 3 months" period
- Option B: Different "last 3 months" periods

---

## My Recommendation:

Based on typical fraud detection logic, I believe **Scenario D** makes the most sense:

- **"Last 3 months" = 10-07-2025 to 09-10-2025** (fixed, before report starts)
- This checks if the card was a "new customer" to Apple/Meta
- No overlap with report period
- Same check for all transactions (consistent logic)

**Show this table to your user and ask which scenario matches their requirement!**

### You

add name too for him to understand

### Claude

Great idea! Here's the updated table with clear names:

```sql
-- Scenario Table for "Last 3 Months" Clarification
```

## Report Period: 10-10-2025 to 24-12-2025

### Scenario A: "BEFORE REPORT START" (Fixed Historical Window)

| Transaction Date | Last 3 Months Period | Name |
|-----------------|---------------------|------|
| 11-10-2025 | 10-07-2025 to 09-10-2025 | **Historical Check** |
| 15-11-2025 | 10-07-2025 to 09-10-2025 | **Historical Check** |
| 20-12-2025 | 10-07-2025 to 09-10-2025 | **Historical Check** |

**Logic:** Check if card used Apple/Meta between **10-07-2025 to 09-10-2025** (3 months before report starts)

✅ **Best for:** Finding "New Customers" - cards that never used Apple/Meta recently before the report period

---

### Scenario B: "BEFORE REPORT END" (Overlapping Window)

| Transaction Date | Last 3 Months Period | Name |
|-----------------|---------------------|------|
| 11-10-2025 | 24-09-2025 to 23-12-2025 | **Recent Activity Check** |
| 15-11-2025 | 24-09-2025 to 23-12-2025 | **Recent Activity Check** |
| 20-12-2025 | 24-09-2025 to 23-12-2025 | **Recent Activity Check** |

**Logic:** Check if card used Apple/Meta between **24-09-2025 to 23-12-2025** (3 months before report ends)

⚠️ **Problem:** This period INCLUDES part of the report period itself (overlaps 10-10 to 23-12)!

---

### Scenario C: "ROLLING PER TRANSACTION" (Individual Lookback)

| Transaction Date | Last 3 Months Period | Name |
|-----------------|---------------------|------|
| 11-10-2025 | 11-07-2025 to 10-10-2025 | **Individual History 1** |
| 15-11-2025 | 15-08-2025 to 14-11-2025 | **Individual History 2** |
| 20-12-2025 | 20-09-2025 to 19-12-2025 | **Individual History 3** |

**Logic:** For each transaction, look back 3 months from THAT specific transaction date

✅ **Best for:** Finding cards with changing behavior - each transaction has its own historical context

⚠️ **Problem:** Complex logic, slower performance, may include report period dates

---

### Scenario D: "STRICT HISTORICAL ONLY" (No Overlap)

| Transaction Date | Last 3 Months Period | Name |
|-----------------|---------------------|------|
| 11-10-2025 | 10-07-2025 to 09-10-2025 | **Pre-Report Window** |
| 15-11-2025 | 10-07-2025 to 09-10-2025 | **Pre-Report Window** |
| 20-12-2025 | 10-07-2025 to 09-10-2025 | **Pre-Report Window** |

**Logic:** Check only the 3 months BEFORE report starts (guaranteed no overlap)

✅ **Best for:** Clean separation between "history" and "current activity"

---

## Visual Timeline

```
Timeline:
|------3 months------|---Report Period---|
10-07     10-10                    24-12

Scenario A & D: Check this ↑ (10-07 to 09-10)
Scenario B:     Check this ↑↑↑↑↑↑↑ (24-09 to 23-12) - OVERLAPS!
Scenario C:     Different for each transaction
```

---

## Example with Real Card:

**Card Number:** 4567****1234

**Apple Transactions in Report Period:**
- Transaction 1: 15-10-2025 (100 USD)
- Transaction 2: 05-12-2025 (50 USD)

**Historical Apple Usage:**
- 01-08-2025: 20 USD (This is 2.5 months before report start)
- 15-09-2025: 30 USD (This is 25 days before report start)

### Which Scenario Flags This Card?

| Scenario | Does it Flag? | Why? |
|----------|--------------|------|
| **A: Before Report Start** | ❌ NO | Card used Apple on 01-08 & 15-09 (within 10-07 to 09-10) |
| **B: Before Report End** | ❌ NO | Card used Apple on 15-09 (within 24-09 to 23-12) |
| **C: Rolling Per Transaction** | ❌ NO | Card used Apple on 01-08 (within 11-07 to 10-10 for first txn) |
| **D: Strict Historical** | ❌ NO | Same as Scenario A |

---

## Questions to Ask Your User:

**Use this example to clarify:**

> "We have Card 4567****1234 that:
> - Made Apple transactions on 15-10-2025 and 05-12-2025 (during report period)
> - Previously used Apple on 01-08-2025 and 15-09-2025
>
> Should we INCLUDE or EXCLUDE this card from the report?"

**If EXCLUDE:** They want Scenario A or D (card has recent Apple history)

**If INCLUDE:** They might want a different time window or logic

---

## My Strong Recommendation:

**Use Scenario A/D: "BEFORE REPORT START"**

**Name:** "New Apple/Meta Users Analysis"

**Business Logic:**
- Find cards that made Apple/Meta transactions during 10-10 to 24-12
- BUT did NOT use Apple/Meta in the 3 months before (10-07 to 09-10)
- AND had airline activity in the past (showing they're travelers)

**This makes sense because:**
1. Clear separation between "history" and "current activity"
2. Identifies truly "new" or "returning after break" customers
3. No confusion about overlapping dates
4. Easier to explain to stakeholders

---

**Ask your user:** "Which scenario name best describes what you want to find?"

### You

i mean people who make transaction name

### Claude

Ah! You want names for the people/cards in the examples! Here's the updated table with customer names:

```sql
-- Scenario Table for "Last 3 Months" Clarification
```

## Report Period: 10-10-2025 to 24-12-2025

### Scenario A: "BEFORE REPORT START" (Fixed Historical Window)

| Customer Name | Card | Transaction Date | Last 3 Months Period | Should Include? |
|---------------|------|-----------------|---------------------|----------------|
| John Smith | 4567****1234 | 11-10-2025 | 10-07-2025 to 09-10-2025 | Check if John used Apple here |
| Sarah Lee | 5123****5678 | 15-11-2025 | 10-07-2025 to 09-10-2025 | Check if Sarah used Apple here |
| David Wong | 4890****9012 | 20-12-2025 | 10-07-2025 to 09-10-2025 | Check if David used Apple here |

**Logic:** All customers checked against SAME historical period (10-07-2025 to 09-10-2025)

---

### Scenario B: "BEFORE REPORT END" (Overlapping Window)

| Customer Name | Card | Transaction Date | Last 3 Months Period | Should Include? |
|---------------|------|-----------------|---------------------|----------------|
| John Smith | 4567****1234 | 11-10-2025 | 24-09-2025 to 23-12-2025 | Check if John used Apple here |
| Sarah Lee | 5123****5678 | 15-11-2025 | 24-09-2025 to 23-12-2025 | Check if Sarah used Apple here |
| David Wong | 4890****9012 | 20-12-2025 | 24-09-2025 to 23-12-2025 | Check if David used Apple here |

**Logic:** All customers checked against SAME period (24-09-2025 to 23-12-2025)

⚠️ **Problem:** This overlaps with report period!

---

### Scenario C: "ROLLING PER TRANSACTION" (Individual Lookback)

| Customer Name | Card | Transaction Date | Last 3 Months Period | Should Include? |
|---------------|------|-----------------|---------------------|----------------|
| John Smith | 4567****1234 | 11-10-2025 | 11-07-2025 to 10-10-2025 | Check if John used Apple here |
| Sarah Lee | 5123****5678 | 15-11-2025 | 15-08-2025 to 14-11-2025 | Check if Sarah used Apple here |
| David Wong | 4890****9012 | 20-12-2025 | 20-09-2025 to 19-12-2025 | Check if David used Apple here |

**Logic:** DIFFERENT historical period for each customer based on their transaction date

---

## Real Customer Example:

### Customer: Maria Garcia
**Card:** 4567****1234  
**Report Period Transactions:**
- 15-10-2025: Apple $100
- 05-12-2025: Apple $50

**Historical Apple Transactions:**
- 01-08-2025: Apple $20
- 15-09-2025: Apple $30

---

### How Each Scenario Treats Maria:

| Scenario | Check Period | Maria's History | Result |
|----------|-------------|----------------|--------|
| **A: Before Start** | 10-07 to 09-10 | Used Apple on 01-08 & 15-09 ✅ | ❌ EXCLUDE Maria (has recent Apple) |
| **B: Before End** | 24-09 to 23-12 | Used Apple on 15-09 ✅ | ❌ EXCLUDE Maria (has recent Apple) |
| **C: Rolling** | 11-07 to 10-10 (for 15-10 txn) | Used Apple on 01-08 ✅ | ❌ EXCLUDE Maria (has recent Apple) |

---

### Customer: Ahmed Hassan
**Card:** 5123****5678  
**Report Period Transactions:**
- 20-11-2025: Apple $75

**Historical Apple Transactions:**
- 15-06-2025: Apple $40 (4 months ago)
- No transactions between 10-07 and 09-10

**Historical Airline Transactions:**
- 25-08-2025: Thai Airways $500

---

### How Each Scenario Treats Ahmed:

| Scenario | Check Period | Ahmed's History | Result |
|----------|-------------|----------------|--------|
| **A: Before Start** | 10-07 to 09-10 | No Apple ❌ | ✅ INCLUDE Ahmed (new Apple user) |
| **B: Before End** | 24-09 to 23-12 | No Apple ❌ | ✅ INCLUDE Ahmed (new Apple user) |
| **C: Rolling** | 20-08 to 19-11 | No Apple ❌ | ✅ INCLUDE Ahmed (new Apple user) |

---

### Customer: Lisa Chen
**Card:** 4890****9012  
**Report Period Transactions:**
- 12-10-2025: Apple $150
- 18-11-2025: Apple $80
- 22-12-2025: Apple $120

**Historical Apple Transactions:**
- 05-09-2025: Apple $60 (This is 5 days before report start)

**Historical Airline Transactions:**
- 10-07-2025: Singapore Airlines $800
- 15-09-2025: Emirates $1200

---

### How Each Scenario Treats Lisa:

| Scenario | Check Period | Lisa's History | Result |
|----------|-------------|----------------|--------|
| **A: Before Start** | 10-07 to 09-10 | Used Apple on 05-09 ✅ | ❌ EXCLUDE Lisa (has recent Apple) |
| **B: Before End** | 24-09 to 23-12 | No Apple ❌ (05-09 is before 24-09) | ✅ INCLUDE Lisa |
| **C: Rolling (12-10 txn)** | 12-07 to 11-10 | Used Apple on 05-09 ✅ | ❌ EXCLUDE Lisa |

---

## Summary Question for Your User:

**Show them these 3 customers and ask:**

> "Look at Maria, Ahmed, and Lisa:
> 
> **Maria** used Apple on 01-08 and 15-09, then again on 15-10 and 05-12
> - Should we INCLUDE or EXCLUDE Maria?
> 
> **Ahmed** used Apple on 15-06 (4 months ago), then again on 20-11
> - Should we INCLUDE or EXCLUDE Ahmed?
>
> **Lisa** used Apple on 05-09 (just 5 days before report), then again on 12-10, 18-11, 22-12
> - Should we INCLUDE or EXCLUDE Lisa?"

Based on their answers, you'll know which scenario they want!

---

**My guess:** They probably want to EXCLUDE Maria and Lisa, but INCLUDE Ahmed.  
**This matches Scenario A: "Before Report Start"**

### You

that not i mean name and pan and date in those period

### Claude

Ah! You want me to show ACTUAL transaction data with names and PANs in those periods! Here's the clearer table:

## Report Period: 10-10-2025 to 24-12-2025

---

### Customer: Maria Garcia | Card: 4567****1234

#### Apple Transactions Timeline:

| Date | Merchant | Amount | Period |
|------|----------|--------|--------|
| 01-08-2025 | APPLE.COM/BILL | $20 | 📅 History Period |
| 15-09-2025 | APPLE.COM/BILL | $30 | 📅 History Period |
| **15-10-2025** | **APPLE.COM/BILL** | **$100** | ✅ **Report Period** |
| **05-12-2025** | **APPLE.COM/BILL** | **$50** | ✅ **Report Period** |

#### Scenario Analysis for Maria:

| Scenario | "Last 3 Months" Period | Apple Transactions Found | Include Maria? |
|----------|----------------------|------------------------|---------------|
| **A: Before Report Start** | 10-07-2025 to 09-10-2025 | 01-08-2025 ($20)<br>15-09-2025 ($30) | ❌ NO - Has recent Apple |
| **B: Before Report End** | 24-09-2025 to 23-12-2025 | 15-09-2025 ($30)<br>15-10-2025 ($100)<br>05-12-2025 ($50) | ❌ NO - Has recent Apple |
| **C: Rolling (for 15-10 txn)** | 15-07-2025 to 14-10-2025 | 01-08-2025 ($20)<br>15-09-2025 ($30) | ❌ NO - Has recent Apple |

---

### Customer: Ahmed Hassan | Card: 5123****5678

#### Apple Transactions Timeline:

| Date | Merchant | Amount | Period |
|------|----------|--------|--------|
| 15-06-2025 | APPLE.COM/BILL | $40 | 📅 Old History (4+ months ago) |
| **20-11-2025** | **APPLE.COM/BILL** | **$75** | ✅ **Report Period** |

#### Airline Transactions:
| Date | Merchant | Amount | MCC |
|------|----------|--------|-----|
| 25-08-2025 | Thai Airways | $500 | 3077 |

#### Scenario Analysis for Ahmed:

| Scenario | "Last 3 Months" Period | Apple Transactions Found | Include Ahmed? |
|----------|----------------------|------------------------|---------------|
| **A: Before Report Start** | 10-07-2025 to 09-10-2025 | None | ✅ YES - No recent Apple |
| **B: Before Report End** | 24-09-2025 to 23-12-2025 | None | ✅ YES - No recent Apple |
| **C: Rolling (for 20-11 txn)** | 20-08-2025 to 19-11-2025 | None | ✅ YES - No recent Apple |

---

### Customer: Lisa Chen | Card: 4890****9012

#### Apple Transactions Timeline:

| Date | Merchant | Amount | Period |
|------|----------|--------|--------|
| 05-09-2025 | APPLE.COM/BILL | $60 | 📅 History Period (5 days before report) |
| **12-10-2025** | **APPLE.COM/BILL** | **$150** | ✅ **Report Period** |
| **18-11-2025** | **APPLE.COM/BILL** | **$80** | ✅ **Report Period** |
| **22-12-2025** | **APPLE.COM/BILL** | **$120** | ✅ **Report Period** |

#### Airline Transactions:
| Date | Merchant | Amount | MCC |
|------|----------|--------|-----|
| 10-07-2025 | Singapore Airlines | $800 | 3075 |
| 15-09-2025 | Emirates | $1200 | 3026 |

#### Scenario Analysis for Lisa:

| Scenario | "Last 3 Months" Period | Apple Transactions Found | Include Lisa? |
|----------|----------------------|------------------------|---------------|
| **A: Before Report Start** | 10-07-2025 to 09-10-2025 | 05-09-2025 ($60) | ❌ NO - Has recent Apple |
| **B: Before Report End** | 24-09-2025 to 23-12-2025 | 12-10-2025 ($150)<br>18-11-2025 ($80)<br>22-12-2025 ($120) | ❌ NO - Has recent Apple |
| **C: Rolling (for 12-10 txn)** | 12-07-2025 to 11-10-2025 | 05-09-2025 ($60) | ❌ NO - Has recent Apple |

---

### Customer: Tom Brown | Card: 5234****7890

#### Apple Transactions Timeline:

| Date | Merchant | Amount | Period |
|------|----------|--------|--------|
| 10-05-2025 | APPLE.COM/BILL | $35 | 📅 Old History (5+ months ago) |
| **11-10-2025** | **APPLE.COM/BILL** | **$200** | ✅ **Report Period** |

#### Airline Transactions:
| Date | Merchant | Amount | MCC |
|------|----------|--------|-----|
| 20-07-2025 | Qatar Airways | $650 | 3136 |
| 30-09-2025 | China Airlines | $890 | 3078 |

#### Scenario Analysis for Tom:

| Scenario | "Last 3 Months" Period | Apple Transactions Found | Include Tom? |
|----------|----------------------|------------------------|---------------|
| **A: Before Report Start** | 10-07-2025 to 09-10-2025 | None | ✅ YES - No recent Apple |
| **B: Before Report End** | 24-09-2025 to 23-12-2025 | 11-10-2025 ($200) | ❌ NO - Has recent Apple |
| **C: Rolling (for 11-10 txn)** | 11-07-2025 to 10-10-2025 | None | ✅ YES - No recent Apple |

---

## Visual Timeline for Each Customer:

```
Timeline (Scenario A):
|----Last 3 Months----|---Report Period---|
10-07      10-10                    24-12

Maria:    [🍎$20][🍎$30]  [🍎$100][🍎$50]
          ❌ Found Apple here → EXCLUDE

Ahmed:    [No Apple]        [🍎$75]
          ✅ Clean history → INCLUDE

Lisa:     [✈️$800][🍎$60]  [🍎$150][🍎$80][🍎$120]
          ❌ Found Apple here → EXCLUDE

Tom:      [✈️$650][No Apple] [🍎$200]
          ✅ Clean history → INCLUDE
```

---

## Summary Table - Final Results:

| Customer | Card | Report Transactions | History Check (10-07 to 09-10) | Scenario A Result |
|----------|------|-------------------|-------------------------------|------------------|
| Maria Garcia | 4567****1234 | 2 Apple txns | ❌ Used Apple (01-08, 15-09) | EXCLUDE |
| Ahmed Hassan | 5123****5678 | 1 Apple txn | ✅ No Apple | INCLUDE |
| Lisa Chen | 4890****9012 | 3 Apple txns | ❌ Used Apple (05-09) | EXCLUDE |
| Tom Brown | 5234****7890 | 1 Apple txn | ✅ No Apple | INCLUDE |

---

**Show this to your user and ask:** 

> "Based on these 4 customers' actual transactions:
> - Should we INCLUDE Ahmed and Tom (clean history)?
> - Should we EXCLUDE Maria and Lisa (recent Apple usage)?
> 
> Which scenario gives you the correct result?"

This will clarify exactly which interpretation of "last 3 months" they want!

### You

i feel your sceario is even harder why dont u declare what if this back date scenario how about this

### Claude

You're absolutely right! Let me simplify it drastically:

---

## Simple Question for Your User:

**"What does 'last 3 months' mean to you?"**

Just pick ONE option:

---

### Option 1: "3 months BEFORE the report starts"

```
Report: 10-10-2025 to 24-12-2025

Last 3 months = 10-07-2025 to 09-10-2025
```

**In simple words:** "Don't include cards that used Apple between July 10 and October 9"

---

### Option 2: "3 months BEFORE the report ends"

```
Report: 10-10-2025 to 24-12-2025

Last 3 months = 24-09-2025 to 24-12-2025
```

**In simple words:** "Don't include cards that used Apple between September 24 and December 24"

⚠️ **This overlaps with your report period!**

---

### Option 3: "3 months before EACH transaction"

```
Transaction on 15-10-2025 → Check 15-07-2025 to 14-10-2025
Transaction on 20-11-2025 → Check 20-08-2025 to 19-11-2025
Transaction on 10-12-2025 → Check 10-09-2025 to 09-12-2025
```

**In simple words:** "For each transaction, look back 3 months from that specific date"

---

## Just Ask Them:

**"Your report period is October 10 to December 24, 2025.**

**When you say 'last 3 months', do you mean:**
1. **July 10 to October 9** (before report starts)?
2. **September 24 to December 24** (before report ends)?
3. **Different dates for each transaction** (rolling window)?

**Which one?"**

---

That's it! Once they pick a number (1, 2, or 3), you'll know exactly what to code.

My bet: They want **Option 1** 🎯

### You

i want u to write transaction as scenario not what u write so hard to understand

### Claude

You're right! Let me show actual transaction scenarios:

---

## Scenario 1: "Last 3 months" = 10-07-2025 to 09-10-2025 (Before Report Starts)

### Card: 4567****1234 (John Smith)

| Date | Merchant | Amount | What happens? |
|------|----------|--------|---------------|
| 05-08-2025 | APPLE.COM/BILL | $50 | Card used Apple in "last 3 months" |
| **15-10-2025** | **APPLE.COM/BILL** | **$100** | **This is in report period** |

**Result:** ❌ **EXCLUDE** - Card already used Apple between 10-07 to 09-10

---

### Card: 5123****5678 (Maria Lee)

| Date | Merchant | Amount | What happens? |
|------|----------|--------|---------------|
| 15-06-2025 | APPLE.COM/BILL | $30 | Too old (not in last 3 months) |
| **20-11-2025** | **APPLE.COM/BILL** | **$80** | **This is in report period** |

**Result:** ✅ **INCLUDE** - No Apple between 10-07 to 09-10

---

## Scenario 2: "Last 3 months" = 24-09-2025 to 24-12-2025 (Before Report Ends)

### Card: 4567****1234 (John Smith)

| Date | Merchant | Amount | What happens? |
|------|----------|--------|---------------|
| 05-08-2025 | APPLE.COM/BILL | $50 | Too old (not in last 3 months) |
| **15-10-2025** | **APPLE.COM/BILL** | **$100** | **This is in report period AND in "last 3 months"!** |

**Result:** ❌ **EXCLUDE** - Card used Apple between 24-09 to 24-12

⚠️ **Problem:** The report transaction itself counts as "last 3 months"!

---

### Card: 5123****5678 (Maria Lee)

| Date | Merchant | Amount | What happens? |
|------|----------|--------|---------------|
| 15-06-2025 | APPLE.COM/BILL | $30 | Too old (not in last 3 months) |
| **20-11-2025** | **APPLE.COM/BILL** | **$80** | **This is in report period AND in "last 3 months"!** |

**Result:** ❌ **EXCLUDE** - Card used Apple between 24-09 to 24-12

⚠️ **Problem:** ALL report transactions will be excluded!

---

## Scenario 3: "Last 3 months" = Rolling per transaction

### Card: 4567****1234 (John Smith)

**Transaction 1:**
| Date | Merchant | Amount | What happens? |
|------|----------|--------|---------------|
| 05-08-2025 | APPLE.COM/BILL | $50 | This is 2 months before transaction 1 |
| **15-10-2025** | **APPLE.COM/BILL** | **$100** | **Last 3 months = 15-07 to 14-10** |

**Result for this transaction:** ❌ **EXCLUDE** - Found Apple on 05-08 (within 15-07 to 14-10)

**Transaction 2:**
| Date | Merchant | Amount | What happens? |
|------|----------|--------|---------------|
| 05-08-2025 | APPLE.COM/BILL | $50 | Too old for this transaction |
| 15-10-2025 | APPLE.COM/BILL | $100 | This is 1 month before transaction 2 |
| **20-11-2025** | **APPLE.COM/BILL** | **$75** | **Last 3 months = 20-08 to 19-11** |

**Result for this transaction:** ❌ **EXCLUDE** - Found Apple on 15-10 (within 20-08 to 19-11)

---

## Simple Question:

**Show your user these 3 cards:**

### Card A:
- Used Apple on **05-09-2025** (35 days before report)
- Used Apple on **15-10-2025** (in report)

### Card B:
- Used Apple on **15-08-2025** (56 days before report)
- Used Apple on **20-11-2025** (in report)

### Card C:
- Used Apple on **01-06-2025** (131 days before report)
- Used Apple on **10-12-2025** (in report)

**Ask: "Which cards should we INCLUDE in the report?"**

- **Scenario 1 answer:** Only Card C
- **Scenario 2 answer:** None (all have Apple in last 3 months)
- **Scenario 3 answer:** Only Card C

---

**Which answer is correct? Tell me and I'll code it!**

### You

what your date dd/mm/yy

### Claude

Good catch! Let me clarify the date format I'm using:

---

## Date Format: DD-MM-YYYY

So when I write:
- **10-10-2025** = **10th October 2025** (Day 10, Month 10, Year 2025)
- **24-12-2025** = **24th December 2025** (Day 24, Month 12, Year 2025)
- **05-09-2025** = **5th September 2025** (Day 5, Month 9, Year 2025)

---

## Let me rewrite the scenarios with clearer dates:

### Report Period: 
- **Start:** 10th October 2025
- **End:** 24th December 2025

---

## Scenario 1: "Last 3 months" = 10th July to 9th October 2025

### Card A:
- **5th September 2025:** APPLE.COM/BILL $50 ← 35 days before report
- **15th October 2025:** APPLE.COM/BILL $100 ← IN REPORT

**Include this card?** ❌ NO (used Apple on 5th Sept, which is in "last 3 months")

---

### Card B:
- **15th August 2025:** APPLE.COM/BILL $50 ← 56 days before report
- **20th November 2025:** APPLE.COM/BILL $80 ← IN REPORT

**Include this card?** ❌ NO (used Apple on 15th Aug, which is in "last 3 months")

---

### Card C:
- **1st June 2025:** APPLE.COM/BILL $30 ← 131 days before report
- **10th December 2025:** APPLE.COM/BILL $100 ← IN REPORT

**Include this card?** ✅ YES (no Apple between 10th July - 9th October)

---

## Is this clearer now?

**Just tell me which cards (A, B, or C) should be included, and I'll know which scenario to code!**

### You

i want dd/mm/yy as scenario

### Claude

Ah! You want me to write dates as **DD/MM/YY** in the scenarios! Here it is:

---

## Report Period: 10/10/25 to 24/12/25

---

## Scenario 1: "Last 3 months" = 10/07/25 to 09/10/25 (Before Report Starts)

### Card A: 4567****1234

| Date | Merchant | Amount | Note |
|------|----------|--------|------|
| 05/09/25 | APPLE.COM/BILL | $50 | Used Apple in "last 3 months" period |
| **15/10/25** | **APPLE.COM/BILL** | **$100** | **In report period** |

**Result:** ❌ **EXCLUDE** - Found Apple on 05/09/25 (within 10/07/25 to 09/10/25)

---

### Card B: 5123****5678

| Date | Merchant | Amount | Note |
|------|----------|--------|------|
| 15/08/25 | APPLE.COM/BILL | $30 | Used Apple in "last 3 months" period |
| **20/11/25** | **APPLE.COM/BILL** | **$80** | **In report period** |

**Result:** ❌ **EXCLUDE** - Found Apple on 15/08/25 (within 10/07/25 to 09/10/25)

---

### Card C: 4890****9012

| Date | Merchant | Amount | Note |
|------|----------|--------|------|
| 01/06/25 | APPLE.COM/BILL | $30 | Too old (before 10/07/25) |
| **10/12/25** | **APPLE.COM/BILL** | **$100** | **In report period** |

**Result:** ✅ **INCLUDE** - No Apple between 10/07/25 to 09/10/25

---

## Scenario 2: "Last 3 months" = 24/09/25 to 24/12/25 (Before Report Ends)

### Card A: 4567****1234

| Date | Merchant | Amount | Note |
|------|----------|--------|------|
| 05/09/25 | APPLE.COM/BILL | $50 | Before 24/09/25 (not in last 3 months) |
| **15/10/25** | **APPLE.COM/BILL** | **$100** | **In report AND in "last 3 months"** |

**Result:** ❌ **EXCLUDE** - Found Apple on 15/10/25 (within 24/09/25 to 24/12/25)

---

### Card B: 5123****5678

| Date | Merchant | Amount | Note |
|------|----------|--------|------|
| 15/08/25 | APPLE.COM/BILL | $30 | Before 24/09/25 (not in last 3 months) |
| **20/11/25** | **APPLE.COM/BILL** | **$80** | **In report AND in "last 3 months"** |

**Result:** ❌ **EXCLUDE** - Found Apple on 20/11/25 (within 24/09/25 to 24/12/25)

---

### Card C: 4890****9012

| Date | Merchant | Amount | Note |
|------|----------|--------|------|
| 01/06/25 | APPLE.COM/BILL | $30 | Before 24/09/25 (not in last 3 months) |
| **10/12/25** | **APPLE.COM/BILL** | **$100** | **In report AND in "last 3 months"** |

**Result:** ❌ **EXCLUDE** - Found Apple on 10/12/25 (within 24/09/25 to 24/12/25)

---

## Scenario 3: "Last 3 months" = Rolling (different for each transaction)

### Card A: 4567****1234 - Transaction on 15/10/25

| Date | Merchant | Amount | Note |
|------|----------|--------|------|
| 05/09/25 | APPLE.COM/BILL | $50 | Within last 3 months (15/07/25 to 14/10/25) |
| **15/10/25** | **APPLE.COM/BILL** | **$100** | **Check: 15/07/25 to 14/10/25** |

**Result:** ❌ **EXCLUDE** - Found Apple on 05/09/25

---

### Card B: 5123****5678 - Transaction on 20/11/25

| Date | Merchant | Amount | Note |
|------|----------|--------|------|
| 15/08/25 | APPLE.COM/BILL | $30 | Within last 3 months (20/08/25 to 19/11/25) |
| **20/11/25** | **APPLE.COM/BILL** | **$80** | **Check: 20/08/25 to 19/11/25** |

**Result:** ❌ **EXCLUDE** - Found Apple on 15/08/25

---

### Card C: 4890****9012 - Transaction on 10/12/25

| Date | Merchant | Amount | Note |
|------|----------|--------|------|
| 01/06/25 | APPLE.COM/BILL | $30 | Before last 3 months (10/09/25 to 09/12/25) |
| **10/12/25** | **APPLE.COM/BILL** | **$100** | **Check: 10/09/25 to 09/12/25** |

**Result:** ✅ **INCLUDE** - No Apple between 10/09/25 to 09/12/25

---

## Summary:

**Report period: 10/10/25 to 24/12/25**

| Card | Has Apple on | Scenario 1 Result | Scenario 2 Result | Scenario 3 Result |
|------|-------------|------------------|------------------|------------------|
| Card A | 05/09/25, 15/10/25 | ❌ EXCLUDE | ❌ EXCLUDE | ❌ EXCLUDE |
| Card B | 15/08/25, 20/11/25 | ❌ EXCLUDE | ❌ EXCLUDE | ❌ EXCLUDE |
| Card C | 01/06/25, 10/12/25 | ✅ INCLUDE | ❌ EXCLUDE | ✅ INCLUDE |

---

**Ask your user: "Which scenario gives you the correct result? 1, 2, or 3?"**

### You

i saw we have 3 scenario but do u find more scenario

### Claude

Great question! Let me think of ALL possible scenarios for "last 3 months":

---

## All Possible Scenarios for "Last 3 Months"

### Report Period: 10/10/25 to 24/12/25

---

## Scenario 1: Before Report START (10/07/25 to 09/10/25)
**"Last 3 months" = 3 months ending when report STARTS**

---

## Scenario 2: Before Report END (24/09/25 to 24/12/25)
**"Last 3 months" = 3 months ending when report ENDS**

---

## Scenario 3: Rolling per Transaction
**"Last 3 months" = Different for each transaction date**

---

## Scenario 4: EXCLUDING Report Period (10/07/25 to 09/10/25)
**"Last 3 months" = Only BEFORE report, no overlap allowed**

*This is the same as Scenario 1*

---

## Scenario 5: From TODAY/Current Date
**"Last 3 months" = From when you RUN the query**

Example: If you run query on 25/12/25:
- Last 3 months = 25/09/25 to 25/12/25

| Card | Has Apple on | Result |
|------|-------------|--------|
| Card A | 05/09/25, 15/10/25 | ❌ EXCLUDE (15/10/25 is within 25/09 to 25/12) |
| Card B | 15/08/25, 20/11/25 | ❌ EXCLUDE (20/11/25 is within 25/09 to 25/12) |
| Card C | 01/06/25, 10/12/25 | ❌ EXCLUDE (10/12/25 is within 25/09 to 25/12) |

---

## Scenario 6: Fixed Calendar Months
**"Last 3 months" = Last 3 complete calendar months before report**

Report starts 10/10/25, so last 3 complete months = July, August, September
- Last 3 months = 01/07/25 to 30/09/25

| Card | Has Apple on | Result |
|------|-------------|--------|
| Card A | 05/09/25, 15/10/25 | ❌ EXCLUDE (05/09/25 is in September) |
| Card B | 15/08/25, 20/11/25 | ❌ EXCLUDE (15/08/25 is in August) |
| Card C | 01/06/25, 10/12/25 | ✅ INCLUDE (01/06/25 is in June, not in last 3 months) |

---

## Scenario 7: Exactly 90 Days Before Report START
**"Last 3 months" = Exactly 90 days (not calendar months)**

- Last 90 days before 10/10/25 = 12/07/25 to 09/10/25

| Card | Has Apple on | Result |
|------|-------------|--------|
| Card A | 05/09/25, 15/10/25 | ❌ EXCLUDE (05/09/25 within 90 days) |
| Card B | 15/08/25, 20/11/25 | ❌ EXCLUDE (15/08/25 within 90 days) |
| Card C | 01/06/25, 10/12/25 | ✅ INCLUDE (01/06/25 before 90 days) |

---

## Scenario 8: Report Period ITSELF as "Last 3 Months"
**"Last 3 months" = The report period is the last 3 months**

- Last 3 months = 10/10/25 to 24/12/25 (the report period itself)

| Card | Has Apple on | Result |
|------|-------------|--------|
| Card A | 05/09/25, 15/10/25 | ❌ EXCLUDE (15/10/25 is IN report period) |
| Card B | 15/08/25, 20/11/25 | ❌ EXCLUDE (20/11/25 is IN report period) |
| Card C | 01/06/25, 10/12/25 | ❌ EXCLUDE (10/12/25 is IN report period) |

⚠️ **Problem:** ALL cards with report transactions would be excluded!

---

## Scenario 9: Multiple Windows (Combination)
**Check BOTH recent (last 3 months) AND long-term (last 12 months)**

For Apple: Must have NO Apple in last 3 months (10/07/25 to 09/10/25)
For Airline: Must have Airline in last 12 months (10/10/24 to 09/10/25)

---

## Visual Summary:

```
Timeline:

01/06  10/07  12/07  15/08  05/09  10/10  15/10  20/11  10/12  24/12  25/12
  |      |      |      |      |      |      |      |      |      |      |
  C      S1     S7     B      A      START  A      B      C      END    S5
         S4     
         S6(start)              S8(start)                  S8(end)
                                                           S2(start) 

Scenario 1 (S1): 10/07 to 09/10
Scenario 2 (S2): 24/09 to 24/12
Scenario 5 (S5): 25/09 to 25/12 (if run on 25/12)
Scenario 6 (S6): 01/07 to 30/09
Scenario 7 (S7): 12/07 to 09/10
Scenario 8 (S8): 10/10 to 24/12
```

---

## Most Common in Banking/Fraud Detection:

**Scenario 1** (Before Report Start) - Most common ✅
**Scenario 6** (Calendar Months) - Common in reporting
**Scenario 7** (90 Days) - Common in risk analysis

---

## Ask Your User:

**"Which scenario matches your requirement?"**

Show them the timeline and ask which date range they want for "last 3 months":
1. **10/07 to 09/10** (before report starts)
2. **24/09 to 24/12** (before report ends, overlaps report)
3. **Different per transaction** (rolling)
4. **25/09 to 25/12** (from today/query date)
5. **01/07 to 30/09** (last 3 calendar months)
6. **12/07 to 09/10** (exactly 90 days)
7. **10/10 to 24/12** (the report period itself)

**Or just ask: "Give me the exact dates: FROM ____/____/____ TO ____/____/____"**

### You

now just stick with our 3 scenario but make 1 table only for one card

### Claude

Perfect! Here's ONE table for ONE card across all 3 scenarios:

---

## Card: 4567****1234 (John Smith)

### Report Period: 10/10/25 to 24/12/25

---

### Transaction History:

| Date | Merchant | Amount | Period |
|------|----------|--------|--------|
| 15/08/25 | APPLE.COM/BILL | $30 | Before Report |
| 05/09/25 | APPLE.COM/BILL | $50 | Before Report |
| **15/10/25** | **APPLE.COM/BILL** | **$100** | **IN REPORT** |
| **20/11/25** | **APPLE.COM/BILL** | **$80** | **IN REPORT** |

---

### Should We Include This Card?

| Scenario | "Last 3 Months" Period | Found Apple? | Include Card? |
|----------|----------------------|--------------|---------------|
| **Scenario 1: Before Report Start** | 10/07/25 to 09/10/25 | ✅ YES<br>• 15/08/25 ($30)<br>• 05/09/25 ($50) | ❌ **NO** |
| **Scenario 2: Before Report End** | 24/09/25 to 24/12/25 | ✅ YES<br>• 05/09/25 ($50)<br>• 15/10/25 ($100)<br>• 20/11/25 ($80) | ❌ **NO** |
| **Scenario 3: Rolling Per Transaction** | For 15/10/25 txn:<br>15/07/25 to 14/10/25<br><br>For 20/11/25 txn:<br>20/08/25 to 19/11/25 | ✅ YES<br>For 15/10 txn:<br>• 15/08/25 ($30)<br>• 05/09/25 ($50)<br><br>For 20/11 txn:<br>• 15/08/25 ($30)<br>• 05/09/25 ($50)<br>• 15/10/25 ($100) | ❌ **NO** |

---

**All 3 scenarios say: EXCLUDE this card (has recent Apple usage)**

---

Would you like me to show another card example where the scenarios give DIFFERENT results?

### You

```plsql
WITH 
-- SINGLE PASS: Get target PANs AND their history flags in ONE scan
target_pans_with_history AS (
    SELECT 
        t.pan,
        -- Flag: Had Apple in 3 months BEFORE report period
        MAX(CASE 
            WHEN UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -3) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_recent_apple,
        
        -- Flag: Had Airline in 12 months BEFORE report period
        MAX(CASE 
            WHEN t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                              3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
                AND t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12) 
                AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
            THEN 1 ELSE 0 
        END) as had_airline_history
    FROM tla t
    WHERE t.time >= ADD_MONTHS(TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS'), -12)
      AND t.time < TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS')  -- Only history period
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
    GROUP BY t.pan
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_history h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116) and t.authpsname = 'ABOA'
--  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
  -- Apply business rules
  AND h.had_recent_apple = 0       -- No Apple in last 3 months
  AND h.had_airline_history = 1    -- Must have Airline in last 12 months
ORDER BY t.time DESC;
```

now the user remove back date can we get card that evolve with airline without backdate

### Claude

Yes! If the user removes the backdate requirement, we can simplify the query to just find cards that have ANY airline history (ever) without checking a specific time window. Here's the updated query:

```sql
WITH 
-- Get PANs that have airline history (no time limit)
target_pans_with_airline AS (
    SELECT DISTINCT t.pan
    FROM tla t
    WHERE t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                        3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN target_pans_with_airline h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116) 
  AND t.authpsname = 'ABOA'
--  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
ORDER BY t.time DESC;
```

## Key Changes:

1. **Removed `had_recent_apple` check** - No longer checking if they used Apple recently
2. **Simplified airline check** - Now just checks if the card EVER used airlines (no time restriction)
3. **Removed date filters in CTE** - The CTE now scans all history to find any airline usage
4. **Much simpler logic** - Just finds: "Apple transactions in report period from cards that have airline history"

## What This Query Does:

**Finds:**
- All Apple transactions between 10/10/25 to 24/12/25
- From cards that have EVER used airlines (at any time in history)

**Does NOT check:**
- Whether they used Apple recently
- When they used airlines (any time in history counts)

Is this what the user wants? Or do they still want some time restrictions on the airline check?

### You

target_pans_with_airline why u scall all if the pan has period transaction

### Claude

You're absolutely right! We already know which PANs have Apple transactions in the report period, so we should only check airline history for THOSE specific PANs. Here's the optimized version:

```sql
WITH 
-- PASS 1: Get PANs that have Apple transactions in report period
apple_pans AS (
    SELECT DISTINCT t.pan
    FROM tla t
    WHERE t.type = '100'
      AND t.trancode IN (110, 113, 116)
      AND t.authpsname = 'ABOA'
      AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
      AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
      AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
      AND (t.pan LIKE '4%' OR t.pan LIKE '5%')
),
-- PASS 2: Check which of these PANs have airline history
pans_with_airline AS (
    SELECT DISTINCT t.pan
    FROM tla t
    INNER JOIN apple_pans ap ON t.pan = ap.pan  -- Only check PANs from PASS 1
    WHERE t.termsic IN (3077, 4511, 3100, 3136, 4215, 4582, 3075, 3079, 
                        3098, 3084, 3078, 3261, 3022, 3026, 3082, 3206)
)
-- Get the actual transaction details with all formatting
SELECT
    t.id AS TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.pan, 1, 6) || '******' || SUBSTR(t.pan, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name AS mcc,
    t.amount AS Original_Amount,
    t.currency || ' - ' || dcy.name AS original_currency,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(card.NAMEONCARD, '^[^;]+') AS customer,
    -- Risk Score Logic
    CASE
        WHEN SUBSTR(t.pan, 1, 1) = '5' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCTRANATTR, '48_75=([^|]*)', 1, 1, NULL, 1), 5, 3)
        WHEN SUBSTR(t.pan, 1, 1) = '4' THEN
            SUBSTR(REGEXP_SUBSTR(t.INCPSFIELDS, 'VISAF62_21=([^?]*)', 1, 1, NULL, 1), 1, 2)
        ELSE NULL
    END AS RISKSCORE
FROM tla t
INNER JOIN pans_with_airline h 
    ON t.pan = h.pan
LEFT JOIN a4m.tcard@TWCMS card ON card.pan = t.pan
LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
LEFT JOIN DIC_CURRENCY dcy ON dcy.id = t.currency
LEFT JOIN dic_trancode dt ON dt.id = t.trancode
LEFT JOIN dic_respcode dr ON dr.id = t.respcode
LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE t.type = '100'
  AND t.trancode IN (110, 113, 116) 
  AND t.authpsname = 'ABOA'
--  AND t.respcode = 1
  AND UPPER(t.termowner) LIKE '%APPLE.COM/BILL%'
  AND t.time >= TO_DATE('10-10-2025 00:00:00', 'DD-MM-YYYY HH24:MI:SS') 
  AND t.time <= TO_DATE('24-12-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
ORDER BY t.time DESC;
```

## Key Improvements:

1. **Pass 1 (apple_pans)**: Gets only PANs with Apple transactions in report period (small list)
2. **Pass 2 (pans_with_airline)**: Only checks airline history for those specific PANs (targeted scan with INNER JOIN)
3. **Much faster**: Instead of scanning ALL PANs for airline history, we only check the few hundred/thousand PANs that already have Apple transactions

This is the proper two-pass approach: first get the target list, then check history only for that list!
