# Optimizing SQL Query for Reversals Transaction Report

- **Created:** 2025-01-14 08:24:43 UTC
- **Updated:** 2025-01-14 09:25:50 UTC
- **Messages:** 5

---

### You

with REVERSALS_TRX AS(
            SELECT T.REVREQUESTID
            FROM A4M.TTLG T
            where t.branch=1 
                and t.time >= to_date('01-06-2024 00:00:00','dd-mm-yyyy HH24:MI:SS')
                and t.time <= to_date('08-01-2025 23:59:59','dd-mm-yyyy HH24:MI:SS')+14
                and t.respcode = 1 
                AND T.TYPE = '420'    
                and t.authpsname ='ABOA' 
                and substr(t.pan,1,1)='4'
                and t.trancode IN (110,111,112,113,130) --purchase and pre-purchase
                AND T.TERMCLASS IN ('2','3')
                -- and t.poscondition not in ('2','5','7','90','91') ----E-Commerce
                and case when upper(t.termowner) like  '%EMIRATES-USD%' then 'y'
                        when upper(t.termowner) like  '%EMIRATES%' then 'y'
                        else 'others' end ='y'
)
,data_all as(
    select
        ROW_NUMBER() OVER (PARTITION BY t.id ORDER BY t.code) AS GET_ORDER,  
        t.fromacct as Account_number,
        t.pan,  
        t.time as transaction_date,
        (CASE WHEN t.currency=116 THEN t.amount/4000 ELSE t.amount END) AS Transaction_Value,
        t.currency, 
        t.type,
        t.termowner as terminal_owner,
        t.TERMRETAILERNAME,
        t.TERMCOUNTRY,
        t.termcity as location,
        t.termsic, 
        t.termname    
    from  a4m.ttlg t 
    inner join a4m.tcard ca on t.pan=ca.pan 
    where t.branch=1 
        and t.time >= to_date('01-06-2024 00:00:00','dd-mm-yyyy HH24:MI:SS')
        and t.time <= to_date('08-01-2025 23:59:59','dd-mm-yyyy HH24:MI:SS')
        and t.respcode = 1 
        and t.revrequestid is null 
        and t.authpsname ='ABOA'
        and substr(t.pan,1,1)='4'
        and t.trancode IN (110,111,112,113,130) --purchase and pre-purchase
        and t.type in (100,200)
        AND T.TERMCLASS IN ('2','3') -- E-Commerce and pos when purchase not withdraw remove 1
        -- and t.poscondition not in ('2','5','7','90','91') ----E-Commerce
        and case when upper(t.termowner) like  '%EMIRATES-USD%' then 'y'
                when upper(t.termowner) like  '%EMIRATES%' then 'y'
                else 'others' end ='y'
        AND ID NOT IN (SELECT REVREQUESTID FROM REVERSALS_TRX)  
)
select
 p.EXTERNALID as CIF,
    p.fio as name, 
    -- t.Account_number,
    -- SUBSTR(ca.PAN, 1, 6)||'******'||SUBSTR(ca.PAN,-4)AS CARD_NUMBER, 
    -- nvl(nvl(REPLACE (p.phone, '()', ''),REPLACE (p.mobilephone, '()', '')),SUBSTR(SUBSTR(ca.NAMEONCARD,INSTR(ca.NAMEONCARD, ';',1, 1)+1),1, INSTR(SUBSTR(ca.NAMEONCARD,INSTR(ca.NAMEONCARD, ';', 1, 1)+1), ';')-1)) as Phone_number, 
    t.transaction_date,
    t.Transaction_Value,
    t.type,
    tr.name as Card_Type,
    t.terminal_owner, 
    t.TERMRETAILERNAME,
    t.TERMCOUNTRY,
    t.location,
    t.termsic||'-'||mcc.name as MCC
from data_all t
inner join a4m.tcard ca on t.pan=ca.pan
LEFT JOIN a4m.tclientpersone p on ca.branch=p.branch and ca.IDCLIENT=p.IDCLIENT 
left join a4m.treferencecardproduct tr on ca.cardproduct=tr.code    
left join a4m.TREFERENCEMCC mcc on t.termsic=mcc.mcc
WHERE GET_ORDER=1 
    -- and  Transaction_Value>=100 
order by terminal_owner

please optimize the performance make sure its gave the same result

### Claude

I'll help optimize this query while maintaining the same results. Here are several optimizations I'd recommend:

<antThinking>This is a complex SQL query optimization that would benefit from being in an artifact as it's a complete rewrite of the code that could be reused or referenced later.</antThinking>

<antArtifact identifier="optimized-sql" type="application/vnd.ant.code" language="sql" title="Optimized SQL Query">
WITH REVERSALS_TRX AS (
    SELECT DISTINCT T.REVREQUESTID  -- Added DISTINCT to remove duplicates early
    FROM A4M.TTLG T
    WHERE t.branch = 1 
        AND t.time BETWEEN to_date('01-06-2024 00:00:00','dd-mm-yyyy HH24:MI:SS')
                      AND to_date('08-01-2025 23:59:59','dd-mm-yyyy HH24:MI:SS') + 14
        AND t.respcode = 1 
        AND T.TYPE = '420'    
        AND t.authpsname = 'ABOA' 
        AND t.pan LIKE '4%'  -- Changed substr to LIKE for better performance
        AND t.trancode IN (110,111,112,113,130)
        AND T.TERMCLASS IN ('2','3')
        AND UPPER(t.termowner) LIKE '%EMIRATES%'  -- Simplified CASE statement
),
filtered_transactions AS (
    -- Pre-filter transactions before joining
    SELECT 
        t.id,
        t.fromacct as Account_number,
        t.pan,  
        t.time as transaction_date,
        CASE WHEN t.currency = 116 THEN t.amount/4000 ELSE t.amount END AS Transaction_Value,
        t.currency, 
        t.type,
        t.termowner as terminal_owner,
        t.TERMRETAILERNAME,
        t.TERMCOUNTRY,
        t.termcity as location,
        t.termsic,
        t.termname,
        ROW_NUMBER() OVER (PARTITION BY t.id ORDER BY t.code) AS GET_ORDER
    FROM a4m.ttlg t 
    WHERE t.branch = 1 
        AND t.time BETWEEN to_date('01-06-2024 00:00:00','dd-mm-yyyy HH24:MI:SS')
                      AND to_date('08-01-2025 23:59:59','dd-mm-yyyy HH24:MI:SS')
        AND t.respcode = 1 
        AND t.revrequestid IS NULL 
        AND t.authpsname = 'ABOA'
        AND t.pan LIKE '4%'
        AND t.trancode IN (110,111,112,113,130)
        AND t.type IN (100,200)
        AND T.TERMCLASS IN ('2','3')
        AND UPPER(t.termowner) LIKE '%EMIRATES%'
),
final_transactions AS (
    -- Join with reversals check
    SELECT ft.*
    FROM filtered_transactions ft
    WHERE ft.id NOT IN (SELECT REVREQUESTID FROM REVERSALS_TRX)
        AND ft.GET_ORDER = 1
)
SELECT
    p.EXTERNALID as CIF,
    p.fio as name, 
    t.transaction_date,
    t.Transaction_Value,
    t.type,
    tr.name as Card_Type,
    t.terminal_owner, 
    t.TERMRETAILERNAME,
    t.TERMCOUNTRY,
    t.location,
    t.termsic || '-' || mcc.name as MCC
FROM final_transactions t
INNER JOIN a4m.tcard ca ON t.pan = ca.pan
LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT 
LEFT JOIN a4m.treferencecardproduct tr ON ca.cardproduct = tr.code    
LEFT JOIN a4m.TREFERENCEMCC mcc ON t.termsic = mcc.mcc
ORDER BY t.terminal_owner
</antArtifact>

Key optimizations made:

1. Added DISTINCT in REVERSALS_TRX to remove duplicates early
2. Changed date comparisons to use BETWEEN for better readability and potentially better optimization
3. Replaced substr(t.pan,1,1)='4' with t.pan LIKE '4%' which can use indexing better
4. Simplified the CASE statement for Emirates check to a single LIKE condition
5. Created a filtered_transactions CTE to reduce the dataset before joins
6. Moved the ROW_NUMBER() calculation earlier in the process
7. Added final_transactions CTE to handle the reversals check before joining with other tables
8. Removed commented-out conditions and selections for cleaner code

Additional recommendations for further optimization:

1. Ensure proper indexes exist on:
   - TTLG: (branch, time, respcode, authpsname, pan, trancode, termclass, termowner)
   - TCARD: (pan)
   - TCLIENTPERSONE: (branch, IDCLIENT)
   - TREFERENCECARDPRODUCT: (code)
   - TREFERENCEMCC: (mcc)

2. Consider partitioning the TTLG table by:
   - Date (if not already done)
   - Branch

3. If possible, add these index hints:
```sql
/*+ INDEX(t idx_ttlg_branch_time) */
```

4. Consider materializing frequently used subqueries if the data doesn't need to be real-time

Let me know if you'd like me to explain any of these optimizations in more detail or if you'd like to explore additional optimization strategies!

### You

Terminal owner is EMIRATES-USD, EMIRATES

### You

Terminal owner is EMIRATES-USD, EMIRATES

### You

Terminal owner is EMIRATES-USD, EMIRATES
