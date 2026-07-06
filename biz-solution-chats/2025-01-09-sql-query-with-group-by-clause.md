# SQL Query with GROUP BY Clause

- **Created:** 2025-01-09 04:21:20 UTC
- **Updated:** 2025-01-09 09:10:27 UTC
- **Messages:** 5

---

### You

can i run this all from 1 to 12 once

*[Attachment: paste.txt]*

### You

with REVERSALS AS(
    SELECT T.REVREQUESTID
    from a4m.ttlg t  
        where t.branch=1  
        and t.time >=TO_DATE('01/10/2024 00:00:00','DD/MM/YYYY  HH24:MI:SS') 
        and t.time <=TO_DATE('31/12/2024 23:59:59','DD/MM/YYYY  HH24:MI:SS')
        and t.termsic in ('5964','5499','5262')
        and t.type =420
        and t.trancode IN (110,112,113,130)
        AND T.TERMCLASS  IN ('2','3')   
),Data_Final as(
        select 
        ROW_NUMBER() OVER (PARTITION BY t.id ORDER BY t.code) AS GET_ORDER,
        t.id,t.termname,t.pan,
        case when t.currency='116' THEN t.amount/4045 ELSE t.amount END AS amount
        ,t.termpsname,t.authpsname,t.termcountry,t.issuercountry,t.termsic,t.trancode,t.type,T.TERMCLASS, 
        case 
        when nvl(t.issuercountry,tr.isscountry)='116' AND nvl(t.termcountry,tr.acqcountry)='116' THEN 'local' 
        WHEN nvl(t.termcountry,tr.acqcountry) !='116' AND nvl(t.issuercountry,tr.isscountry)='116' and t.authpsname='ABOA'  THEN 'foreign_retailer'
        WHEN nvl(t.issuercountry,tr.isscountry) !='116' and nvl(t.termcountry,tr.acqcountry)  ='116' and t.termpsname ='ABOA' then 'oversea'
        when nvl(t.termcountry,tr.acqcountry) is null or nvl(t.issuercountry,tr.isscountry) is null then 'Other' end as Trx_Type ,T.currency
        ,CASE 
        WHEN T.termname in('E5964009') THEN '10090406-116' 
        WHEN T.termname in('E5964044','E5964045','E5964101') THEN '10091956-116' --E5964044 WOWNOW2, E5964045 WOWNOW1, E5964101 WOWNOW 3
        WHEN T.termname in('E5964025') THEN '10092024-116' 
        WHEN T.termname in('E5964051') THEN '10092026-116'  
        WHEN T.termname in('E5964038') THEN '10092027-116'  
        WHEN T.termname in('E5964003') THEN '10092901-116'  
        ELSE 'Other' END AS TMERINAL
        ,CASE 
        WHEN T.termname in('E5964009') THEN 1 
        WHEN T.termname in('E5964044','E5964045','E5964101') THEN 2--E5964044 WOWNOW2, E5964045 WOWNOW1, E5964101 WOWNOW 3
        WHEN T.termname in('E5964025') THEN 3 
        WHEN T.termname in('E5964051') THEN 4  
        WHEN T.termname in('E5964038') THEN 5
        WHEN T.termname in('E5964003') THEN 6
        ELSE 7 END AS TMERINAL_order
        from a4m.ttlg t
        left join a4m.textract tr on tr.trancode=t.code
        where t.branch=1 
        and t.time >=TO_DATE('01/10/2024 00:00:00','DD/MM/YYYY  HH24:MI:SS') 
        and t.time <=TO_DATE('31/12/2024 23:59:59','DD/MM/YYYY  HH24:MI:SS')
        and t.termsic in ('5964','5499','5262')
        and t.respcode =1
        and t.revrequestid is null 
        and t.type in (100,200)
        and t.trancode IN (110,112,113,130)
        AND T.TERMCLASS  IN ('2','3') 
        and t.id not in (SELECT revrequestid from REVERSALS)
        and 
        case when substr(t.pan,1,1)='4' and t.authpsname='ABOA' then 'y'
        when  t.authpsname='VISA' then 'y' else 'n' end = 'y'
)
select 
termsic as MCC,mcc.name,
TMERINAL,
sum(case when Trx_Type='local' then 1 else 0 end) as trx_local,
sum(case when Trx_Type='local' then amount else 0 end)as atm_local,
sum(case when Trx_Type='foreign_retailer' then 1 else 0 end) as trx_Foreign,
sum(case when Trx_Type='foreign_retailer' then amount else 0 end)as atm_Foreign,
sum(case when Trx_Type='oversea' then 1 else 0 end) as trx_Oversea,
sum(case when Trx_Type='oversea' then amount else 0 end)as atm_Oversea
,sum(case when Trx_Type='Other' then 1 else 0 end) AS COUNT_OTHER
,LISTAGG(DISTINCT(currency), '; ')  AS currency
from data_final 
left join a4m.TREFERENCEMCC mcc on termsic=mcc.mcc
where GET_ORDER=1
group by TMERINAL,TMERINAL_order
ORDER BY TMERINAL_ORDER ASC ;--termsic,mcc.name;


ORA-00979: not a GROUP BY expression
00979. 00000 -  "not a GROUP BY expression"
*Cause:    
*Action:

### Claude

This error occurs because you're trying to select columns that are not included in your GROUP BY clause. In SQL, when using GROUP BY, all non-aggregated columns in the SELECT clause must also appear in the GROUP BY clause.

In your query, you're selecting `termsic` and `mcc.name`, but these aren't included in your GROUP BY clause which only has `TMERINAL` and `TMERINAL_order`. Here's the corrected query:

```sql
select 
termsic as MCC,
mcc.name,
TMERINAL,
sum(case when Trx_Type='local' then 1 else 0 end) as trx_local,
sum(case when Trx_Type='local' then amount else 0 end)as atm_local,
sum(case when Trx_Type='foreign_retailer' then 1 else 0 end) as trx_Foreign,
sum(case when Trx_Type='foreign_retailer' then amount else 0 end)as atm_Foreign,
sum(case when Trx_Type='oversea' then 1 else 0 end) as trx_Oversea,
sum(case when Trx_Type='oversea' then amount else 0 end)as atm_Oversea,
sum(case when Trx_Type='Other' then 1 else 0 end) AS COUNT_OTHER,
LISTAGG(DISTINCT(currency), '; ')  AS currency
from data_final 
left join a4m.TREFERENCEMCC mcc on termsic=mcc.mcc
where GET_ORDER=1
group by TMERINAL, TMERINAL_order, termsic, mcc.name
ORDER BY TMERINAL_ORDER ASC;
```

The key changes made:
1. Added `termsic` and `mcc.name` to the GROUP BY clause
2. The rest of the query remains the same

This should now execute without the ORA-00979 error. Let me know if you need any clarification or have other questions!

### You

can explain the script what is the purpose

### Claude

I'll break down this SQL script's purpose and structure. It appears to be analyzing transaction data, likely for a financial institution or payment processor.

The script has three main parts:

1. **REVERSALS CTE (Common Table Expression)**:
```sql
WITH REVERSALS AS (
    SELECT T.REVREQUESTID
    from a4m.ttlg t  
    where t.branch=1  
    and t.time >= TO_DATE('01/10/2024 00:00:00','DD/MM/YYYY  HH24:MI:SS') 
    and t.time <= TO_DATE('31/12/2024 23:59:59','DD/MM/YYYY  HH24:MI:SS')
    and t.termsic in ('5964','5499','5262')
    and t.type = 420
    and t.trancode IN (110,112,113,130)
    AND T.TERMCLASS IN ('2','3')   
)
```
Purpose: Identifies reversed transactions that should be excluded from the final analysis.

2. **Data_Final CTE**:
This part processes the main transaction data with several key features:
- Filters transactions for Q4 2024 (Oct-Dec)
- Currency conversion (when currency is '116', amount is divided by 4045)
- Categorizes transactions into types:
  - 'local': Both issuer and terminal are in country '116'
  - 'foreign_retailer': Terminal outside '116', issuer in '116'
  - 'oversea': Terminal in '116', issuer outside '116'
  - 'Other': When location data is missing
- Maps specific terminal names (E5964xxx) to specific codes
- Excludes reversed transactions
- Filters for VISA transactions

3. **Final SELECT**:
The final query aggregates the data to show:
- Transaction counts and amounts by type (local/foreign/oversea)
- Grouped by terminal
- Includes MCC (Merchant Category Code) information
- Lists all unique currencies used

Key business purposes appear to be:
1. Transaction monitoring for specific merchant categories (5964, 5499, 5262)
2. Analysis of domestic vs international transaction patterns
3. Monitoring specific terminals or merchants (particularly those starting with E5964)
4. Tracking VISA transaction activity
5. Excluding reversed transactions to ensure accurate reporting

Would you like me to elaborate on any specific part of the script or explain certain business logic in more detail?
