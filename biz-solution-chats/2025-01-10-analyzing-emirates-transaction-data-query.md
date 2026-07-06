# Analyzing Emirates Transaction Data Query

- **Created:** 2025-01-10 07:12:58 UTC
- **Updated:** 2025-01-10 07:21:00 UTC
- **Messages:** 4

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
                and case when lower(t.termowner) like  '%EMIRATES-USD%' then 'y'
                        when lower(t.termowner) like  '%EMIRATES%' then 'y'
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
        AND T.TERMCLASS IN ('2','3') -- E-Commerce and pos
        -- and t.poscondition not in ('2','5','7','90','91') ----E-Commerce
        and case when lower(t.termowner) like  '%EMIRATES-USD%' then 'y'
                when lower(t.termowner) like  '%EMIRATES%' then 'y'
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
    t.location,
    t.termsic||'-'||mcc.name as MCC
from data_all t
inner join a4m.tcard ca on t.pan=ca.pan
LEFT JOIN a4m.tclientpersone p on ca.branch=p.branch and ca.IDCLIENT=p.IDCLIENT 
left join a4m.treferencecardproduct tr on ca.cardproduct=tr.code    
left join a4m.TREFERENCEMCC mcc on t.termsic=mcc.mcc
WHERE GET_ORDER=1 
    and  Transaction_Value>=100 
order by terminal_owner

requirment 
I'd like to request your support for providing the raw data of ABA Visa purchase to Emirates. 
The purpose is to monitor the performance of campaign with Emirates.
The data criteria is as following: 
- Transaction period: 1 June 2024 - 08 January 2025
- Purchase and pre-purchase transaction with ABA Visa to Emirates
- Terminal owner: EMIRATES-USD, EMIRATES

does the query meet the requiremnt

### Claude

Let me analyze the query against the requirements step by step:

1. Transaction Period Check ✓
```sql
t.time >= to_date('01-06-2024 00:00:00','dd-mm-yyyy HH24:MI:SS')
and t.time <= to_date('08-01-2025 23:59:59','dd-mm-yyyy HH24:MI:SS')
```
This matches the required period from June 1, 2024 to January 8, 2025.

2. Purchase and Pre-purchase Transactions with ABA Visa ✓
```sql
and t.trancode IN (110,111,112,113,130) --purchase and pre-purchase
and substr(t.pan,1,1)='4' -- Visa cards (starting with 4)
and t.authpsname ='ABOA' -- ABA transactions
```

3. Emirates Terminal Owner Check ✓
```sql
case when lower(t.termowner) like  '%EMIRATES-USD%' then 'y'
     when lower(t.termowner) like  '%EMIRATES%' then 'y'
     else 'others' end ='y'
```

Additional Important Features in the Query:
- Excludes reversed transactions using the REVERSALS_TRX CTE
- Includes only successful transactions (respcode = 1)
- Retrieves customer information (CIF, name)
- Includes transaction details (date, value, terminal owner, location, MCC)
- Filters for transactions ≥ 100 (Transaction_Value>=100)

The query meets all the specified requirements. However, there are a few observations:

1. The query includes a GET_ORDER=1 filter, which means it only returns the first transaction for each ID. If you need ALL transactions during this period, you should remove this filter.

2. There's a filter for TERMCLASS IN ('2','3') which limits to E-Commerce and POS transactions. If you need ALL Emirates transactions regardless of terminal class, you might want to remove this restriction.

Would you like me to suggest any modifications based on these observations?

### You

CIF NAME TRANSACTION_DATE  TRANSACTION_VALUE_USD  CARD_TYPE TERMINAL_OWNER TERMRETAILERNAME TERMINAL_COUNTRY LOCATION MCC
this there required field does we met

### Claude

Let me analyze the required fields against the fields in the current query:

Required Fields vs Current Query:

1. CIF ✓
```sql
p.EXTERNALID as CIF
```

2. NAME ✓
```sql
p.fio as name
```

3. TRANSACTION_DATE ✓
```sql
t.transaction_date
```

4. TRANSACTION_VALUE_USD ✓
```sql
(CASE WHEN t.currency=116 THEN t.amount/4000 ELSE t.amount END) AS Transaction_Value
```

5. CARD_TYPE ✓
```sql
tr.name as Card_Type
```

6. TERMINAL_OWNER ✓
```sql
t.terminal_owner
```

7. TERMRETAILERNAME ❌
- This field is missing in the current query
- Can be added by including `t.termname as TERMRETAILERNAME`

8. TERMINAL_COUNTRY ❌
- This field is missing in the current query
- Need to add this field from the source table

9. LOCATION ✓
```sql
t.location
```

10. MCC ✓
```sql
t.termsic||'-'||mcc.name as MCC
```

Here's how you can modify the final SELECT statement to include all required fields:

```sql
select
    p.EXTERNALID as CIF,
    p.fio as name, 
    t.transaction_date,
    t.Transaction_Value as TRANSACTION_VALUE_USD,
    tr.name as Card_Type,
    t.terminal_owner as TERMINAL_OWNER, 
    t.termname as TERMRETAILERNAME,
    t.termcountry as TERMINAL_COUNTRY,  -- Add this field
    t.location as LOCATION,
    t.termsic||'-'||mcc.name as MCC
from data_all t
...
```

Would you like me to provide the complete modified query with all the required fields?
