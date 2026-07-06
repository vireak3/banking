# ATM Transaction Settlement Query

- **Created:** 2024-12-19 09:26:10 UTC
- **Updated:** 2024-12-19 10:21:01 UTC
- **Messages:** 8

---

### You

select     t.ID,
           t.NEXTTRAN,
           t.TERMDATE,
           t.ORIGTYPE,
           t.SETTLEDATE,
           l.fromacct FromAcct,
           l.toacct ToAcct,
           l.toacctbr ToAcctBr,
           t.TIME,
           t.AMOUNT,
           (t.AMOUNT-t.FEE) Original_Amount,
           t.PAN,
           t.TERMNAME,
           t.TERMLOCATION,
           t.FEE,
           t.CURRENCYSETTLE,
           t.AMOUNTSETTLE,
           t.EXTRRN,
           t.FINALRRN
from
           TLA t, baobab.aba_fc_auth_log l
where
           t.SETTLEDATE between :DateFrom and :DateTo
           and nvl(t.AUTHFIID, -1) != t.TERMFIID
           and t.RESPCODE           = 1
           and t.PHASE              = 21
           and t.REVREQUESTID       is null
           and t.TYPE = 200
           and t.TRANCODE = 10
           --and t.CURRENCY = 116
           and case when t.CURRENCY= 840 then 'USD' when t.CURRENCY= 116 then 'KHR' else 'other' end =:Currency
           and t.AUTHPSNAME = 'MC'
           and nvl(t.AMOUNT,0) != 0
           and t.ORIGTYPE in (8,1,2,9)
           and l.id(+)=t.ID
order by t.TERMNAME,t.TIME

select     t.ID,
           t.NEXTTRAN,
           t.TERMDATE,
           t.ORIGTYPE,
           t.SETTLEDATE,
           l.fromacct FromAcct,
           l.toacct ToAcct,
           l.toacctbr ToAcctBr,
           t.TIME,
           t.AMOUNT,
           (t.AMOUNT-t.FEE) Original_Amount,
           t.PAN,
           t.TERMNAME,
           t.TERMLOCATION,
           t.FEE,
           t.CURRENCYSETTLE,
           t.AMOUNTSETTLE,
           t.EXTRRN,
           t.FINALRRN
from
           TLA t, baobab.aba_fc_auth_log l
where
           t.SETTLEDATE between :DateFrom and :DateTo
           and nvl(t.AUTHFIID, -1) != t.TERMFIID
           and t.RESPCODE           = 1
           and t.PHASE              = 21
           and t.REVREQUESTID       is null
           and t.TYPE = 200
           and t.TRANCODE = 10
           and t.CURRENCY  = 116
           and t.AUTHPSNAME = 'UPI'
           and nvl(t.AMOUNT,0) != 0
           and t.ORIGTYPE in (8,1,2,9)
           and l.id(+)=t.ID
order by t.TERMNAME,t.TIME

select     t.ID,
           t.NEXTTRAN,
           t.TERMDATE,
           t.ORIGTYPE,
           t.SETTLEDATE,
           l.fromacct FromAcct,
           l.toacct ToAcct,
           l.toacctbr ToAcctBr,
           t.TIME,
           t.AMOUNT,
           (t.AMOUNT-t.FEE) Original_Amount,
           t.PAN,
           t.TERMNAME,
           t.TERMLOCATION,
           t.FEE,
           t.CURRENCYSETTLE,
           t.AMOUNTSETTLE,
           t.EXTRRN,
           t.FINALRRN
from
           TLA t, baobab.aba_fc_auth_log l
where
           t.SETTLEDATE between :DateFrom and :DateTo
           and t.CURRENCYSETTLE=:Currency_Settle
           and nvl(t.AUTHFIID, -1) != t.TERMFIID
           and t.RESPCODE           = 1
           and t.PHASE              = 21
           and t.REVREQUESTID is null
           and t.TYPE = 200
           and t.TRANCODE = 10
           and t.CURRENCY           = 116
--           and t.CURRENCYSETTLE =116
           and t.AUTHPSNAME = 'VISA'
           and nvl(t.AMOUNT,0) != 0
           and t.ORIGTYPE in (8,1,2,9)
           and l.id(+)=t.ID
order by t.TERMNAME,t.TIME

select     t.ID,
           t.NEXTTRAN,
           t.TERMDATE,
           t.ORIGTYPE,
           t.SETTLEDATE,
           l.fromacct FromAcct,
           l.toacct ToAcct,
           l.toacctbr ToAcctBr,
           t.TIME,
           t.AMOUNT,
           (t.AMOUNT-t.FEE) Original_Amount,
           t.PAN,
           t.TERMNAME,
           t.TERMLOCATION,
           t.FEE,
           t.CURRENCYSETTLE,
           t.AMOUNTSETTLE,
           t.EXTRRN,
           t.FINALRRN
from
           TLA t, baobab.aba_fc_auth_log l
where
           t.SETTLEDATE between :DateFrom and :DateTo
           and nvl(t.AUTHFIID, -1) != t.TERMFIID
           and t.RESPCODE           = 1
           and t.PHASE              = 21
           and t.REVREQUESTID       is null
           and t.TYPE = 200
           and t.TRANCODE = 10
           and t.CURRENCY           = 840
           and t.AUTHPSNAME = 'VISA'
           and nvl(t.AMOUNT,0) != 0
           and t.ORIGTYPE in (8,1,2,9)
           and l.id(+)=t.ID
order by t.TERMNAME,t.TIME

select     t.ID,
           t.NEXTTRAN,
           t.TERMDATE,
           t.ORIGTYPE,
           t.SETTLEDATE,
           l.fromacct FromAcct,
           l.toacct ToAcct,
           l.toacctbr ToAcctBr,
           t.TIME,
           t.AMOUNT,
           (t.AMOUNT-t.FEE) Original_Amount,
           t.PAN,
           t.TERMNAME,
           t.TERMLOCATION,
           t.FEE,
           t.CURRENCYSETTLE,
           t.AMOUNTSETTLE,
           t.EXTRRN,
           t.FINALRRN
from
           TLA t, baobab.aba_fc_auth_log l
where
           t.SETTLEDATE between (:DateFrom) and (:DateTo)+(23/24)+(59/1440)+(59/86400)
           and nvl(t.AUTHFIID, -1) != t.TERMFIID
           and t.RESPCODE           = 1
           and t.PHASE              = 21
           and t.REVREQUESTID is null
           and t.TYPE = 200
           and t.TRANCODE = 10
           and t.CURRENCY in( 840,116)
           and t.AUTHPSNAME = 'JCB'
           and nvl(t.AMOUNT,0) != 0
           and t.currency=:ACurrency
           and t.ORIGTYPE in (8,1,2,9)
           and l.id(+)=t.ID
order by t.TERMNAME,t.TIME

here is there requirement

to track settled and pending transaction between ABA and scheme on ATM withdraw off us transaction.

We have existing report in TWO but those not contain status which we difficult to find the pending transaction. please develop new report in CMS by follow the existing report and add new field of settlement status. 
(Existing TWO ID : JCB: 323, MC: 53, UPI KHR: 54, UPI USD: 54, VISA KHR: 133, VISA USD: 146)
Report parameter: Drop down list
- Period: From date to date
- Card type: MC, VISA, UPI, JCB
- Status : ALL, SETTLED, PENDING
- Currency: USD, KHR
 * More detail about report template and sample data please help to check in attachment.

this are the column that we want 
ID NEXTTRAN TERMDATE ORIGTYPE SETTLEDATE FromAcct ToAcct ToAcctBr TIME AMOUNT Original_Amount PAN TERMNAME TERMLOCATION FEE CURRENCYSETTLE AMOUNTSETTLE EXTRRN FINALRRN SETTLE STATUS

now select what we want base those example select

### Claude

I'll help you create a consolidated SQL query that includes all the requirements and adds the settlement status tracking. Here's an analysis of what we need:

<antThinking>This requires creating a comprehensive SQL query that combines the existing queries with new settlement status functionality. Since this will be a reusable, complex piece of code, it warrants creating an artifact.</antThinking>

<antArtifact identifier="atm-settlement-query" type="application/vnd.ant.code" language="sql" title="ATM Settlement Tracking Query">
SELECT 
    t.ID,
    t.NEXTTRAN,
    t.TERMDATE,
    t.ORIGTYPE,
    t.SETTLEDATE,
    l.fromacct FromAcct,
    l.toacct ToAcct,
    l.toacctbr ToAcctBr,
    t.TIME,
    t.AMOUNT,
    (t.AMOUNT-t.FEE) Original_Amount,
    t.PAN,
    t.TERMNAME,
    t.TERMLOCATION,
    t.FEE,
    t.CURRENCYSETTLE,
    t.AMOUNTSETTLE,
    t.EXTRRN,
    t.FINALRRN,
    CASE 
        WHEN t.SETTLEDATE IS NOT NULL THEN 'SETTLED'
        ELSE 'PENDING'
    END AS SETTLE_STATUS
FROM
    TLA t
    LEFT JOIN baobab.aba_fc_auth_log l ON l.id = t.ID
WHERE
    t.SETTLEDATE BETWEEN :DateFrom AND 
        CASE 
            WHEN :CardType = 'JCB' THEN :DateTo + (23/24) + (59/1440) + (59/86400)
            ELSE :DateTo
        END
    AND nvl(t.AUTHFIID, -1) != t.TERMFIID
    AND t.RESPCODE = 1
    AND t.PHASE = 21
    AND t.REVREQUESTID IS NULL
    AND t.TYPE = 200
    AND t.TRANCODE = 10
    AND t.AUTHPSNAME = :CardType
    AND nvl(t.AMOUNT,0) != 0
    AND t.ORIGTYPE IN (8,1,2,9)
    -- Currency handling based on card type and selected currency
    AND CASE 
        WHEN :CardType = 'MC' THEN 
            CASE WHEN t.CURRENCY = 840 THEN 'USD' 
                 WHEN t.CURRENCY = 116 THEN 'KHR' 
                 ELSE 'OTHER' 
            END = :Currency
        WHEN :CardType IN ('VISA', 'UPI') THEN 
            t.CURRENCY = CASE :Currency
                            WHEN 'USD' THEN 840
                            WHEN 'KHR' THEN 116
                        END
        WHEN :CardType = 'JCB' THEN
            t.CURRENCY = CASE :Currency
                            WHEN 'USD' THEN 840
                            WHEN 'KHR' THEN 116
                        END
        END
    -- Settlement status filter
    AND CASE 
        WHEN :SettlementStatus = 'ALL' THEN 1
        WHEN :SettlementStatus = 'SETTLED' AND t.SETTLEDATE IS NOT NULL THEN 1
        WHEN :SettlementStatus = 'PENDING' AND t.SETTLEDATE IS NULL THEN 1
        ELSE 0
    END = 1
ORDER BY 
    t.TERMNAME, t.TIME
</antArtifact>

This consolidated query includes several improvements over the original queries:

1. Added Settlement Status:
   - New SETTLE_STATUS column that shows 'SETTLED' or 'PENDING'
   - Filter parameter for settlement status (ALL/SETTLED/PENDING)

2. Unified Currency Handling:
   - Consistent handling across all card types
   - Supports both USD (840) and KHR (116) currencies
   - Uses proper currency codes based on card type

3. Card Type Parameter:
   - Single parameter for MC, VISA, UPI, and JCB
   - Specific date handling for JCB (with extended time)

4. Parameters:
   - :DateFrom - Start date
   - :DateTo - End date
   - :CardType - Card type (MC/VISA/UPI/JCB)
   - :Currency - Currency (USD/KHR)
   - :SettlementStatus - Settlement status (ALL/SETTLED/PENDING)

Would you like me to explain any specific part of the query or make any adjustments to the implementation?

### You

error here END = :Currency

### Claude

Ah yes, I see the error in the CASE statement. Let me fix that part of the query.

<antThinking>This requires fixing a syntax error in the existing query. We should update the previous artifact to maintain consistency.</antThinking>

<antArtifact identifier="atm-settlement-query" type="application/vnd.ant.code" language="sql" title="ATM Settlement Tracking Query">
SELECT 
    t.ID,
    t.NEXTTRAN,
    t.TERMDATE,
    t.ORIGTYPE,
    t.SETTLEDATE,
    l.fromacct FromAcct,
    l.toacct ToAcct,
    l.toacctbr ToAcctBr,
    t.TIME,
    t.AMOUNT,
    (t.AMOUNT-t.FEE) Original_Amount,
    t.PAN,
    t.TERMNAME,
    t.TERMLOCATION,
    t.FEE,
    t.CURRENCYSETTLE,
    t.AMOUNTSETTLE,
    t.EXTRRN,
    t.FINALRRN,
    CASE 
        WHEN t.SETTLEDATE IS NOT NULL THEN 'SETTLED'
        ELSE 'PENDING'
    END AS SETTLE_STATUS
FROM
    TLA t
    LEFT JOIN baobab.aba_fc_auth_log l ON l.id = t.ID
WHERE
    t.SETTLEDATE BETWEEN :DateFrom AND 
        CASE 
            WHEN :CardType = 'JCB' THEN :DateTo + (23/24) + (59/1440) + (59/86400)
            ELSE :DateTo
        END
    AND nvl(t.AUTHFIID, -1) != t.TERMFIID
    AND t.RESPCODE = 1
    AND t.PHASE = 21
    AND t.REVREQUESTID IS NULL
    AND t.TYPE = 200
    AND t.TRANCODE = 10
    AND t.AUTHPSNAME = :CardType
    AND nvl(t.AMOUNT,0) != 0
    AND t.ORIGTYPE IN (8,1,2,9)
    -- Currency handling based on card type and selected currency
    AND (
        (:CardType = 'MC' AND 
            CASE 
                WHEN t.CURRENCY = 840 THEN 'USD' 
                WHEN t.CURRENCY = 116 THEN 'KHR' 
                ELSE 'OTHER' 
            END = :Currency)
        OR 
        (:CardType IN ('VISA', 'UPI') AND 
            t.CURRENCY = CASE :Currency
                WHEN 'USD' THEN 840
                WHEN 'KHR' THEN 116
            END)
        OR
        (:CardType = 'JCB' AND
            t.CURRENCY = CASE :Currency
                WHEN 'USD' THEN 840
                WHEN 'KHR' THEN 116
            END)
    )
    -- Settlement status filter
    AND CASE 
        WHEN :SettlementStatus = 'ALL' THEN 1
        WHEN :SettlementStatus = 'SETTLED' AND t.SETTLEDATE IS NOT NULL THEN 1
        WHEN :SettlementStatus = 'PENDING' AND t.SETTLEDATE IS NULL THEN 1
        ELSE 0
    END = 1
ORDER BY 
    t.TERMNAME, t.TIME
</antArtifact>

I've fixed the currency handling section by:

1. Restructuring the CASE statements into a more logical AND/OR condition
2. Properly grouping the conditions for each card type
3. Ensuring each currency comparison is properly enclosed

The query now correctly handles currency selection for all card types. Would you like me to explain any part of the changes or make any additional adjustments?

### You

can u give date formate to input dateto and from

### Claude

I'll add the proper date format parameters to ensure correct date input handling.

<antThinking>This requires modifying the date handling in the existing query to specify the date format. We should update the previous artifact to maintain consistency.</antThinking>

<antArtifact identifier="atm-settlement-query" type="application/vnd.ant.code" language="sql" title="ATM Settlement Tracking Query">
SELECT 
    t.ID,
    t.NEXTTRAN,
    t.TERMDATE,
    t.ORIGTYPE,
    t.SETTLEDATE,
    l.fromacct FromAcct,
    l.toacct ToAcct,
    l.toacctbr ToAcctBr,
    t.TIME,
    t.AMOUNT,
    (t.AMOUNT-t.FEE) Original_Amount,
    t.PAN,
    t.TERMNAME,
    t.TERMLOCATION,
    t.FEE,
    t.CURRENCYSETTLE,
    t.AMOUNTSETTLE,
    t.EXTRRN,
    t.FINALRRN,
    CASE 
        WHEN t.SETTLEDATE IS NOT NULL THEN 'SETTLED'
        ELSE 'PENDING'
    END AS SETTLE_STATUS
FROM
    TLA t
    LEFT JOIN baobab.aba_fc_auth_log l ON l.id = t.ID
WHERE
    t.SETTLEDATE BETWEEN TO_DATE(:DateFrom, 'DD/MM/YYYY') AND 
        CASE 
            WHEN :CardType = 'JCB' THEN TO_DATE(:DateTo, 'DD/MM/YYYY') + (23/24) + (59/1440) + (59/86400)
            ELSE TO_DATE(:DateTo, 'DD/MM/YYYY')
        END
    AND nvl(t.AUTHFIID, -1) != t.TERMFIID
    AND t.RESPCODE = 1
    AND t.PHASE = 21
    AND t.REVREQUESTID IS NULL
    AND t.TYPE = 200
    AND t.TRANCODE = 10
    AND t.AUTHPSNAME = :CardType
    AND nvl(t.AMOUNT,0) != 0
    AND t.ORIGTYPE IN (8,1,2,9)
    -- Currency handling based on card type and selected currency
    AND (
        (:CardType = 'MC' AND 
            CASE 
                WHEN t.CURRENCY = 840 THEN 'USD' 
                WHEN t.CURRENCY = 116 THEN 'KHR' 
                ELSE 'OTHER' 
            END = :Currency)
        OR 
        (:CardType IN ('VISA', 'UPI') AND 
            t.CURRENCY = CASE :Currency
                WHEN 'USD' THEN 840
                WHEN 'KHR' THEN 116
            END)
        OR
        (:CardType = 'JCB' AND
            t.CURRENCY = CASE :Currency
                WHEN 'USD' THEN 840
                WHEN 'KHR' THEN 116
            END)
    )
    -- Settlement status filter
    AND CASE 
        WHEN :SettlementStatus = 'ALL' THEN 1
        WHEN :SettlementStatus = 'SETTLED' AND t.SETTLEDATE IS NOT NULL THEN 1
        WHEN :SettlementStatus = 'PENDING' AND t.SETTLEDATE IS NULL THEN 1
        ELSE 0
    END = 1
ORDER BY 
    t.TERMNAME, t.TIME
</antArtifact>

I've added the TO_DATE function with the format 'DD/MM/YYYY' for both :DateFrom and :DateTo parameters. This means:

- Date input format should be: DD/MM/YYYY (e.g., '25/12/2024')
- The date conversion is applied to both the start and end dates
- For JCB, the time addition is applied after the date conversion

When using this query, the date parameters should be provided in the format:
- :DateFrom = '01/12/2024'
- :DateTo = '31/12/2024'

Would you like me to make any adjustments to the date format or explain any other parts of the query?

### You

there is so many transaction in the db why its select nothing is there any condition that wont let its select

### Claude

Let me help analyze the potential reasons why no data is being returned. Let's check each condition in the WHERE clause that might be too restrictive:

1. Key conditions to check:
```sql
t.SETTLEDATE BETWEEN TO_DATE(:DateFrom, 'DD/MM/YYYY') AND TO_DATE(:DateTo, 'DD/MM/YYYY')
AND nvl(t.AUTHFIID, -1) != t.TERMFIID
AND t.RESPCODE = 1
AND t.PHASE = 21
AND t.REVREQUESTID IS NULL
AND t.TYPE = 200
AND t.TRANCODE = 10
AND t.AUTHPSNAME = :CardType
```

Let's try to debug with a simpler query first to identify which condition is filtering out the data:

```sql
SELECT COUNT(*) as total_rows,
       COUNT(CASE WHEN t.SETTLEDATE BETWEEN TO_DATE(:DateFrom, 'DD/MM/YYYY') AND TO_DATE(:DateTo, 'DD/MM/YYYY') THEN 1 END) as date_matched,
       COUNT(CASE WHEN t.RESPCODE = 1 THEN 1 END) as resp_code_matched,
       COUNT(CASE WHEN t.PHASE = 21 THEN 1 END) as phase_matched,
       COUNT(CASE WHEN t.TYPE = 200 THEN 1 END) as type_matched,
       COUNT(CASE WHEN t.TRANCODE = 10 THEN 1 END) as trancode_matched,
       COUNT(CASE WHEN t.AUTHPSNAME = :CardType THEN 1 END) as cardtype_matched
FROM TLA t
WHERE nvl(t.AUTHFIID, -1) != t.TERMFIID
AND t.REVREQUESTID IS NULL
AND t.ORIGTYPE IN (8,1,2,9)
```

Also, let's verify:
1. Are you passing the correct CardType value exactly as 'MC', 'VISA', 'UPI', or 'JCB'?
2. What date range are you testing with?
3. Is the Currency parameter being passed correctly as 'USD' or 'KHR'?

Can you share:
1. The actual parameter values you're using?
2. A sample transaction ID that you know should be returned?

This will help us identify which condition is preventing the data from being returned.
