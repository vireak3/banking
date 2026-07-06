# Mastercard virtual cardholder spending analysis

- **Created:** 2025-11-10 10:50:23 UTC
- **Updated:** 2025-11-13 09:52:49 UTC
- **Messages:** 18

---

### You

```plsql
WITH

-- This CTE identifies specific cards (Pan, Mbr) that were "active" (status '1')
-- at any point on or before '14/07/2025 23:59:59', based on tCardLog or tcard fallback.
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    select c.Pan, c.Mbr, c.IDCLIENT,c.cardproduct,c.branch,nvl(tab.stat, c.CRD_STAT) CRD_STAT,
        tab.log_event_date,c.UPDATEDATE,c.Crd_Stat as stat_now
                    from a4m.tcard c,
                        (select  Pan as pan2, Mbr, substr(Eventkey,1,1) stat, EVENTDATE as log_event_date
                            from (select l.Pan, l.MBR , l.Eventkey, EVENTDATE,
                                        dense_rank() over (partition by l.Pan, l.Mbr order by  l.EVENTDATE, l.recid)  as FirstChange
                                from a4m.tCardLog l
                                where l.branch = 1 and l.eventtype = 5 and l.EVENTDATE > TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY  HH24:MI:SS'))
                            where FirstChange = 1) tab
                    where c.branch = 1
                    and c.orderdate <=TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY  HH24:MI:SS')
                    and (c.closedate >=  TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY  HH24:MI:SS') or  c.closedate is null)
                    and tab.Pan2 (+) = c.Pan
                    and tab.mbr(+) = c.Mbr
                    and nvl(tab.Stat,c.Crd_Stat) = '1'
)
--Identifies user that has plastic card
,GET_PLASTICT_CARD AS(
    select
    count(*) AS TOTAL_CARD,ca.IDCLIENT
    FROM GET_ACTIVE_CARDS_BEFORE_CUTOFF ca
    inner JOIN a4m.treferencecardproduct tr ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    where   tr.VIRTUAL !=1
    and CA.CRD_STAT = '1'
    and tr.prefix not in ('412778', '518352')
    group by ca.IDCLIENT HAVING COUNT(*)>=1
)
,GET_CARD_DATA_VIRTUAl  AS(
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        -- MODIFIED: Added a fallback to tcardcns (channel 1) for missing phone numbers
        NVL(
            nvl(nvl(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        -- MODIFIED: Added a fallback to tcardcns (channel 3) for missing emails
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    LEFT JOIN a4m.treferencecardproduct tr ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    where  active_filter.CRD_STAT = '1' -- active only
    and tr.VIRTUAL =1
    AND ca.IDCLIENT NOT IN(SELECT IDCLIENT FROM GET_PLASTICT_CARD)
)

select
    c.IDCLIENT,
    c.CIF ,
    cns.ADDRESS as APP_ID,
    listagg(distinct c.pan, '; ') AS pan,
    listagg(distinct c.Phone_number, ';')  Phone_number,
    listagg(distinct c.EMAIL, ';' ) email
from a4m.tcardcns cns
    join GET_CARD_DATA_VIRTUAl c on cns.branch = c.branch and cns.pan = c.pan and cns.mbr = c.mbr
where cns.channel = 5
group by c.cif, c.IDCLIENT, cns.ADDRESS
```

this is example how we get card before cut off date 4 is visa 5 is mc
and this how we get transaction 
select pan,amount from ttlg t
where 1 =1 
and t.time >= to_date('01-08-2025 00:00:00','dd-mm-yyyy HH24:MI:SS')
        and t.time <= to_date('31-10-2025 23:59:59','dd-mm-yyyy HH24:MI:SS') +(23/24)+(59/1440)+(59/86400)

can u write code follow this requirement 

High-spender  Mastercard virtual cardholders
*  Mastercard virtual cardholders
* Make purchase from $300 or above in total with the virtual card in a period of three months (August, September, October 2025)
* Active Mastercard user only.

### Claude

Based on your requirements, here's the SQL code to identify high-spender Mastercard virtual cardholders:

```plsql
WITH

-- This CTE identifies specific cards (Pan, Mbr) that were "active" (status '1')
-- at any point on or before '14/07/2025 23:59:59', based on tCardLog or tcard fallback.
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    SELECT c.Pan, c.Mbr, c.IDCLIENT, c.cardproduct, c.branch, 
           NVL(tab.stat, c.CRD_STAT) CRD_STAT,
           tab.log_event_date, c.UPDATEDATE, c.Crd_Stat as stat_now
    FROM a4m.tcard c,
        (SELECT Pan as pan2, Mbr, SUBSTR(Eventkey,1,1) stat, EVENTDATE as log_event_date
         FROM (SELECT l.Pan, l.MBR, l.Eventkey, EVENTDATE,
                      DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE, l.recid) as FirstChange
               FROM a4m.tCardLog l
               WHERE l.branch = 1 
                 AND l.eventtype = 5 
                 AND l.EVENTDATE > TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY HH24:MI:SS'))
         WHERE FirstChange = 1) tab
    WHERE c.branch = 1
      AND c.orderdate <= TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (c.closedate >= TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR c.closedate IS NULL)
      AND tab.Pan2(+) = c.Pan
      AND tab.mbr(+) = c.Mbr
      AND NVL(tab.Stat, c.Crd_Stat) = '1'
),

-- Identifies users that have plastic card (to exclude them)
GET_PLASTIC_CARD AS (
    SELECT COUNT(*) AS TOTAL_CARD, ca.IDCLIENT
    FROM GET_ACTIVE_CARDS_BEFORE_CUTOFF ca
    INNER JOIN a4m.treferencecardproduct tr ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE tr.VIRTUAL != 1
      AND ca.CRD_STAT = '1'
      AND tr.prefix NOT IN ('412778', '518352')
    GROUP BY ca.IDCLIENT 
    HAVING COUNT(*) >= 1
),

-- Get Mastercard virtual cards only
GET_MASTERCARD_VIRTUAL AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE active_filter.CRD_STAT = '1' -- active only
      AND tr.VIRTUAL = 1
      AND tr.prefix LIKE '5%' -- Mastercard prefix (starts with 5)
      AND ca.IDCLIENT NOT IN (SELECT IDCLIENT FROM GET_PLASTIC_CARD)
),

-- Calculate total spending for Aug-Oct 2025
GET_SPENDING_DATA AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_MASTERCARD_VIRTUAL mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
    HAVING SUM(t.amount) >= 300 -- $300 or above in total
)

-- Final result: High-spender Mastercard virtual cardholders
SELECT
    c.IDCLIENT,
    c.CIF,
    cns.ADDRESS AS APP_ID,
    LISTAGG(DISTINCT c.pan, '; ') WITHIN GROUP (ORDER BY c.pan) AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ') WITHIN GROUP (ORDER BY c.Phone_number) AS Phone_number,
    LISTAGG(DISTINCT c.EMAIL, '; ') WITHIN GROUP (ORDER BY c.EMAIL) AS email,
    MAX(s.total_spending) AS total_spending_aug_oct
FROM a4m.tcardcns cns
JOIN GET_MASTERCARD_VIRTUAL c ON cns.branch = c.branch AND cns.pan = c.pan AND cns.mbr = c.mbr
JOIN GET_SPENDING_DATA s ON c.pan = s.pan
WHERE cns.channel = 5
GROUP BY c.CIF, c.IDCLIENT, cns.ADDRESS
ORDER BY total_spending_aug_oct DESC
```

**Key changes made:**

1. **Mastercard filter**: Added `tr.prefix LIKE '5%'` to filter only Mastercard cards (Mastercard BINs start with 5)

2. **Virtual card filter**: Kept `tr.VIRTUAL = 1` to ensure only virtual cards

3. **Active cards**: Using cards from `GET_ACTIVE_CARDS_BEFORE_CUTOFF` with `CRD_STAT = '1'`

4. **Spending calculation**: Created `GET_SPENDING_DATA` CTE that:
   - Joins transactions with Mastercard virtual cards
   - Filters transactions from Aug 1 - Oct 31, 2025
   - Sums total spending per card
   - Filters for cards with >= $300 total spending

5. **Final output**: Shows only cardholders who meet all criteria, including their total spending amount

The query will return high-spending Mastercard virtual cardholders who spent $300+ during the three-month period.

### You

but the problem is cut off date base on their requirement out cut off date is not that date
they say Active Mastercard user only.

### Claude

You're right! The cutoff date should be based on the requirement period. Since they want "Active Mastercard user only" during August-October 2025, we need to check if the card was active during that transaction period, not the fixed '14/07/2025' date.

Here's the corrected code:

```plsql
WITH

-- Identifies users that have plastic card (to exclude them)
GET_PLASTIC_CARD AS (
    SELECT COUNT(*) AS TOTAL_CARD, ca.IDCLIENT
    FROM a4m.tcard ca
    INNER JOIN a4m.treferencecardproduct tr ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE ca.branch = 1
      AND tr.VIRTUAL != 1
      AND ca.CRD_STAT = '1'
      AND tr.prefix NOT IN ('412778', '518352')
      -- Active during the transaction period
      AND ca.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (ca.closedate >= TO_DATE('01-08-2025 00:00:00','DD/MM/YYYY HH24:MI:SS') OR ca.closedate IS NULL)
    GROUP BY ca.IDCLIENT 
    HAVING COUNT(*) >= 1
),

-- Get active Mastercard virtual cards during Aug-Oct 2025
GET_ACTIVE_MC_VIRTUAL AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type,
        NVL(
            (SELECT SUBSTR(log_stat.Eventkey, 1, 1)
             FROM (SELECT l.Pan, l.MBR, l.Eventkey, l.EVENTDATE,
                          DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE DESC, l.recid DESC) as LastChange
                   FROM a4m.tCardLog l
                   WHERE l.branch = 1 
                     AND l.eventtype = 5 
                     AND l.EVENTDATE <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
                     AND l.Pan = ca.Pan
                     AND l.Mbr = ca.Mbr) log_stat
             WHERE log_stat.LastChange = 1),
            ca.CRD_STAT
        ) AS card_status
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE ca.branch = 1
      AND tr.VIRTUAL = 1
      AND tr.prefix LIKE '5%' -- Mastercard only
      -- Card must be ordered before or during the period
      AND ca.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      -- Card must not be closed before the period starts, or not closed at all
      AND (ca.closedate >= TO_DATE('01-08-2025 00:00:00','DD/MM/YYYY HH24:MI:SS') OR ca.closedate IS NULL)
      AND ca.IDCLIENT NOT IN (SELECT IDCLIENT FROM GET_PLASTIC_CARD)
),

-- Filter only active cards (status '1')
GET_ACTIVE_MC_VIRTUAL_FILTERED AS (
    SELECT *
    FROM GET_ACTIVE_MC_VIRTUAL
    WHERE card_status = '1'
),

-- Calculate total spending for Aug-Oct 2025
GET_SPENDING_DATA AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_ACTIVE_MC_VIRTUAL_FILTERED mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
    HAVING SUM(t.amount) >= 300 -- $300 or above in total
)

-- Final result: High-spender Mastercard virtual cardholders
SELECT
    c.IDCLIENT,
    c.CIF,
    cns.ADDRESS AS APP_ID,
    LISTAGG(DISTINCT c.pan, '; ') WITHIN GROUP (ORDER BY c.pan) AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ') WITHIN GROUP (ORDER BY c.Phone_number) AS Phone_number,
    LISTAGG(DISTINCT c.EMAIL, '; ') WITHIN GROUP (ORDER BY c.EMAIL) AS email,
    MAX(s.total_spending) AS total_spending_aug_oct
FROM a4m.tcardcns cns
JOIN GET_ACTIVE_MC_VIRTUAL_FILTERED c ON cns.branch = c.branch AND cns.pan = c.pan AND cns.mbr = c.mbr
JOIN GET_SPENDING_DATA s ON c.pan = s.pan
WHERE cns.channel = 5
GROUP BY c.CIF, c.IDCLIENT, cns.ADDRESS
ORDER BY total_spending_aug_oct DESC
```

**Key changes:**

1. **Dynamic cutoff date**: Changed to check card status at **31-10-2025 23:59:59** (end of the transaction period)

2. **Active during period**: Cards must be:
   - Ordered on or before 31-10-2025
   - Either not closed OR closed on or after 01-08-2025

3. **Card status check**: Uses the last status change from `tCardLog` on or before 31-10-2025, or falls back to current `CRD_STAT`

4. **Active filter**: Only includes cards with status '1' (active) during the Aug-Oct 2025 period

This ensures we're capturing Mastercard users who were **actually active** during the August-October 2025 period when they made their purchases.

### You

its still not correct since the transaction is up to October then cut off date shall be 31 October right

### Claude

You're absolutely correct! If transactions are up to October 31, 2025, then the cutoff date should be **31 October 2025**. Let me fix the code to use the correct cutoff date throughout:

```plsql
WITH

-- Identifies users that have plastic card (to exclude them)
GET_PLASTIC_CARD AS (
    SELECT COUNT(*) AS TOTAL_CARD, ca.IDCLIENT
    FROM a4m.tcard ca
    INNER JOIN a4m.treferencecardproduct tr ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE ca.branch = 1
      AND tr.VIRTUAL != 1
      AND tr.prefix NOT IN ('412778', '518352')
      -- Active at cutoff date: 31 October 2025
      AND ca.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (ca.closedate >= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR ca.closedate IS NULL)
    GROUP BY ca.IDCLIENT 
    HAVING COUNT(*) >= 1
),

-- Get card status at cutoff date (31 October 2025)
GET_CARD_STATUS_AT_CUTOFF AS (
    SELECT 
        c.Pan, 
        c.Mbr, 
        c.IDCLIENT, 
        c.cardproduct, 
        c.branch, 
        NVL(tab.stat, c.CRD_STAT) AS CRD_STAT,
        tab.log_event_date, 
        c.UPDATEDATE, 
        c.Crd_Stat AS stat_now
    FROM a4m.tcard c,
        (SELECT Pan AS pan2, Mbr, SUBSTR(Eventkey,1,1) stat, EVENTDATE AS log_event_date
         FROM (SELECT l.Pan, l.MBR, l.Eventkey, EVENTDATE,
                      DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE DESC, l.recid DESC) AS LastChange
               FROM a4m.tCardLog l
               WHERE l.branch = 1 
                 AND l.eventtype = 5 
                 AND l.EVENTDATE <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS'))
         WHERE LastChange = 1) tab
    WHERE c.branch = 1
      AND c.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (c.closedate >= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR c.closedate IS NULL)
      AND tab.Pan2(+) = c.Pan
      AND tab.mbr(+) = c.Mbr
      AND NVL(tab.Stat, c.Crd_Stat) = '1' -- Active status
),

-- Get active Mastercard virtual cards at cutoff date
GET_ACTIVE_MC_VIRTUAL AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_CARD_STATUS_AT_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE active_filter.CRD_STAT = '1' -- Active at cutoff date
      AND tr.VIRTUAL = 1
      AND tr.prefix LIKE '5%' -- Mastercard only
      AND ca.IDCLIENT NOT IN (SELECT IDCLIENT FROM GET_PLASTIC_CARD)
),

-- Calculate total spending for Aug-Oct 2025
GET_SPENDING_DATA AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_ACTIVE_MC_VIRTUAL mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
    HAVING SUM(t.amount) >= 300 -- $300 or above in total
)

-- Final result: High-spender Mastercard virtual cardholders
SELECT
    c.IDCLIENT,
    c.CIF,
    cns.ADDRESS AS APP_ID,
    LISTAGG(DISTINCT c.pan, '; ') WITHIN GROUP (ORDER BY c.pan) AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ') WITHIN GROUP (ORDER BY c.Phone_number) AS Phone_number,
    LISTAGG(DISTINCT c.EMAIL, '; ') WITHIN GROUP (ORDER BY c.EMAIL) AS email,
    MAX(s.total_spending) AS total_spending_aug_oct
FROM a4m.tcardcns cns
JOIN GET_ACTIVE_MC_VIRTUAL c ON cns.branch = c.branch AND cns.pan = c.pan AND cns.mbr = c.mbr
JOIN GET_SPENDING_DATA s ON c.pan = s.pan
WHERE cns.channel = 5
GROUP BY c.CIF, c.IDCLIENT, cns.ADDRESS
ORDER BY total_spending_aug_oct DESC
```

**Key corrections:**

1. **Cutoff date = 31 October 2025** throughout all CTEs
2. **GET_CARD_STATUS_AT_CUTOFF**: Uses the last card status change on or before **31-10-2025 23:59:59**
3. **Plastic card check**: Uses **31-10-2025** as the cutoff date
4. **Active status**: Cards must have status '1' (active) as of **31 October 2025**

This now correctly identifies Mastercard virtual cardholders who were **active on 31 October 2025** and spent $300+ during August-October 2025.

### You

```plsql
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    select c.Pan, c.Mbr, c.IDCLIENT,c.cardproduct,c.branch,nvl(tab.stat, c.CRD_STAT) CRD_STAT,
        tab.log_event_date,c.UPDATEDATE,c.Crd_Stat as stat_now
                    from a4m.tcard c,
                        (select  Pan as pan2, Mbr, substr(Eventkey,1,1) stat, EVENTDATE as log_event_date
                            from (select l.Pan, l.MBR , l.Eventkey, EVENTDATE,
                                        dense_rank() over (partition by l.Pan, l.Mbr order by  l.EVENTDATE, l.recid)  as FirstChange
                                from a4m.tCardLog l
                                where l.branch = 1 and l.eventtype = 5 and l.EVENTDATE > TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY  HH24:MI:SS'))
                            where FirstChange = 1) tab
                    where c.branch = 1
                    and c.orderdate <=TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY  HH24:MI:SS')
                    and (c.closedate >=  TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY  HH24:MI:SS') or  c.closedate is null)
                    and tab.Pan2 (+) = c.Pan
                    and tab.mbr(+) = c.Mbr
                    and nvl(tab.Stat,c.Crd_Stat) = '1'
)
```

please use this logic for cutt off date

### Claude

You're right! Let me use that exact logic for the cutoff date. Here's the corrected code:

```plsql
WITH

-- Get card status at cutoff date (31 October 2025) using the original logic
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    SELECT c.Pan, c.Mbr, c.IDCLIENT, c.cardproduct, c.branch, 
           NVL(tab.stat, c.CRD_STAT) CRD_STAT,
           tab.log_event_date, c.UPDATEDATE, c.Crd_Stat AS stat_now
    FROM a4m.tcard c,
        (SELECT Pan AS pan2, Mbr, SUBSTR(Eventkey,1,1) stat, EVENTDATE AS log_event_date
         FROM (SELECT l.Pan, l.MBR, l.Eventkey, EVENTDATE,
                      DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE, l.recid) AS FirstChange
               FROM a4m.tCardLog l
               WHERE l.branch = 1 
                 AND l.eventtype = 5 
                 AND l.EVENTDATE > TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS'))
         WHERE FirstChange = 1) tab
    WHERE c.branch = 1
      AND c.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (c.closedate >= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR c.closedate IS NULL)
      AND tab.Pan2(+) = c.Pan
      AND tab.mbr(+) = c.Mbr
      AND NVL(tab.Stat, c.Crd_Stat) = '1'
),

-- Identifies users that have plastic card (to exclude them)
GET_PLASTIC_CARD AS (
    SELECT COUNT(*) AS TOTAL_CARD, ca.IDCLIENT
    FROM GET_ACTIVE_CARDS_BEFORE_CUTOFF ca
    INNER JOIN a4m.treferencecardproduct tr ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE tr.VIRTUAL != 1
      AND ca.CRD_STAT = '1'
      AND tr.prefix NOT IN ('412778', '518352')
    GROUP BY ca.IDCLIENT 
    HAVING COUNT(*) >= 1
),

-- Get active Mastercard virtual cards at cutoff date
GET_ACTIVE_MC_VIRTUAL AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE active_filter.CRD_STAT = '1' -- Active at cutoff date
      AND tr.VIRTUAL = 1
      AND tr.prefix LIKE '5%' -- Mastercard only (prefix starts with 5)
      AND ca.IDCLIENT NOT IN (SELECT IDCLIENT FROM GET_PLASTIC_CARD)
),

-- Calculate total spending for Aug-Oct 2025
GET_SPENDING_DATA AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_ACTIVE_MC_VIRTUAL mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
    HAVING SUM(t.amount) >= 300 -- $300 or above in total
)

-- Final result: High-spender Mastercard virtual cardholders
SELECT
    c.IDCLIENT,
    c.CIF,
    cns.ADDRESS AS APP_ID,
    LISTAGG(DISTINCT c.pan, '; ') WITHIN GROUP (ORDER BY c.pan) AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ') WITHIN GROUP (ORDER BY c.Phone_number) AS Phone_number,
    LISTAGG(DISTINCT c.EMAIL, '; ') WITHIN GROUP (ORDER BY c.EMAIL) AS email,
    MAX(s.total_spending) AS total_spending_aug_oct
FROM a4m.tcardcns cns
JOIN GET_ACTIVE_MC_VIRTUAL c ON cns.branch = c.branch AND cns.pan = c.pan AND cns.mbr = c.mbr
JOIN GET_SPENDING_DATA s ON c.pan = s.pan
WHERE cns.channel = 5
GROUP BY c.CIF, c.IDCLIENT, cns.ADDRESS
ORDER BY total_spending_aug_oct DESC
```

**Key changes:**

1. **Used the exact same logic** from your original `GET_ACTIVE_CARDS_BEFORE_CUTOFF` CTE
2. **Changed cutoff date to 31-10-2025** (end of transaction period) instead of 14-07-2025
3. The logic looks for the **first status change AFTER** the cutoff date, and if none exists, uses the current card status
4. Only includes cards that were:
   - Ordered on or before 31-10-2025
   - Either not closed OR closed on or after 31-10-2025
   - Had status '1' (active) at the cutoff date

This ensures consistency with your original card status logic while using the correct cutoff date for this requirement.

### You

WITH
-- Get card status at cutoff date (31 October 2025) using the original logic
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    SELECT c.Pan, c.Mbr, c.IDCLIENT, c.cardproduct, c.branch, 
           NVL(tab.stat, c.CRD_STAT) CRD_STAT,
           tab.log_event_date, c.UPDATEDATE, c.Crd_Stat AS stat_now
    FROM a4m.tcard c,
        (SELECT Pan AS pan2, Mbr, SUBSTR(Eventkey,1,1) stat, EVENTDATE AS log_event_date
         FROM (SELECT l.Pan, l.MBR, l.Eventkey, EVENTDATE,
                      DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE, l.recid) AS FirstChange
               FROM a4m.tCardLog l
               WHERE l.branch = 1 
                 AND l.eventtype = 5 
                 AND l.EVENTDATE > TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS'))
         WHERE FirstChange = 1) tab
    WHERE c.branch = 1
      AND c.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (c.closedate >= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR c.closedate IS NULL)
      AND tab.Pan2(+) = c.Pan
      AND tab.mbr(+) = c.Mbr
      AND NVL(tab.Stat, c.Crd_Stat) = '1'
),
-- Get active Mastercard virtual cards at cutoff date
GET_ACTIVE_MC_VIRTUAL AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type,
        p.COUNTRYRES
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE active_filter.CRD_STAT = '1' -- Active at cutoff date
      AND tr.VIRTUAL = 1
      AND tr.prefix LIKE '5%' -- Mastercard only (prefix starts with 5)
),
-- Calculate total spending for Aug-Oct 2025
GET_SPENDING_DATA AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_ACTIVE_MC_VIRTUAL mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
    HAVING SUM(t.amount) >= 300 -- $300 or above in total
)
-- Final result: High-spender Mastercard virtual cardholders
SELECT
    c.IDCLIENT,
    c.CIF,
    LISTAGG(DISTINCT c.nameoncard, '; ')  AS NAME,
    LISTAGG(DISTINCT c.pan, '; ')  AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ')  AS Phone_number,
    tr.name as NATIONALITY,
    LISTAGG(DISTINCT c.Card_Type, '; ') AS CARDPRODUCT,
    LISTAGG(DISTINCT c.EMAIL, '; ') AS email,
    MAX(s.total_spending) AS total_spending
FROM GET_ACTIVE_MC_VIRTUAL c 
JOIN GET_SPENDING_DATA s ON c.pan = s.pan
LEFT JOIN a4m.tReferenceCountry tr on tr.code = c.COUNTRYRES
GROUP BY c.CIF, c.IDCLIENT,tr.name

here is new update code since we dont need virtual only user we remove GET_PLASTIC_CARD

### Claude

Good update! You've removed the plastic card exclusion and simplified the query. Here's the cleaned-up final version with proper formatting:

```plsql
WITH
-- Get card status at cutoff date (31 October 2025) using the original logic
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    SELECT c.Pan, c.Mbr, c.IDCLIENT, c.cardproduct, c.branch, 
           NVL(tab.stat, c.CRD_STAT) CRD_STAT,
           tab.log_event_date, c.UPDATEDATE, c.Crd_Stat AS stat_now
    FROM a4m.tcard c,
        (SELECT Pan AS pan2, Mbr, SUBSTR(Eventkey,1,1) stat, EVENTDATE AS log_event_date
         FROM (SELECT l.Pan, l.MBR, l.Eventkey, EVENTDATE,
                      DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE, l.recid) AS FirstChange
               FROM a4m.tCardLog l
               WHERE l.branch = 1 
                 AND l.eventtype = 5 
                 AND l.EVENTDATE > TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS'))
         WHERE FirstChange = 1) tab
    WHERE c.branch = 1
      AND c.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (c.closedate >= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR c.closedate IS NULL)
      AND tab.Pan2(+) = c.Pan
      AND tab.mbr(+) = c.Mbr
      AND NVL(tab.Stat, c.Crd_Stat) = '1'
),

-- Get active Mastercard virtual cards at cutoff date
GET_ACTIVE_MC_VIRTUAL AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type,
        p.COUNTRYRES
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE active_filter.CRD_STAT = '1' -- Active at cutoff date
      AND tr.VIRTUAL = 1
      AND tr.prefix LIKE '5%' -- Mastercard only (prefix starts with 5)
),

-- Calculate total spending for Aug-Oct 2025
GET_SPENDING_DATA AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_ACTIVE_MC_VIRTUAL mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
    HAVING SUM(t.amount) >= 300 -- $300 or above in total
)

-- Final result: High-spender Mastercard virtual cardholders
SELECT
    c.IDCLIENT,
    c.CIF,
    LISTAGG(DISTINCT c.nameoncard, '; ') WITHIN GROUP (ORDER BY c.nameoncard) AS NAME,
    LISTAGG(DISTINCT c.pan, '; ') WITHIN GROUP (ORDER BY c.pan) AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ') WITHIN GROUP (ORDER BY c.Phone_number) AS Phone_number,
    tr.name AS NATIONALITY,
    LISTAGG(DISTINCT c.Card_Type, '; ') WITHIN GROUP (ORDER BY c.Card_Type) AS CARDPRODUCT,
    LISTAGG(DISTINCT c.EMAIL, '; ') WITHIN GROUP (ORDER BY c.EMAIL) AS email,
    MAX(s.total_spending) AS total_spending
FROM GET_ACTIVE_MC_VIRTUAL c 
JOIN GET_SPENDING_DATA s ON c.pan = s.pan
LEFT JOIN a4m.tReferenceCountry tr ON tr.code = c.COUNTRYRES
GROUP BY c.CIF, c.IDCLIENT, tr.name
ORDER BY total_spending DESC
```

**Summary of changes made:**
1. ✅ Removed `GET_PLASTIC_CARD` CTE - no longer excluding users with plastic cards
2. ✅ Added `COUNTRYRES` field for nationality lookup
3. ✅ Added `WITHIN GROUP (ORDER BY ...)` clauses to `LISTAGG` for deterministic ordering
4. ✅ Changed nationality lookup from `cns.ADDRESS AS APP_ID` to `tr.name AS NATIONALITY`
5. ✅ Removed `cns.channel = 5` filter since we're not using `tcardcns` anymore
6. ✅ Added `ORDER BY total_spending DESC` to show highest spenders first

The query now identifies all Mastercard virtual cardholders (regardless of whether they have plastic cards) who were active on 31 October 2025 and spent $300+ during August-October 2025.

### You

select * from treferencecardproduct rf
left JOIN A4M.TUP$1$#3$ tu ON rf.OBJECTUID = tu.UP$OWNERID
where JSON_VALUE(tu.card_type,'$.INFO.CARDTYPE')!='J'
;

this code above we can exclude card that is platinum 

and here is there other requirement 

*  Mastercard cardholder who use  Mastercard plastic
* Purchase from $200 or above per month in August, September and October 2025.
* Active Mastercard card user only, and exclude  Mastercard Platinum cardholder

### Claude

Perfect! Now I understand. Here's the code for the second requirement - Mastercard plastic cardholders (excluding Platinum):

```plsql
WITH
-- Get card status at cutoff date (31 October 2025)
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    SELECT c.Pan, c.Mbr, c.IDCLIENT, c.cardproduct, c.branch, 
           NVL(tab.stat, c.CRD_STAT) CRD_STAT,
           tab.log_event_date, c.UPDATEDATE, c.Crd_Stat AS stat_now
    FROM a4m.tcard c,
        (SELECT Pan AS pan2, Mbr, SUBSTR(Eventkey,1,1) stat, EVENTDATE AS log_event_date
         FROM (SELECT l.Pan, l.MBR, l.Eventkey, EVENTDATE,
                      DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE, l.recid) AS FirstChange
               FROM a4m.tCardLog l
               WHERE l.branch = 1 
                 AND l.eventtype = 5 
                 AND l.EVENTDATE > TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS'))
         WHERE FirstChange = 1) tab
    WHERE c.branch = 1
      AND c.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (c.closedate >= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR c.closedate IS NULL)
      AND tab.Pan2(+) = c.Pan
      AND tab.mbr(+) = c.Mbr
      AND NVL(tab.Stat, c.Crd_Stat) = '1'
),

-- Get active Mastercard plastic cards (excluding Platinum)
GET_ACTIVE_MC_PLASTIC AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type,
        p.COUNTRYRES
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    LEFT JOIN A4M.TUP$1$#3$ tu ON tr.OBJECTUID = tu.UP$OWNERID
    WHERE active_filter.CRD_STAT = '1' -- Active at cutoff date
      AND tr.VIRTUAL != 1 -- Plastic cards only
      AND tr.prefix LIKE '5%' -- Mastercard only (prefix starts with 5)
      AND tr.prefix NOT IN ('412778', '518352') -- Exclude specific prefixes
      AND JSON_VALUE(tu.card_type,'$.INFO.CARDTYPE') != 'J' -- Exclude Platinum cards
),

-- Calculate monthly spending for Aug, Sep, Oct 2025
GET_MONTHLY_SPENDING AS (
    SELECT 
        t.pan,
        TO_CHAR(t.time, 'YYYY-MM') AS spending_month,
        SUM(t.amount) AS monthly_spending
    FROM a4m.ttlg t
    INNER JOIN GET_ACTIVE_MC_PLASTIC mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan, TO_CHAR(t.time, 'YYYY-MM')
),

-- Filter cards that spent $200+ in ALL three months
GET_QUALIFIED_CARDS AS (
    SELECT pan
    FROM GET_MONTHLY_SPENDING
    WHERE monthly_spending >= 200
    GROUP BY pan
    HAVING COUNT(DISTINCT spending_month) = 3 -- Must have spending in all 3 months
),

-- Get total spending for summary
GET_TOTAL_SPENDING AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_QUALIFIED_CARDS qc ON t.pan = qc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
)

-- Final result: Mastercard plastic cardholders with $200+ per month
SELECT
    c.IDCLIENT,
    c.CIF,
    LISTAGG(DISTINCT c.nameoncard, '; ') WITHIN GROUP (ORDER BY c.nameoncard) AS NAME,
    LISTAGG(DISTINCT c.pan, '; ') WITHIN GROUP (ORDER BY c.pan) AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ') WITHIN GROUP (ORDER BY c.Phone_number) AS Phone_number,
    tr.name AS NATIONALITY,
    LISTAGG(DISTINCT c.Card_Type, '; ') WITHIN GROUP (ORDER BY c.Card_Type) AS CARDPRODUCT,
    LISTAGG(DISTINCT c.EMAIL, '; ') WITHIN GROUP (ORDER BY c.EMAIL) AS email,
    MAX(s.total_spending) AS total_spending
FROM GET_ACTIVE_MC_PLASTIC c 
JOIN GET_QUALIFIED_CARDS qc ON c.pan = qc.pan
JOIN GET_TOTAL_SPENDING s ON c.pan = s.pan
LEFT JOIN a4m.tReferenceCountry tr ON tr.code = c.COUNTRYRES
GROUP BY c.CIF, c.IDCLIENT, tr.name
ORDER BY total_spending DESC
```

**Key differences from the virtual card query:**

1. **Plastic cards only**: `tr.VIRTUAL != 1` instead of `tr.VIRTUAL = 1`
2. **Exclude Platinum**: Added join to `TUP$1$#3$` and filter `JSON_VALUE(tu.card_type,'$.INFO.CARDTYPE') != 'J'`
3. **Monthly spending requirement**: 
   - `GET_MONTHLY_SPENDING` calculates spending per month
   - `GET_QUALIFIED_CARDS` ensures $200+ spending in **ALL 3 months** (August, September, October)
   - Uses `HAVING COUNT(DISTINCT spending_month) = 3` to ensure spending in all 3 months

This identifies Mastercard plastic cardholders (excluding Platinum) who spent at least $200 in each of the three months (August, September, and October 2025).

### You

look requirement again your code seem not correct they said per month 
Purchase from $200 or above per month in August, September and October 2025

### Claude

You're absolutely right! I misread it. "Per month" means they need to spend $200+ in **each individual month**, not necessarily all three months. Let me correct the code:

```plsql
WITH
-- Get card status at cutoff date (31 October 2025)
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    SELECT c.Pan, c.Mbr, c.IDCLIENT, c.cardproduct, c.branch, 
           NVL(tab.stat, c.CRD_STAT) CRD_STAT,
           tab.log_event_date, c.UPDATEDATE, c.Crd_Stat AS stat_now
    FROM a4m.tcard c,
        (SELECT Pan AS pan2, Mbr, SUBSTR(Eventkey,1,1) stat, EVENTDATE AS log_event_date
         FROM (SELECT l.Pan, l.MBR, l.Eventkey, EVENTDATE,
                      DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE, l.recid) AS FirstChange
               FROM a4m.tCardLog l
               WHERE l.branch = 1 
                 AND l.eventtype = 5 
                 AND l.EVENTDATE > TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS'))
         WHERE FirstChange = 1) tab
    WHERE c.branch = 1
      AND c.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (c.closedate >= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR c.closedate IS NULL)
      AND tab.Pan2(+) = c.Pan
      AND tab.mbr(+) = c.Mbr
      AND NVL(tab.Stat, c.Crd_Stat) = '1'
),

-- Get active Mastercard plastic cards (excluding Platinum)
GET_ACTIVE_MC_PLASTIC AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type,
        p.COUNTRYRES
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    LEFT JOIN A4M.TUP$1$#3$ tu ON tr.OBJECTUID = tu.UP$OWNERID
    WHERE active_filter.CRD_STAT = '1' -- Active at cutoff date
      AND tr.VIRTUAL != 1 -- Plastic cards only
      AND tr.prefix LIKE '5%' -- Mastercard only (prefix starts with 5)
      AND tr.prefix NOT IN ('412778', '518352') -- Exclude specific prefixes
      AND JSON_VALUE(tu.card_type,'$.INFO.CARDTYPE') != 'J' -- Exclude Platinum cards
),

-- Calculate monthly spending for Aug, Sep, Oct 2025
GET_MONTHLY_SPENDING AS (
    SELECT 
        t.pan,
        TO_CHAR(t.time, 'YYYY-MM') AS spending_month,
        SUM(t.amount) AS monthly_spending
    FROM a4m.ttlg t
    INNER JOIN GET_ACTIVE_MC_PLASTIC mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan, TO_CHAR(t.time, 'YYYY-MM')
    HAVING SUM(t.amount) >= 200 -- Each month must have $200+ spending
),

-- Filter cards that have at least one month with $200+ spending
GET_QUALIFIED_CARDS AS (
    SELECT DISTINCT pan
    FROM GET_MONTHLY_SPENDING
),

-- Get total spending for summary
GET_TOTAL_SPENDING AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_QUALIFIED_CARDS qc ON t.pan = qc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
)

-- Final result: Mastercard plastic cardholders with $200+ per month
SELECT
    c.IDCLIENT,
    c.CIF,
    LISTAGG(DISTINCT c.nameoncard, '; ') WITHIN GROUP (ORDER BY c.nameoncard) AS NAME,
    LISTAGG(DISTINCT c.pan, '; ') WITHIN GROUP (ORDER BY c.pan) AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ') WITHIN GROUP (ORDER BY c.Phone_number) AS Phone_number,
    tr.name AS NATIONALITY,
    LISTAGG(DISTINCT c.Card_Type, '; ') WITHIN GROUP (ORDER BY c.Card_Type) AS CARDPRODUCT,
    LISTAGG(DISTINCT c.EMAIL, '; ') WITHIN GROUP (ORDER BY c.EMAIL) AS email,
    MAX(s.total_spending) AS total_spending
FROM GET_ACTIVE_MC_PLASTIC c 
JOIN GET_QUALIFIED_CARDS qc ON c.pan = qc.pan
JOIN GET_TOTAL_SPENDING s ON c.pan = s.pan
LEFT JOIN a4m.tReferenceCountry tr ON tr.code = c.COUNTRYRES
GROUP BY c.CIF, c.IDCLIENT, tr.name
ORDER BY total_spending DESC
```

**Key correction:**

- **GET_MONTHLY_SPENDING**: Now filters with `HAVING SUM(t.amount) >= 200` to only include months where spending was $200+
- **GET_QUALIFIED_CARDS**: Simply gets distinct PANs that have at least one month with $200+ spending

So if a cardholder spent:
- August: $250 ✓ (qualifies)
- September: $50 ✗ (doesn't matter)
- October: $300 ✓ (qualifies)

They would be included because they spent $200+ **per month** in at least one of the months during the period.

### You

this new version not all 3 month combine each month is must be 200 or mre

### Claude

Ah, I understand now! They must spend $200+ in **EACH and EVERY month** (August AND September AND October). Let me correct it:

```plsql
WITH
-- Get card status at cutoff date (31 October 2025)
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    SELECT c.Pan, c.Mbr, c.IDCLIENT, c.cardproduct, c.branch, 
           NVL(tab.stat, c.CRD_STAT) CRD_STAT,
           tab.log_event_date, c.UPDATEDATE, c.Crd_Stat AS stat_now
    FROM a4m.tcard c,
        (SELECT Pan AS pan2, Mbr, SUBSTR(Eventkey,1,1) stat, EVENTDATE AS log_event_date
         FROM (SELECT l.Pan, l.MBR, l.Eventkey, EVENTDATE,
                      DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE, l.recid) AS FirstChange
               FROM a4m.tCardLog l
               WHERE l.branch = 1 
                 AND l.eventtype = 5 
                 AND l.EVENTDATE > TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS'))
         WHERE FirstChange = 1) tab
    WHERE c.branch = 1
      AND c.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (c.closedate >= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR c.closedate IS NULL)
      AND tab.Pan2(+) = c.Pan
      AND tab.mbr(+) = c.Mbr
      AND NVL(tab.Stat, c.Crd_Stat) = '1'
),

-- Get active Mastercard plastic cards (excluding Platinum)
GET_ACTIVE_MC_PLASTIC AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type,
        p.COUNTRYRES
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    LEFT JOIN A4M.TUP$1$#3$ tu ON tr.OBJECTUID = tu.UP$OWNERID
    WHERE active_filter.CRD_STAT = '1' -- Active at cutoff date
      AND tr.VIRTUAL != 1 -- Plastic cards only
      AND tr.prefix LIKE '5%' -- Mastercard only (prefix starts with 5)
      AND tr.prefix NOT IN ('412778', '518352') -- Exclude specific prefixes
      AND JSON_VALUE(tu.card_type,'$.INFO.CARDTYPE') != 'J' -- Exclude Platinum cards
),

-- Calculate monthly spending for Aug, Sep, Oct 2025
GET_MONTHLY_SPENDING AS (
    SELECT 
        t.pan,
        TO_CHAR(t.time, 'YYYY-MM') AS spending_month,
        SUM(t.amount) AS monthly_spending
    FROM a4m.ttlg t
    INNER JOIN GET_ACTIVE_MC_PLASTIC mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan, TO_CHAR(t.time, 'YYYY-MM')
),

-- Filter cards that spent $200+ in ALL three months
GET_QUALIFIED_CARDS AS (
    SELECT pan
    FROM GET_MONTHLY_SPENDING
    WHERE monthly_spending >= 200
    GROUP BY pan
    HAVING COUNT(DISTINCT spending_month) = 3 -- Must spend $200+ in all 3 months
),

-- Get total spending for summary
GET_TOTAL_SPENDING AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_QUALIFIED_CARDS qc ON t.pan = qc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
)

-- Final result: Mastercard plastic cardholders with $200+ in EACH month
SELECT
    c.IDCLIENT,
    c.CIF,
    LISTAGG(DISTINCT c.nameoncard, '; ') WITHIN GROUP (ORDER BY c.nameoncard) AS NAME,
    LISTAGG(DISTINCT c.pan, '; ') WITHIN GROUP (ORDER BY c.pan) AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ') WITHIN GROUP (ORDER BY c.Phone_number) AS Phone_number,
    tr.name AS NATIONALITY,
    LISTAGG(DISTINCT c.Card_Type, '; ') WITHIN GROUP (ORDER BY c.Card_Type) AS CARDPRODUCT,
    LISTAGG(DISTINCT c.EMAIL, '; ') WITHIN GROUP (ORDER BY c.EMAIL) AS email,
    MAX(s.total_spending) AS total_spending
FROM GET_ACTIVE_MC_PLASTIC c 
JOIN GET_QUALIFIED_CARDS qc ON c.pan = qc.pan
JOIN GET_TOTAL_SPENDING s ON c.pan = s.pan
LEFT JOIN a4m.tReferenceCountry tr ON tr.code = c.COUNTRYRES
GROUP BY c.CIF, c.IDCLIENT, tr.name
ORDER BY total_spending DESC
```

**Key logic in GET_QUALIFIED_CARDS:**
1. First filters months where spending >= $200
2. Then groups by PAN and requires `COUNT(DISTINCT spending_month) = 3`

This ensures:
- August 2025: $200+ ✓
- September 2025: $200+ ✓
- October 2025: $200+ ✓

All three months must have $200+ spending for the cardholder to qualify.

### You

i dont think our code is correct yet 

they to exclude  Mastercard Platinum cardholder

must exlude  holder who has active Platinum cardholder

but your code seem to exclude platinum card only

### Claude

You're absolutely right! The requirement is to exclude **cardholders** who have a Platinum card, not just exclude the Platinum cards themselves. We need to identify cardholders who have ANY active Platinum card and exclude them entirely.

Here's the corrected code:

```plsql
WITH
-- Get card status at cutoff date (31 October 2025)
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    SELECT c.Pan, c.Mbr, c.IDCLIENT, c.cardproduct, c.branch, 
           NVL(tab.stat, c.CRD_STAT) CRD_STAT,
           tab.log_event_date, c.UPDATEDATE, c.Crd_Stat AS stat_now
    FROM a4m.tcard c,
        (SELECT Pan AS pan2, Mbr, SUBSTR(Eventkey,1,1) stat, EVENTDATE AS log_event_date
         FROM (SELECT l.Pan, l.MBR, l.Eventkey, EVENTDATE,
                      DENSE_RANK() OVER (PARTITION BY l.Pan, l.Mbr ORDER BY l.EVENTDATE, l.recid) AS FirstChange
               FROM a4m.tCardLog l
               WHERE l.branch = 1 
                 AND l.eventtype = 5 
                 AND l.EVENTDATE > TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS'))
         WHERE FirstChange = 1) tab
    WHERE c.branch = 1
      AND c.orderdate <= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS')
      AND (c.closedate >= TO_DATE('31-10-2025 23:59:59','DD/MM/YYYY HH24:MI:SS') OR c.closedate IS NULL)
      AND tab.Pan2(+) = c.Pan
      AND tab.mbr(+) = c.Mbr
      AND NVL(tab.Stat, c.Crd_Stat) = '1'
),

-- Identify cardholders who have active Platinum cards
GET_PLATINUM_CARDHOLDERS AS (
    SELECT DISTINCT ca.IDCLIENT
    FROM a4m.tcard ca
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    LEFT JOIN A4M.TUP$1$#3$ tu ON tr.OBJECTUID = tu.UP$OWNERID
    WHERE active_filter.CRD_STAT = '1' -- Active at cutoff date
      AND JSON_VALUE(tu.card_type,'$.INFO.CARDTYPE') = 'J' -- Platinum cards
),

-- Get active Mastercard plastic cards (excluding cardholders with Platinum)
GET_ACTIVE_MC_PLASTIC AS (
    SELECT
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        NVL(
            NVL(NVL(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')),
                SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1,
                       INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)),
            (SELECT cns_phone.ADDRESS
             FROM a4m.tcardcns cns_phone
             WHERE cns_phone.branch = ca.branch
               AND cns_phone.pan = ca.pan
               AND cns_phone.mbr = ca.mbr
               AND cns_phone.channel = 1
               AND ROWNUM = 1)
        ) AS Phone_number,
        ca.pan,
        NVL(
            NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')),
            (SELECT cns_email.ADDRESS
             FROM a4m.tcardcns cns_email
             WHERE cns_email.branch = ca.branch
               AND cns_email.pan = ca.pan
               AND cns_email.mbr = ca.mbr
               AND cns_email.channel = 3
               AND ROWNUM = 1)
        ) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type,
        p.COUNTRYRES
    FROM a4m.tcard ca
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter 
        ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    INNER JOIN a4m.treferencecardproduct tr 
        ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    WHERE active_filter.CRD_STAT = '1' -- Active at cutoff date
      AND tr.VIRTUAL != 1 -- Plastic cards only
      AND tr.prefix LIKE '5%' -- Mastercard only (prefix starts with 5)
      AND tr.prefix NOT IN ('412778', '518352') -- Exclude specific prefixes
      AND ca.IDCLIENT NOT IN (SELECT IDCLIENT FROM GET_PLATINUM_CARDHOLDERS) -- Exclude Platinum cardholders
),

-- Calculate monthly spending for Aug, Sep, Oct 2025
GET_MONTHLY_SPENDING AS (
    SELECT 
        t.pan,
        TO_CHAR(t.time, 'YYYY-MM') AS spending_month,
        SUM(t.amount) AS monthly_spending
    FROM a4m.ttlg t
    INNER JOIN GET_ACTIVE_MC_PLASTIC mc ON t.pan = mc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan, TO_CHAR(t.time, 'YYYY-MM')
),

-- Filter cards that spent $200+ in ALL three months
GET_QUALIFIED_CARDS AS (
    SELECT pan
    FROM GET_MONTHLY_SPENDING
    WHERE monthly_spending >= 200
    GROUP BY pan
    HAVING COUNT(DISTINCT spending_month) = 3 -- Must spend $200+ in all 3 months
),

-- Get total spending for summary
GET_TOTAL_SPENDING AS (
    SELECT 
        t.pan,
        SUM(t.amount) AS total_spending
    FROM a4m.ttlg t
    INNER JOIN GET_QUALIFIED_CARDS qc ON t.pan = qc.pan
    WHERE t.time >= TO_DATE('01-08-2025 00:00:00','DD-MM-YYYY HH24:MI:SS')
      AND t.time <= TO_DATE('31-10-2025 23:59:59','DD-MM-YYYY HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    GROUP BY t.pan
)

-- Final result: Mastercard plastic cardholders with $200+ in EACH month
SELECT
    c.IDCLIENT,
    c.CIF,
    LISTAGG(DISTINCT c.nameoncard, '; ') WITHIN GROUP (ORDER BY c.nameoncard) AS NAME,
    LISTAGG(DISTINCT c.pan, '; ') WITHIN GROUP (ORDER BY c.pan) AS pan,
    LISTAGG(DISTINCT c.Phone_number, '; ') WITHIN GROUP (ORDER BY c.Phone_number) AS Phone_number,
    tr.name AS NATIONALITY,
    LISTAGG(DISTINCT c.Card_Type, '; ') WITHIN GROUP (ORDER BY c.Card_Type) AS CARDPRODUCT,
    LISTAGG(DISTINCT c.EMAIL, '; ') WITHIN GROUP (ORDER BY c.EMAIL) AS email,
    MAX(s.total_spending) AS total_spending
FROM GET_ACTIVE_MC_PLASTIC c 
JOIN GET_QUALIFIED_CARDS qc ON c.pan = qc.pan
JOIN GET_TOTAL_SPENDING s ON c.pan = s.pan
LEFT JOIN a4m.tReferenceCountry tr ON tr.code = c.COUNTRYRES
GROUP BY c.CIF, c.IDCLIENT, tr.name
ORDER BY total_spending DESC
```

**Key changes:**

1. **Added GET_PLATINUM_CARDHOLDERS CTE**: Identifies all IDCLIENTs who have ANY active Platinum card (where `JSON_VALUE(tu.card_type,'$.INFO.CARDTYPE') = 'J'`)

2. **Exclusion at cardholder level**: In `GET_ACTIVE_MC_PLASTIC`, added `AND ca.IDCLIENT NOT IN (SELECT IDCLIENT FROM GET_PLATINUM_CARDHOLDERS)`

This now correctly excludes the **entire cardholder** if they have any active Platinum card, not just the Platinum card itself.
