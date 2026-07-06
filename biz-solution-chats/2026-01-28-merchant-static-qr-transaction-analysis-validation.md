# Merchant static QR transaction analysis validation

- **Created:** 2026-01-28 11:10:14 UTC
- **Updated:** 2026-01-28 11:10:35 UTC
- **Messages:** 2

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

Dear bong & Team,
I am requesting a comprehensive list of merchants Static QR located in Siem Reap that includes the following details:
1. All merchant static QR that have PAN ( mVISA & MPQR )
2. Indicate whether these merchants merchant have conducted any transactions using their mVisa PAN from 2019 until now. Please specify their transaction status (Yes/No).
The information should be formatted as follows:
- Merchant Name
- MID
- mVisa PAN
- MPQR PAN
- Location
- Transaction Status (Yes/No)
- Total Transactions
- Total Amount


check user requirement does the code really on side with user requirement or not

### Claude

Looking at the code against the user requirements, there are **several misalignments**:

## ✅ What Matches:
1. **Merchant location filter** - Correctly filters for Siem Reap (REGION_CODE = '063')
2. **Both PANs required** - Correctly ensures merchants have both mVisa (412778) and MPQR (518352) cards
3. **Output columns** - All requested fields are present
4. **Transaction status logic** - Correctly shows "Yes" only when mVisa PAN has transactions

## ❌ Critical Misalignments:

### 1. **Date Range Issue** ⚠️ **MAJOR**
```sql
-- User wants: "from 2019 until now"
-- Code has: 2025-01-01 to 2026-01-27
AND T.time >= TO_DATE('01-01-2025 00:00:00','dd-mm-yyyy HH24:MI:SS')
AND T.time <= TO_DATE('27-01-2026 23:59:59','dd-mm-yyyy HH24:MI:SS')
```
**Should be:**
```sql
AND T.time >= TO_DATE('01-01-2019 00:00:00','dd-mm-yyyy HH24:MI:SS')
AND T.time <= SYSDATE  -- or current date
```

### 2. **Transaction Code Restriction** ❓ **QUESTIONABLE**
```sql
and t.trancode = '133'  -- Only specific transaction type
```
- User asks for "any transactions" - no mention of limiting to trancode 133
- This may exclude legitimate mVisa transactions with other codes
- **Recommendation:** Remove this filter unless '133' is the only valid Static QR transaction code

### 3. **Static QR Verification** ❓ **UNCLEAR**
- User specifically asks for "merchant **Static QR**"
- Code filters: `SUBSTR(rt.ident,1,1) = '1'`
- **Question:** Does this condition actually identify Static QR merchants, or just a merchant type?
- May need additional validation that these are indeed Static QR setups

### 4. **Total Transactions/Amount Calculation** ⚠️ **POTENTIALLY MISLEADING**
```sql
COUNT(T.ID) AS "Total Transactions (Both Cards)"
```
- This counts ALL transactions from both PANs
- But "mVisa Transacted?" only looks at 412778 PAN
- User might expect separate counts for each PAN, or at minimum clarity on what's being counted

## Recommended Fixes:

```sql
-- Fix 1: Correct date range
AND T.time >= TO_DATE('01-01-2019 00:00:00','dd-mm-yyyy HH24:MI:SS')
AND T.time <= SYSDATE

-- Fix 2: Remove trancode restriction (unless confirmed necessary)
-- and t.trancode = '133'  -- REMOVE OR VERIFY

-- Fix 3: Add breakdown in SELECT
COUNT(CASE WHEN M.bin = '412778' THEN T.ID END) AS "mVisa Transactions",
COUNT(CASE WHEN M.bin = '518352' THEN T.ID END) AS "MPQR Transactions",
COUNT(T.ID) AS "Total Transactions",
SUM(CASE WHEN M.bin = '412778' THEN 
    CASE WHEN T.currency = 116 THEN T.amount/4000 ELSE T.amount END 
END) AS "mVisa Volume (USD)",
SUM(CASE WHEN M.bin = '518352' THEN 
    CASE WHEN T.currency = 116 THEN T.amount/4000 ELSE T.amount END 
END) AS "MPQR Volume (USD)"
```

## Summary:
The code structure is solid, but the **date range is critically wrong** (2025-2026 instead of 2019-now), and the trancode restriction may exclude valid transactions. These need immediate correction to meet user requirements.
