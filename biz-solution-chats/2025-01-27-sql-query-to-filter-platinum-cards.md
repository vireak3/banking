# SQL Query to Filter Platinum Cards

- **Created:** 2025-01-27 10:39:47 UTC
- **Updated:** 2025-01-27 11:12:50 UTC
- **Messages:** 11

---

### You

select
    TC.EXTERNALID CIF,
    TC.FIO Name,
    NVL(
        REPLACE(
            NVL(REPLACE(tca.ADDRESS, '()', ''), TC.mobilephone),
            '()',
            ''
        ),
        TC.PHONE
    ) AS phoneNumber,
    trc.name as Nationality,
    -- c.pan,
    SUBSTR(c.pan, 1, 6) || '******' || SUBSTR(c.pan, -4) AS PAN_MASK,
    TR.NAME AS CARDPRODUCT,
    NVL(TC.EMAIL, REGEXP_SUBSTR(nameoncard, '[^;]+@[^;]+')) EMAIL
FROM
    A4M.TCARD C
    inner join A4M.tclientpersone TC on C.IDCLIENT = TC.IDCLIENT
    inner JOIN A4M.TREFERENCECARDPRODUCT TR ON C.BRANCH = TR.BRANCH
    AND C.CARDPRODUCT = TR.CODE
    LEFT JOIN A4M.tcardcns tca ON tca.pan = c.pan
    AND TCa.CHANNEL = 1
    inner JOIN A4M.tClient t on tc.IDCLIENT = t.IDCLIENT
    LEFT JOIN a4m.tReferenceCardProduct rf ON C.cardproduct = rf.code
      left JOIN A4M.TUP$1$#3$ tu ON rf.OBJECTUID = tu.UP$OWNERID
    left join A4M.tReferenceCountry trc on TC.COUNTRYRES = trc.code 
where
    -- new clients in periods
    tc.DATECREATE >= TO_DATE('01-05-2024 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
    and tc.DATECREATE <= TO_DATE('22-01-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS') 
    -- visa, master (classic, platinum lite and virtual)
    and SUBSTR(rf.prefix, 1, 1) IN ('4', '5')
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'C'
            AND NVL(JSON_VALUE(tu.card_type, '$.INFO.PS'), -1) != 22 THEN 1
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'Z' THEN 1
            WHEN rf.VIRTUAL = 1 THEN 1
            ELSE 0
        END = 1
    ) -- no platinum
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'J' THEN 0
            ELSE 1
        END = 1
    )

i have used this code but its cant filter the platinum

### You

select
    TC.EXTERNALID CIF,
    TC.FIO Name,
    NVL(
        REPLACE(
            NVL(REPLACE(tca.ADDRESS, '()', ''), TC.mobilephone),
            '()',
            ''
        ),
        TC.PHONE
    ) AS phoneNumber,
    trc.name as Nationality,
    -- c.pan,
    SUBSTR(c.pan, 1, 6) || '******' || SUBSTR(c.pan, -4) AS PAN_MASK,
    TR.NAME AS CARDPRODUCT,
    NVL(TC.EMAIL, REGEXP_SUBSTR(nameoncard, '[^;]+@[^;]+')) EMAIL
FROM
    A4M.TCARD C
    inner join A4M.tclientpersone TC on C.IDCLIENT = TC.IDCLIENT
    inner JOIN A4M.TREFERENCECARDPRODUCT TR ON C.BRANCH = TR.BRANCH
    AND C.CARDPRODUCT = TR.CODE
    LEFT JOIN A4M.tcardcns tca ON tca.pan = c.pan
    AND TCa.CHANNEL = 1
    inner JOIN A4M.tClient t on tc.IDCLIENT = t.IDCLIENT
    LEFT JOIN a4m.tReferenceCardProduct rf ON C.cardproduct = rf.code
      left JOIN A4M.TUP$1$#3$ tu ON rf.OBJECTUID = tu.UP$OWNERID
    left join A4M.tReferenceCountry trc on TC.COUNTRYRES = trc.code 
where
    -- new clients in periods
    tc.DATECREATE >= TO_DATE('01-05-2024 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
    and tc.DATECREATE <= TO_DATE('22-01-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS') 
    -- visa, master (classic, platinum lite and virtual)
    and SUBSTR(rf.prefix, 1, 1) IN ('4', '5')
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'C'
            AND NVL(JSON_VALUE(tu.card_type, '$.INFO.PS'), -1) != 22 THEN 1
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'Z' THEN 1
            WHEN rf.VIRTUAL = 1 THEN 1
            ELSE 0
        END = 1
    ) -- no platinum
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'J' THEN 0
            ELSE 1
        END = 1
    )

i have used this code but its cant filter the platinum

### You

select
    TC.EXTERNALID CIF,
    TC.FIO Name,
    NVL(
        REPLACE(
            NVL(REPLACE(tca.ADDRESS, '()', ''), TC.mobilephone),
            '()',
            ''
        ),
        TC.PHONE
    ) AS phoneNumber,
    trc.name as Nationality,
    -- c.pan,
    SUBSTR(c.pan, 1, 6) || '******' || SUBSTR(c.pan, -4) AS PAN_MASK,
    TR.NAME AS CARDPRODUCT,
    NVL(TC.EMAIL, REGEXP_SUBSTR(nameoncard, '[^;]+@[^;]+')) EMAIL
FROM
    A4M.TCARD C
    inner join A4M.tclientpersone TC on C.IDCLIENT = TC.IDCLIENT
    inner JOIN A4M.TREFERENCECARDPRODUCT TR ON C.BRANCH = TR.BRANCH
    AND C.CARDPRODUCT = TR.CODE
    LEFT JOIN A4M.tcardcns tca ON tca.pan = c.pan
    AND TCa.CHANNEL = 1
    inner JOIN A4M.tClient t on tc.IDCLIENT = t.IDCLIENT
    LEFT JOIN a4m.tReferenceCardProduct rf ON C.cardproduct = rf.code
      left JOIN A4M.TUP$1$#3$ tu ON rf.OBJECTUID = tu.UP$OWNERID
    left join A4M.tReferenceCountry trc on TC.COUNTRYRES = trc.code 
where
    -- new clients in periods
    tc.DATECREATE >= TO_DATE('01-05-2024 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
    and tc.DATECREATE <= TO_DATE('22-01-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS') 
    -- visa, master (classic, platinum lite and virtual)
    and SUBSTR(rf.prefix, 1, 1) IN ('4', '5')
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'C'
            AND NVL(JSON_VALUE(tu.card_type, '$.INFO.PS'), -1) != 22 THEN 1
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'Z' THEN 1
            WHEN rf.VIRTUAL = 1 THEN 1
            ELSE 0
        END = 1
    ) -- no platinum
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'J' THEN 0
            ELSE 1
        END = 1
    )

i have used this code but its cant filter the platinum

### You

select
    TC.EXTERNALID CIF,
    TC.FIO Name,
    NVL(
        REPLACE(
            NVL(REPLACE(tca.ADDRESS, '()', ''), TC.mobilephone),
            '()',
            ''
        ),
        TC.PHONE
    ) AS phoneNumber,
    trc.name as Nationality,
    -- c.pan,
    SUBSTR(c.pan, 1, 6) || '******' || SUBSTR(c.pan, -4) AS PAN_MASK,
    TR.NAME AS CARDPRODUCT,
    NVL(TC.EMAIL, REGEXP_SUBSTR(nameoncard, '[^;]+@[^;]+')) EMAIL
FROM
    A4M.TCARD C
    inner join A4M.tclientpersone TC on C.IDCLIENT = TC.IDCLIENT
    inner JOIN A4M.TREFERENCECARDPRODUCT TR ON C.BRANCH = TR.BRANCH
    AND C.CARDPRODUCT = TR.CODE
    LEFT JOIN A4M.tcardcns tca ON tca.pan = c.pan
    AND TCa.CHANNEL = 1
    inner JOIN A4M.tClient t on tc.IDCLIENT = t.IDCLIENT
    LEFT JOIN a4m.tReferenceCardProduct rf ON C.cardproduct = rf.code
      left JOIN A4M.TUP$1$#3$ tu ON rf.OBJECTUID = tu.UP$OWNERID
    left join A4M.tReferenceCountry trc on TC.COUNTRYRES = trc.code 
where
    -- new clients in periods
    tc.DATECREATE >= TO_DATE('01-05-2024 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
    and tc.DATECREATE <= TO_DATE('22-01-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS') 
    -- visa, master (classic, platinum lite and virtual)
    and SUBSTR(rf.prefix, 1, 1) IN ('4', '5')
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'C'
            AND NVL(JSON_VALUE(tu.card_type, '$.INFO.PS'), -1) != 22 THEN 1
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'Z' THEN 1
            WHEN rf.VIRTUAL = 1 THEN 1
            ELSE 0
        END = 1
    ) -- no platinum
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'J' THEN 0
            ELSE 1
        END = 1
    )

i have used this code but its cant filter the platinum

### Claude

Let me help you optimize your SQL query to properly filter out platinum cards. Looking at your current query, I'll create an improved version.

<antThinking>This SQL query needs optimization and fixes, making it a good candidate for a code artifact since it's substantial and will likely be referenced or modified later.</antThinking>

<antArtifact identifier="card-filter-query" type="application/vnd.ant.code" language="sql" title="Optimized Card Filter Query">
SELECT
    TC.EXTERNALID CIF,
    TC.FIO Name,
    NVL(
        REPLACE(
            NVL(REPLACE(tca.ADDRESS, '()', ''), TC.mobilephone),
            '()',
            ''
        ),
        TC.PHONE
    ) AS phoneNumber,
    trc.name as Nationality,
    SUBSTR(c.pan, 1, 6) || '******' || SUBSTR(c.pan, -4) AS PAN_MASK,
    TR.NAME AS CARDPRODUCT,
    NVL(TC.EMAIL, REGEXP_SUBSTR(nameoncard, '[^;]+@[^;]+')) EMAIL
FROM
    A4M.TCARD C
    INNER JOIN A4M.tclientpersone TC ON C.IDCLIENT = TC.IDCLIENT
    INNER JOIN A4M.TREFERENCECARDPRODUCT TR ON C.BRANCH = TR.BRANCH
        AND C.CARDPRODUCT = TR.CODE
    LEFT JOIN A4M.tcardcns tca ON tca.pan = c.pan
        AND TCa.CHANNEL = 1
    INNER JOIN A4M.tClient t ON tc.IDCLIENT = t.IDCLIENT
    LEFT JOIN a4m.tReferenceCardProduct rf ON C.cardproduct = rf.code
    LEFT JOIN A4M.TUP$1$#3$ tu ON rf.OBJECTUID = tu.UP$OWNERID
    LEFT JOIN A4M.tReferenceCountry trc ON TC.COUNTRYRES = trc.code 
WHERE
    -- Date range filter
    tc.DATECREATE >= TO_DATE('01-05-2024 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
    AND tc.DATECREATE <= TO_DATE('22-01-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
    -- Visa and Mastercard filter
    AND SUBSTR(rf.prefix, 1, 1) IN ('4', '5')
    -- Card type filter (Classic, Virtual, Platinum Lite)
    AND (
        -- Classic cards (excluding specific Platinum)
        (JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'C' 
         AND NVL(JSON_VALUE(tu.card_type, '$.INFO.PS'), -1) != 22)
        -- Platinum Lite cards
        OR JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'Z'
        -- Virtual cards
        OR rf.VIRTUAL = 1
    )
    -- Exclude Platinum cards
    AND JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') != 'J'
    -- Additional Platinum filter
    AND UPPER(TR.NAME) NOT LIKE '%PLATINUM%'
    AND UPPER(TR.NAME) NOT LIKE '%PLAT%'
</antArtifact>

Key changes I made to help filter out platinum cards:

1. Added an explicit check against the card product name:
```sql
AND UPPER(TR.NAME) NOT LIKE '%PLATINUM%'
AND UPPER(TR.NAME) NOT LIKE '%PLAT%'
```

2. Restructured the card type conditions to be more clear and maintainable

3. Kept all your existing filters while making them more readable:
- Date range filter
- Visa/Mastercard filter (prefix 4 or 5)
- Classic, Virtual, and Platinum Lite card types

This should now properly exclude platinum cards while keeping the platinum lite cards you want to include. The additional name-based filter will catch any platinum cards that might slip through the card type conditions.

Would you like me to explain any part of these changes in more detail? Or would you like to add any additional filtering criteria?

### You

the only way maybe subquery instead its still showing 
the json and join is correct

### Claude

Let me modify the query to use a subquery approach for better filtering.

<antThinking>This is a modification of the previous SQL query, so I'll update the existing artifact with the new subquery-based approach.</antThinking>

<antArtifact identifier="card-filter-query" type="application/vnd.ant.code" language="sql" title="Card Filter Query with Subquery">
WITH filtered_cards AS (
    SELECT 
        C.pan,
        C.IDCLIENT,
        C.BRANCH,
        C.CARDPRODUCT,
        CASE 
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'J' THEN 1
            WHEN JSON_VALUE(tu.card_type, '$.INFO.PS') = 22 THEN 1
            ELSE 0
        END as is_platinum
    FROM A4M.TCARD C
    LEFT JOIN a4m.tReferenceCardProduct rf ON C.cardproduct = rf.code
    LEFT JOIN A4M.TUP$1$#3$ tu ON rf.OBJECTUID = tu.UP$OWNERID
    WHERE SUBSTR(rf.prefix, 1, 1) IN ('4', '5')
)
SELECT
    TC.EXTERNALID CIF,
    TC.FIO Name,
    NVL(
        REPLACE(
            NVL(REPLACE(tca.ADDRESS, '()', ''), TC.mobilephone),
            '()',
            ''
        ),
        TC.PHONE
    ) AS phoneNumber,
    trc.name as Nationality,
    SUBSTR(fc.pan, 1, 6) || '******' || SUBSTR(fc.pan, -4) AS PAN_MASK,
    TR.NAME AS CARDPRODUCT,
    NVL(TC.EMAIL, REGEXP_SUBSTR(nameoncard, '[^;]+@[^;]+')) EMAIL
FROM
    filtered_cards fc
    INNER JOIN A4M.tclientpersone TC on fc.IDCLIENT = TC.IDCLIENT
    INNER JOIN A4M.TREFERENCECARDPRODUCT TR ON fc.BRANCH = TR.BRANCH
        AND fc.CARDPRODUCT = TR.CODE
    LEFT JOIN A4M.tcardcns tca ON tca.pan = fc.pan
        AND TCa.CHANNEL = 1
    INNER JOIN A4M.tClient t on tc.IDCLIENT = t.IDCLIENT
    LEFT JOIN A4M.tReferenceCountry trc on TC.COUNTRYRES = trc.code 
WHERE
    tc.DATECREATE >= TO_DATE('01-05-2024 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
    AND tc.DATECREATE <= TO_DATE('22-01-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
    AND fc.is_platinum = 0
</antArtifact>

Key changes:
1. Created a CTE (Common Table Expression) `filtered_cards` that:
   - Handles all the JSON parsing logic for platinum detection
   - Pre-filters Visa/Mastercard cards
   - Adds an `is_platinum` flag

2. Simplified the main query by:
   - Using the pre-filtered CTE
   - Moving the complex JSON conditions to the CTE
   - Adding a simple `is_platinum = 0` condition

This approach should be more efficient and reliable for filtering out platinum cards. The JSON logic is now isolated in the CTE, making it easier to maintain and debug.

Let me know if you'd like to make any adjustments or if you're still seeing platinum cards in the results.

### You

select
    TC.EXTERNALID CIF,
    TC.FIO Name,
    NVL(
        REPLACE(
            NVL(REPLACE(tca.ADDRESS, '()', ''), TC.mobilephone),
            '()',
            ''
        ),
        TC.PHONE
    ) AS phoneNumber,
    trc.name as Nationality,
    -- c.pan,
    SUBSTR(c.pan, 1, 6) || '******' || SUBSTR(c.pan, -4) AS PAN_MASK,
    TR.NAME AS CARDPRODUCT,
    NVL(TC.EMAIL, REGEXP_SUBSTR(nameoncard, '[^;]+@[^;]+')) EMAIL
FROM
    A4M.TCARD C
    inner join A4M.tclientpersone TC on C.IDCLIENT = TC.IDCLIENT
    inner JOIN A4M.TREFERENCECARDPRODUCT TR ON C.BRANCH = TR.BRANCH
    AND C.CARDPRODUCT = TR.CODE
    LEFT JOIN A4M.tcardcns tca ON tca.pan = c.pan
    AND TCa.CHANNEL = 1
    inner JOIN A4M.tClient t on tc.IDCLIENT = t.IDCLIENT
    LEFT JOIN a4m.tReferenceCardProduct rf ON C.cardproduct = rf.code
      left JOIN A4M.TUP$1$#3$ tu ON rf.OBJECTUID = tu.UP$OWNERID
    left join A4M.tReferenceCountry trc on TC.COUNTRYRES = trc.code 
where
    -- new clients in periods
    tc.DATECREATE >= TO_DATE('01-05-2024 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
    and tc.DATECREATE <= TO_DATE('22-01-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS') 
    -- visa, master (classic, platinum lite and virtual)
    and SUBSTR(rf.prefix, 1, 1) IN ('4', '5')
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'C'
            AND NVL(JSON_VALUE(tu.card_type, '$.INFO.PS'), -1) != 22 THEN 1
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'Z' THEN 1
            WHEN rf.VIRTUAL = 1 THEN 1
            ELSE 0
        END = 1
    ) -- no platinum
    AND (
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'J' THEN 0
            ELSE 1
        END = 1
    )

dont forget the condition of this code

### Claude

I understand - let me revise the query while maintaining all the original conditions and logic.

<antThinking>We need to preserve all the original filtering conditions while restructuring for better platinum card filtering. Let's update the existing artifact.</antThinking>

<antArtifact identifier="card-filter-query" type="application/vnd.ant.code" language="sql" title="Optimized Card Filter Query with Original Conditions">
WITH filtered_cards AS (
    SELECT 
        C.*,
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'C'
            AND NVL(JSON_VALUE(tu.card_type, '$.INFO.PS'), -1) != 22 THEN 1
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'Z' THEN 1
            WHEN rf.VIRTUAL = 1 THEN 1
            ELSE 0
        END as is_valid_card,
        CASE
            WHEN JSON_VALUE(tu.card_type, '$.INFO.CARDTYPE') = 'J' THEN 0
            ELSE 1
        END as is_not_platinum
    FROM 
        A4M.TCARD C
        LEFT JOIN a4m.tReferenceCardProduct rf ON C.cardproduct = rf.code
        LEFT JOIN A4M.TUP$1$#3$ tu ON rf.OBJECTUID = tu.UP$OWNERID
    WHERE 
        SUBSTR(rf.prefix, 1, 1) IN ('4', '5')
)
SELECT
    TC.EXTERNALID CIF,
    TC.FIO Name,
    NVL(
        REPLACE(
            NVL(REPLACE(tca.ADDRESS, '()', ''), TC.mobilephone),
            '()',
            ''
        ),
        TC.PHONE
    ) AS phoneNumber,
    trc.name as Nationality,
    SUBSTR(fc.pan, 1, 6) || '******' || SUBSTR(fc.pan, -4) AS PAN_MASK,
    TR.NAME AS CARDPRODUCT,
    NVL(TC.EMAIL, REGEXP_SUBSTR(nameoncard, '[^;]+@[^;]+')) EMAIL
FROM
    filtered_cards fc
    INNER JOIN A4M.tclientpersone TC ON fc.IDCLIENT = TC.IDCLIENT
    INNER JOIN A4M.TREFERENCECARDPRODUCT TR ON fc.BRANCH = TR.BRANCH
        AND fc.CARDPRODUCT = TR.CODE
    LEFT JOIN A4M.tcardcns tca ON tca.pan = fc.pan
        AND TCa.CHANNEL = 1
    INNER JOIN A4M.tClient t ON tc.IDCLIENT = t.IDCLIENT
    LEFT JOIN A4M.tReferenceCountry trc ON TC.COUNTRYRES = trc.code 
WHERE
    tc.DATECREATE >= TO_DATE('01-05-2024 00:00:00', 'DD-MM-YYYY HH24:MI:SS')
    AND tc.DATECREATE <= TO_DATE('22-01-2025 23:59:59', 'DD-MM-YYYY HH24:MI:SS')
    AND fc.is_valid_card = 1
    AND fc.is_not_platinum = 1
</antArtifact>

The query now maintains all original conditions:

1. Keeps the date range filter for new clients
2. Maintains the Visa/Mastercard filter (prefix 4 or 5)
3. Preserves the exact same card type conditions:
   - Classic cards (CARDTYPE = 'C') excluding PS = 22
   - Platinum Lite cards (CARDTYPE = 'Z')
   - Virtual cards (rf.VIRTUAL = 1)
4. Maintains the platinum exclusion (CARDTYPE != 'J')

The only change is the structure - using a CTE to evaluate the complex conditions first, which should make the filtering more efficient while keeping exactly the same logic. Each CASE statement from your original query is preserved but moved to the CTE for better organization.

Let me know if you'd like to make any adjustments or if you need any clarification about how this maintains the original conditions.

### You

the requirement new client that has in create period has has visa master and its platinum lite ,classic , virtual and must not have platinum lite

### Claude

Ah, I understand better now - let me revise the query to match these specific requirements.

<antThinking>The query needs to be modified to precisely filter: new clients with Visa/Mastercard that are either Classic, Platinum Lite, or Virtual cards, but must NOT have Platinum cards. Let's update the existing artifact.</antThinking>

<antArtifact identifier="card-filter-query" type="application/vnd.ant.code" language="sql" title="Card Filter Query for New Clients">
