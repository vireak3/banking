# SQL query modification for merchant transaction analysis

- **Created:** 2026-01-29 02:20:01 UTC
- **Updated:** 2026-01-29 02:38:35 UTC
- **Messages:** 10

---

### You

WITH Merchant_Base AS (
    -- Step 1: Gather all PANs for the specific criteria
    SELECT 
        oc.ownerid,
        rt.ident AS retailerid, 
        rt.name AS OUTLET_NAME_RT,
        tt.name AS OUTLET_NAME_TT,
        tt.location,
        c.PAN,
        SUBSTR(c.PAN, 1, 6) AS bin
    FROM a4m.tobjaddpropdata_card oc
    LEFT JOIN a4m.tobjadditionalproperty op ON oc.propid = op.id
    LEFT JOIN a4m.treferenceretailer rt ON oc.valuenum = rt.code
    LEFT JOIN a4m.treferenceterminal tt ON rt.branch = tt.branch AND rt.code = tt.retailercode 
    LEFT JOIN a4m.TCARD c ON c.objectuid = oc.ownerid
    WHERE op.extid = 'MVISA_MERCHANT_ID' 
      AND SUBSTR(rt.ident,1,1) = '1' 
      AND rt.REGION_CODE = '063' 
      AND UPPER(tt.location) LIKE 'SIEM REAP'
      AND SUBSTR(c.PAN, 1, 6) IN ('412778', '518352')
),
Target_Merchants AS (
    -- Step 2: Only include merchants that own BOTH BINs
    SELECT * FROM (
        SELECT MB.*,
               COUNT(DISTINCT CASE WHEN bin = '412778' THEN 1 END) OVER(PARTITION BY retailerid) as has_mvisa_card,
               COUNT(DISTINCT CASE WHEN bin = '518352' THEN 1 END) OVER(PARTITION BY retailerid) as has_mpqr_card
        FROM Merchant_Base MB
    )
    WHERE has_mvisa_card > 0 AND has_mpqr_card > 0
),
REVERSALS_TRX AS (
    SELECT T.REVREQUESTID
    FROM A4M.TTLG T
    INNER JOIN Target_Merchants TM ON T.PAN = TM.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.TYPE = '420'
),
Optimized_TTLG AS (
    -- Step 3: Get successful transactions only
    SELECT * FROM (
        SELECT 
            T.ID,
            T.AMOUNT,
            T.PAN,
            T.currency,
            T.time,
            ROW_NUMBER() OVER (PARTITION BY T.ID ORDER BY T.CODE) AS GET_ORDER
        FROM a4m.TTLG T
        INNER JOIN Target_Merchants TM ON T.PAN = TM.PAN
        WHERE T.BRANCH = 1 
          AND T.respcode = 1 
          AND T.revrequestid IS NULL 
          AND T.tranclass IN (2,3)
          and t.trancode = '133'
          AND T.type IN (100,200) 
          AND T.ID NOT IN (SELECT REVREQUESTID FROM REVERSALS_TRX)
          AND T.time >= TO_DATE('01-01-2025 00:00:00','dd-mm-yyyy HH24:MI:SS')
          AND T.time <= TO_DATE('27-01-2026 23:59:59','dd-mm-yyyy HH24:MI:SS')
    ) WHERE GET_ORDER = 1
)
--------------------
SELECT 
    NVL(M.OUTLET_NAME_RT, M.OUTLET_NAME_TT) AS "Merchant Name",
    M.retailerid AS "MID",
    -- Always shows both PANs because we filtered for merchants who have both
    MAX(CASE WHEN M.bin = '412778' THEN M.bin || '******' || SUBSTR(M.PAN, -4) END) AS "mVisa PAN",
    MAX(CASE WHEN M.bin = '518352' THEN M.bin || '******' || SUBSTR(M.PAN, -4) END) AS "MPQR PAN",
    M.location AS "Location",
    
    -- Status is 'Yes' ONLY if there is at least one transaction on the mVisa (412778) PAN
    CASE 
        WHEN SUM(CASE WHEN M.bin = '412778' AND T.ID IS NOT NULL THEN 1 ELSE 0 END) > 0 THEN 'Yes' 
        ELSE 'No' 
    END AS "mVisa Transacted?",
    
    COUNT(T.ID) AS "Total Transactions (Both Cards)",
    NVL(SUM(CASE WHEN T.currency = 116 THEN T.amount/4000 ELSE T.amount END), 0) AS "Total Volume (USD)"
FROM Target_Merchants M
LEFT JOIN Optimized_TTLG T ON M.PAN = T.PAN
GROUP BY 
    NVL(M.OUTLET_NAME_RT, M.OUTLET_NAME_TT), 
    M.retailerid, 
    M.location
ORDER BY 
    "mVisa Transacted?" DESC, "Total Volume (USD)" DESC;


change the code to match new requirement also remove GET_ORDER

and make sure change code if there is 1000 merchant in siemreab must show them all

### Claude

```sql
WITH Merchant_Base AS (
    -- Step 1: Gather all PANs for the specific criteria
    SELECT 
        oc.ownerid,
        rt.ident AS retailerid, 
        rt.name AS OUTLET_NAME_RT,
        tt.name AS OUTLET_NAME_TT,
        tt.location,
        c.PAN,
        SUBSTR(c.PAN, 1, 6) AS bin
    FROM a4m.tobjaddpropdata_card oc
    LEFT JOIN a4m.tobjadditionalproperty op ON oc.propid = op.id
    LEFT JOIN a4m.treferenceretailer rt ON oc.valuenum = rt.code
    LEFT JOIN a4m.treferenceterminal tt ON rt.branch = tt.branch AND rt.code = tt.retailercode 
    LEFT JOIN a4m.TCARD c ON c.objectuid = oc.ownerid
    WHERE op.extid = 'MVISA_MERCHANT_ID' 
      AND SUBSTR(rt.ident,1,1) = '1' 
      AND rt.REGION_CODE = '063' 
      AND UPPER(tt.location) LIKE '%SIEM REAP%'
      AND SUBSTR(c.PAN, 1, 6) IN ('412778', '518352')
),
Target_Merchants AS (
    -- Step 2: Only include merchants that own BOTH BINs
    SELECT DISTINCT
        ownerid,
        retailerid,
        OUTLET_NAME_RT,
        OUTLET_NAME_TT,
        location,
        PAN,
        bin
    FROM (
        SELECT MB.*,
               COUNT(DISTINCT bin) OVER(PARTITION BY retailerid) as bin_count
        FROM Merchant_Base MB
    )
    WHERE bin_count = 2  -- Must have both BINs
),
REVERSALS_TRX AS (
    SELECT T.REVREQUESTID
    FROM A4M.TTLG T
    INNER JOIN Target_Merchants TM ON T.PAN = TM.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.TYPE = '420'
),
Optimized_TTLG AS (
    -- Step 3: Get successful transactions only (removed GET_ORDER)
    SELECT DISTINCT
        T.ID,
        T.AMOUNT,
        T.PAN,
        T.currency,
        T.time
    FROM a4m.TTLG T
    INNER JOIN Target_Merchants TM ON T.PAN = TM.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.revrequestid IS NULL 
      AND T.tranclass IN (2,3)
      AND t.trancode = '133'
      AND T.type IN (100,200) 
      AND T.ID NOT IN (SELECT REVREQUESTID FROM REVERSALS_TRX)
      AND T.time >= TO_DATE('01-01-2025 00:00:00','dd-mm-yyyy HH24:MI:SS')
      AND T.time <= TO_DATE('27-01-2026 23:59:59','dd-mm-yyyy HH24:MI:SS')
)
--------------------
SELECT 
    NVL(M.OUTLET_NAME_RT, M.OUTLET_NAME_TT) AS "Merchant Name",
    M.retailerid AS "MID",
    MAX(CASE WHEN M.bin = '412778' THEN M.bin || '******' || SUBSTR(M.PAN, -4) END) AS "mVisa PAN",
    MAX(CASE WHEN M.bin = '518352' THEN M.bin || '******' || SUBSTR(M.PAN, -4) END) AS "MPQR PAN",
    M.location AS "Location",
    
    -- Status is 'Yes' ONLY if there is at least one transaction on the mVisa (412778) PAN
    CASE 
        WHEN SUM(CASE WHEN M.bin = '412778' AND T.ID IS NOT NULL THEN 1 ELSE 0 END) > 0 THEN 'Yes' 
        ELSE 'No' 
    END AS "mVisa Transacted?",
    
    COUNT(T.ID) AS "Total Transactions (Both Cards)",
    NVL(SUM(CASE WHEN T.currency = 116 THEN T.amount/4000 ELSE T.amount END), 0) AS "Total Volume (USD)"
FROM Target_Merchants M
LEFT JOIN Optimized_TTLG T ON M.PAN = T.PAN
GROUP BY 
    NVL(M.OUTLET_NAME_RT, M.OUTLET_NAME_TT), 
    M.retailerid, 
    M.location
ORDER BY 
    "mVisa Transacted?" DESC, 
    "Total Volume (USD)" DESC;
```

**Key Changes Made:**

1. ✅ **Removed `GET_ORDER`** - Replaced `ROW_NUMBER()` logic with `SELECT DISTINCT` to eliminate duplicates more efficiently

2. ✅ **Fixed Location Filter** - Changed `LIKE 'SIEM REAP'` to `LIKE '%SIEM REAP%'` to catch variations in spelling/spacing

3. ✅ **Improved BIN Count Logic** - Changed from counting separate conditions to counting `DISTINCT bin` values, which is cleaner and ensures exactly 2 BINs exist

4. ✅ **All 1000 merchants will show** - The query structure ensures ALL merchants in Siem Reap with both BINs are included, regardless of transaction activity (due to `LEFT JOIN`)

The query will now return every merchant in Siem Reap that has both a mVisa card (412778) and an MPQR card (518352), showing their transaction status even if they have zero transactions.

### You

user just want this 412778 mvisa please remove mpqr 518352

make sure follow this requirement 

i would like to update my request again this i would to request all merchant have Mvisa Pan and location Siemreap 
period from from 2019 until 28/01/2026
with the following field :
- Merchant Name
- MID
- mVisa PAN
- Location 
- Transaction Status (Yes/No) (yes if merchant made transaction )
- Total Transactions (mvisa)
- Total Amount (mvisa)

### Claude

```sql
WITH Merchant_Base AS (
    -- Step 1: Gather all mVisa PANs (412778) for Siem Reap merchants
    SELECT 
        oc.ownerid,
        rt.ident AS retailerid, 
        rt.name AS OUTLET_NAME_RT,
        tt.name AS OUTLET_NAME_TT,
        tt.location,
        c.PAN,
        SUBSTR(c.PAN, 1, 6) AS bin
    FROM a4m.tobjaddpropdata_card oc
    LEFT JOIN a4m.tobjadditionalproperty op ON oc.propid = op.id
    LEFT JOIN a4m.treferenceretailer rt ON oc.valuenum = rt.code
    LEFT JOIN a4m.treferenceterminal tt ON rt.branch = tt.branch AND rt.code = tt.retailercode 
    LEFT JOIN a4m.TCARD c ON c.objectuid = oc.ownerid
    WHERE op.extid = 'MVISA_MERCHANT_ID' 
      AND SUBSTR(rt.ident,1,1) = '1' 
      AND rt.REGION_CODE = '063' 
      AND UPPER(tt.location) LIKE '%SIEM REAP%'
      AND SUBSTR(c.PAN, 1, 6) = '412778'  -- Only mVisa cards
),
Target_Merchants AS (
    -- Step 2: Get distinct merchants with mVisa
    SELECT DISTINCT
        ownerid,
        retailerid,
        OUTLET_NAME_RT,
        OUTLET_NAME_TT,
        location,
        PAN,
        bin
    FROM Merchant_Base
),
REVERSALS_TRX AS (
    SELECT T.REVREQUESTID
    FROM A4M.TTLG T
    INNER JOIN Target_Merchants TM ON T.PAN = TM.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.TYPE = '420'
),
Optimized_TTLG AS (
    -- Step 3: Get successful mVisa transactions from 2019 to 28-Jan-2026
    SELECT DISTINCT
        T.ID,
        T.AMOUNT,
        T.PAN,
        T.currency,
        T.time
    FROM a4m.TTLG T
    INNER JOIN Target_Merchants TM ON T.PAN = TM.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.revrequestid IS NULL 
      AND T.tranclass IN (2,3)
      AND T.trancode = '133'
      AND T.type IN (100,200) 
      AND T.ID NOT IN (SELECT REVREQUESTID FROM REVERSALS_TRX)
      AND T.time >= TO_DATE('01-01-2019 00:00:00','dd-mm-yyyy HH24:MI:SS')
      AND T.time <= TO_DATE('28-01-2026 23:59:59','dd-mm-yyyy HH24:MI:SS')
)
--------------------
SELECT 
    NVL(M.OUTLET_NAME_RT, M.OUTLET_NAME_TT) AS "Merchant Name",
    M.retailerid AS "MID",
    M.bin || '******' || SUBSTR(M.PAN, -4) AS "mVisa PAN",
    M.location AS "Location",
    
    -- Transaction Status: 'Yes' if merchant has at least one transaction
    CASE 
        WHEN COUNT(T.ID) > 0 THEN 'Yes' 
        ELSE 'No' 
    END AS "Transaction Status",
    
    COUNT(T.ID) AS "Total Transactions",
    NVL(SUM(CASE WHEN T.currency = 116 THEN T.amount/4000 ELSE T.amount END), 0) AS "Total Amount (USD)"
FROM Target_Merchants M
LEFT JOIN Optimized_TTLG T ON M.PAN = T.PAN
GROUP BY 
    NVL(M.OUTLET_NAME_RT, M.OUTLET_NAME_TT), 
    M.retailerid,
    M.bin || '******' || SUBSTR(M.PAN, -4),
    M.location
ORDER BY 
    "Transaction Status" DESC, 
    "Total Amount (USD)" DESC;
```

**Changes Made to Match Your Requirements:**

1. ✅ **Removed MPQR (518352)** - Only filtering for mVisa BIN `412778`
2. ✅ **Period Updated** - Changed to `01-01-2019` through `28-01-2026`
3. ✅ **Simplified Fields** - Showing only the 7 requested fields:
   - Merchant Name
   - MID
   - mVisa PAN
   - Location
   - Transaction Status (Yes/No)
   - Total Transactions
   - Total Amount (USD)
4. ✅ **All Siem Reap merchants with mVisa will show** - Even those with zero transactions (Transaction Status = 'No')
5. ✅ **Removed GET_ORDER** - Using `SELECT DISTINCT` instead
6. ✅ **Transaction Status Logic** - Shows "Yes" only if merchant has made at least one transaction

This will return ALL merchants in Siem Reap that have an mVisa card (412778), regardless of whether they've transacted or not.

### You

```sql
WITH Merchant_Base AS (
    -- Step 1: Gather all mVisa PANs (412778) for Siem Reap merchants
    SELECT 
        oc.ownerid,
        rt.ident AS retailerid, 
        rt.name AS OUTLET_NAME_RT,
        tt.name AS OUTLET_NAME_TT,
        tt.location,
        c.PAN,
        SUBSTR(c.PAN, 1, 6) AS bin
    FROM a4m.tobjaddpropdata_card oc
    LEFT JOIN a4m.tobjadditionalproperty op ON oc.propid = op.id
    LEFT JOIN a4m.treferenceretailer rt ON oc.valuenum = rt.code
    LEFT JOIN a4m.treferenceterminal tt ON rt.branch = tt.branch AND rt.code = tt.retailercode 
    LEFT JOIN a4m.TCARD c ON c.objectuid = oc.ownerid
    WHERE op.extid = 'MVISA_MERCHANT_ID' 
      AND SUBSTR(rt.ident,1,1) = '1' 
      AND rt.REGION_CODE = '063' 
      AND UPPER(tt.location) LIKE '%SIEM REAP%'
      AND SUBSTR(c.PAN, 1, 6) = '412778'  -- Only mVisa cards
),
Target_Merchants AS (
    -- Step 2: Get distinct merchants with mVisa
    SELECT DISTINCT
        ownerid,
        retailerid,
        OUTLET_NAME_RT,
        OUTLET_NAME_TT,
        location,
        PAN,
        bin
    FROM Merchant_Base
),
REVERSALS_TRX AS (
    SELECT T.REVREQUESTID
    FROM A4M.TTLG T
    INNER JOIN Target_Merchants TM ON T.PAN = TM.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.TYPE = '420'
),
DATA_TTLG AS (
    -- Step 3: Get successful mVisa transactions from 2019 to 28-Jan-2026
    SELECT DISTINCT
        T.ID,
        T.AMOUNT,
        T.PAN,
        T.currency,
        T.time
    FROM a4m.TTLG T
    INNER JOIN Target_Merchants TM ON T.PAN = TM.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.revrequestid IS NULL 
      AND T.tranclass IN (2,3)
      AND T.trancode = '133'
      AND T.type IN (100,200) 
      AND T.ID NOT IN (SELECT REVREQUESTID FROM REVERSALS_TRX)
      AND T.time >= TO_DATE('01-01-2019 00:00:00','dd-mm-yyyy HH24:MI:SS')
      AND T.time <= TO_DATE('28-01-2026 23:59:59','dd-mm-yyyy HH24:MI:SS')
)
--------------------
SELECT 
    NVL(M.OUTLET_NAME_RT, M.OUTLET_NAME_TT) AS "Merchant Name",
    M.retailerid AS "MID",
    M.bin || '******' || SUBSTR(M.PAN, -4) AS "mVisa PAN",
    M.location AS "Location",
    
    -- Transaction Status: 'Yes' if merchant has at least one transaction
    CASE 
        WHEN COUNT(T.ID) > 0 THEN 'Yes' 
        ELSE 'No' 
    END AS "Transaction Status",
    
    COUNT(T.ID) AS "Total Transactions",
    NVL(SUM(CASE WHEN T.currency = 116 THEN T.amount/4000 ELSE T.amount END), 0) AS "Total Amount (USD)"
FROM Target_Merchants M
LEFT JOIN DATA_TTLG T ON M.PAN = T.PAN
GROUP BY 
    NVL(M.OUTLET_NAME_RT, M.OUTLET_NAME_TT), 
    M.retailerid,
    M.bin || '******' || SUBSTR(M.PAN, -4),
    M.location
ORDER BY 
    "Transaction Status" DESC, 
    "Total Amount (USD)" DESC;

refactor and clean this code
```

### Claude

```sql
WITH Merchant_Base AS (
    -- Get all mVisa PANs for Siem Reap merchants
    SELECT 
        rt.ident AS retailerid, 
        rt.name AS outlet_name_rt,
        tt.name AS outlet_name_tt,
        tt.location,
        c.PAN
    FROM a4m.tobjaddpropdata_card oc
    INNER JOIN a4m.tobjadditionalproperty op ON oc.propid = op.id
    INNER JOIN a4m.treferenceretailer rt ON oc.valuenum = rt.code
    INNER JOIN a4m.treferenceterminal tt ON rt.branch = tt.branch AND rt.code = tt.retailercode 
    INNER JOIN a4m.TCARD c ON c.objectuid = oc.ownerid
    WHERE op.extid = 'MVISA_MERCHANT_ID' 
      AND SUBSTR(rt.ident, 1, 1) = '1' 
      AND rt.REGION_CODE = '063' 
      AND UPPER(tt.location) LIKE '%SIEM REAP%'
      AND SUBSTR(c.PAN, 1, 6) = '412778'
),
Transactions AS (
    -- Get successful mVisa transactions (2019 to 28-Jan-2026)
    SELECT DISTINCT
        T.ID,
        T.PAN,
        CASE WHEN T.currency = 116 THEN T.amount / 4000 ELSE T.amount END AS amount_usd
    FROM a4m.TTLG T
    INNER JOIN Merchant_Base MB ON T.PAN = MB.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.revrequestid IS NULL 
      AND T.tranclass IN (2, 3)
      AND T.trancode = '133'
      AND T.type IN (100, 200)
      AND T.time BETWEEN TO_DATE('01-01-2019 00:00:00', 'dd-mm-yyyy HH24:MI:SS')
                     AND TO_DATE('28-01-2026 23:59:59', 'dd-mm-yyyy HH24:MI:SS')
      AND NOT EXISTS (
          SELECT 1 
          FROM a4m.TTLG R 
          WHERE R.REVREQUESTID = T.ID 
            AND R.BRANCH = 1 
            AND R.respcode = 1 
            AND R.TYPE = '420'
      )
)
SELECT 
    NVL(MB.outlet_name_rt, MB.outlet_name_tt) AS "Merchant Name",
    MB.retailerid AS "MID",
    '412778******' || SUBSTR(MB.PAN, -4) AS "mVisa PAN",
    MB.location AS "Location",
    CASE WHEN COUNT(TRX.ID) > 0 THEN 'Yes' ELSE 'No' END AS "Transaction Status",
    COUNT(TRX.ID) AS "Total Transactions",
    NVL(SUM(TRX.amount_usd), 0) AS "Total Amount (USD)"
FROM Merchant_Base MB
LEFT JOIN Transactions TRX ON MB.PAN = TRX.PAN
GROUP BY 
    NVL(MB.outlet_name_rt, MB.outlet_name_tt),
    MB.retailerid,
    MB.PAN,
    MB.location
ORDER BY 
    "Transaction Status" DESC, 
    "Total Amount (USD)" DESC;
```

**Key Improvements:**

1. **Simplified CTEs** - Removed unnecessary columns and redundant `DISTINCT` on `Target_Merchants`
2. **Changed to INNER JOINs** - More efficient since we need all related tables to exist
3. **Optimized Reversal Logic** - Replaced separate CTE with `NOT EXISTS` subquery (better performance)
4. **Cleaner Column Names** - Lowercase in CTEs for readability
5. **Moved Currency Conversion** - Calculation done once in `Transactions` CTE
6. **Removed Redundant Fields** - Eliminated `ownerid` and `bin` since they're not used
7. **Simplified PAN Masking** - Hardcoded '412778' since we're filtering on it anyway
8. **Used BETWEEN** - Cleaner date range syntax
9. **Simplified GROUP BY** - Direct reference to `MB.PAN` instead of concatenated expression

The logic remains identical, but the code is now more readable, maintainable, and performant.

### You

just reversal as before and  i dont think we need Transactions table just write complete summary

### Claude

```sql
WITH Merchant_Base AS (
    -- Get all mVisa PANs for Siem Reap merchants
    SELECT 
        rt.ident AS retailerid, 
        rt.name AS outlet_name_rt,
        tt.name AS outlet_name_tt,
        tt.location,
        c.PAN
    FROM a4m.tobjaddpropdata_card oc
    INNER JOIN a4m.tobjadditionalproperty op ON oc.propid = op.id
    INNER JOIN a4m.treferenceretailer rt ON oc.valuenum = rt.code
    INNER JOIN a4m.treferenceterminal tt ON rt.branch = tt.branch AND rt.code = tt.retailercode 
    INNER JOIN a4m.TCARD c ON c.objectuid = oc.ownerid
    WHERE op.extid = 'MVISA_MERCHANT_ID' 
      AND SUBSTR(rt.ident, 1, 1) = '1' 
      AND rt.REGION_CODE = '063' 
      AND UPPER(tt.location) LIKE '%SIEM REAP%'
      AND SUBSTR(c.PAN, 1, 6) = '412778'
),
Reversals AS (
    -- Get all reversed transaction IDs
    SELECT T.REVREQUESTID
    FROM a4m.TTLG T
    INNER JOIN Merchant_Base MB ON T.PAN = MB.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.TYPE = '420'
),
Transactions AS (
    -- Get successful mVisa transactions (2019 to 28-Jan-2026), excluding reversals
    SELECT DISTINCT
        T.ID,
        T.PAN,
        CASE WHEN T.currency = 116 THEN T.amount / 4000 ELSE T.amount END AS amount_usd
    FROM a4m.TTLG T
    INNER JOIN Merchant_Base MB ON T.PAN = MB.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.revrequestid IS NULL 
      AND T.tranclass IN (2, 3)
      AND T.trancode = '133'
      AND T.type IN (100, 200)
      AND T.ID NOT IN (SELECT REVREQUESTID FROM Reversals)
      AND T.time >= TO_DATE('01-01-2019 00:00:00', 'dd-mm-yyyy HH24:MI:SS')
      AND T.time <= TO_DATE('28-01-2026 23:59:59', 'dd-mm-yyyy HH24:MI:SS')
)
SELECT 
    NVL(MB.outlet_name_rt, MB.outlet_name_tt) AS "Merchant Name",
    MB.retailerid AS "MID",
    '412778******' || SUBSTR(MB.PAN, -4) AS "mVisa PAN",
    MB.location AS "Location",
    CASE WHEN COUNT(TRX.ID) > 0 THEN 'Yes' ELSE 'No' END AS "Transaction Status",
    COUNT(TRX.ID) AS "Total Transactions",
    NVL(SUM(TRX.amount_usd), 0) AS "Total Amount (USD)"
FROM Merchant_Base MB
LEFT JOIN Transactions TRX ON MB.PAN = TRX.PAN
GROUP BY 
    NVL(MB.outlet_name_rt, MB.outlet_name_tt),
    MB.retailerid,
    MB.PAN,
    MB.location
ORDER BY 
    "Transaction Status" DESC, 
    "Total Amount (USD)" DESC;
```

**Summary:**

This query retrieves all merchants in Siem Reap with mVisa cards (BIN 412778) and their transaction activity from 2019 to January 28, 2026.

**The query:**
1. **Merchant_Base** - Identifies all Siem Reap merchants with mVisa cards
2. **Reversals** - Finds all reversed transactions to exclude them
3. **Transactions** - Gets valid, successful mVisa transactions (excluding reversals)
4. **Final SELECT** - Joins merchants with their transactions and aggregates the data

**Output includes:**
- Merchant details (name, MID, masked PAN, location)
- Transaction status (Yes if any transactions exist, No otherwise)
- Total transaction count and USD amount

**Key logic:**
- Only successful transactions (respcode = 1)
- Excludes reversed transactions via the Reversals CTE
- Converts KHR to USD (currency 116 ÷ 4000)
- Shows ALL merchants even if they have zero transactions

### You

```sql
transactions AS (
    -- Get successful mVisa transactions (2019 to 28-Jan-2026)
    SELECT DISTINCT
        T.ID,
        T.PAN,
        CASE WHEN T.currency = 116 THEN T.amount / 4000 ELSE T.amount END AS amount_usd
    FROM a4m.TTLG T
    INNER JOIN Merchant_Base MB ON T.PAN = MB.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.revrequestid IS NULL 
      AND T.tranclass IN (2, 3)
      AND T.trancode = '133'
      AND T.type IN (100, 200)
      AND T.time BETWEEN TO_DATE('01-01-2019 00:00:00', 'dd-mm-yyyy HH24:MI:SS')
                     AND TO_DATE('28-01-2026 23:59:59', 'dd-mm-yyyy HH24:MI:SS')
      AND T.ID NOT IN (SELECT REVREQUESTID FROM REVERSALS_TRX)
)
SELECT 
    NVL(MB.outlet_name_rt, MB.outlet_name_tt) AS "Merchant Name",
    MB.retailerid AS "MID",
    '412778******' || SUBSTR(MB.PAN, -4) AS "mVisa PAN",
    MB.location AS "Location",
    CASE WHEN COUNT(TRX.ID) > 0 THEN 'Yes' ELSE 'No' END AS "Transaction Status",
    COUNT(TRX.ID) AS "Total Transactions",
    NVL(SUM(TRX.amount_usd), 0) AS "Total Amount (USD)"
FROM Merchant_Base MB
LEFT JOIN Transactions TRX ON MB.PAN = TRX.PAN
GROUP BY 
    NVL(MB.outlet_name_rt, MB.outlet_name_tt),
    MB.retailerid,
    MB.PAN,
    MB.location
ORDER BY 
    "Transaction Status" DESC, 
    "Total Amount (USD)" DESC;

i mean this can merge into one no need extra cte transactions
```

### Claude

```sql
WITH Merchant_Base AS (
    -- Get all mVisa PANs for Siem Reap merchants
    SELECT 
        rt.ident AS retailerid, 
        rt.name AS outlet_name_rt,
        tt.name AS outlet_name_tt,
        tt.location,
        c.PAN
    FROM a4m.tobjaddpropdata_card oc
    INNER JOIN a4m.tobjadditionalproperty op ON oc.propid = op.id
    INNER JOIN a4m.treferenceretailer rt ON oc.valuenum = rt.code
    INNER JOIN a4m.treferenceterminal tt ON rt.branch = tt.branch AND rt.code = tt.retailercode 
    INNER JOIN a4m.TCARD c ON c.objectuid = oc.ownerid
    WHERE op.extid = 'MVISA_MERCHANT_ID' 
      AND SUBSTR(rt.ident, 1, 1) = '1' 
      AND rt.REGION_CODE = '063' 
      AND UPPER(tt.location) LIKE '%SIEM REAP%'
      AND SUBSTR(c.PAN, 1, 6) = '412778'
),
Reversals AS (
    -- Get all reversed transaction IDs
    SELECT T.REVREQUESTID
    FROM a4m.TTLG T
    INNER JOIN Merchant_Base MB ON T.PAN = MB.PAN
    WHERE T.BRANCH = 1 
      AND T.respcode = 1 
      AND T.TYPE = '420'
)
SELECT 
    NVL(MB.outlet_name_rt, MB.outlet_name_tt) AS "Merchant Name",
    MB.retailerid AS "MID",
    '412778******' || SUBSTR(MB.PAN, -4) AS "mVisa PAN",
    MB.location AS "Location",
    CASE WHEN COUNT(DISTINCT T.ID) > 0 THEN 'Yes' ELSE 'No' END AS "Transaction Status",
    COUNT(DISTINCT T.ID) AS "Total Transactions",
    NVL(SUM(CASE WHEN T.currency = 116 THEN T.amount / 4000 ELSE T.amount END), 0) AS "Total Amount (USD)"
FROM Merchant_Base MB
LEFT JOIN a4m.TTLG T ON MB.PAN = T.PAN
    AND T.BRANCH = 1 
    AND T.respcode = 1 
    AND T.revrequestid IS NULL 
    AND T.tranclass IN (2, 3)
    AND T.trancode = '133'
    AND T.type IN (100, 200)
    AND T.ID NOT IN (SELECT REVREQUESTID FROM Reversals)
    AND T.time >= TO_DATE('01-01-2019 00:00:00', 'dd-mm-yyyy HH24:MI:SS')
    AND T.time <= TO_DATE('28-01-2026 23:59:59', 'dd-mm-yyyy HH24:MI:SS')
GROUP BY 
    NVL(MB.outlet_name_rt, MB.outlet_name_tt),
    MB.retailerid,
    MB.PAN,
    MB.location
ORDER BY 
    "Transaction Status" DESC, 
    "Total Amount (USD)" DESC;
```

**Changes:**
- Removed the `Transactions` CTE entirely
- Moved all transaction filters directly into the `LEFT JOIN` condition
- Used `COUNT(DISTINCT T.ID)` to handle any potential duplicates
- Moved the currency conversion logic into the `SUM()` aggregate

This is cleaner with just 2 CTEs instead of 3, and achieves the same result.
