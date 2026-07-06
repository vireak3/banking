# SQL query formatting account currency display

- **Created:** 2026-04-03 02:13:42 UTC
- **Updated:** 2026-04-03 08:21:29 UTC
- **Messages:** 14

---

### You

SELECT
TO_CHAR(tr.CREATEDATE, 'DD-MM-YYYY') AS CREATE_DATE,
TER.RETAILERCODE AS RETAILER_ID,
tr.IDENT AS MID,
c.NAMEONCARD,
MAX(case when substr(c.pan,1,6)='412778' then c.pan else '' end) as CAD_MVISA,
MAX(case when substr(c.pan,1,6)='518352' then c.pan else '' end) as CAD_MPQR,
acc.account as ACCOUNTNO
FROM a4m.treferenceterminal TER
LEFT JOIN a4m.tReferenceRetailer tr
ON TER.RETAILERCODE = tr.code AND ter.branch = tr.branch
LEFT JOIN a4m.tobjaddpropdata_card oc
ON oc.valuenum = tr.code AND oc.branch = tr.branch
LEFT JOIN A4M.TCARD C
ON oc.ownerid = c.objectuid
AND oc.branch = c.branch
AND substr(c.pan,1,6) IN ('412778','518352')
--LEFT JOIN a4m.tAcc2Card ac on ac.pan = c.pan
LEFT JOIN a4m.taccgroup acc on acc.code = tr.accountgroupcode 
WHERE
tr.createdate >= vStart_date
AND tr.createdate < vEnd_date + (23/24)+(59/1440)+(59/86400)
AND (vRetailerID IS NULL OR TER.RETAILERCODE = vRetailerID)
AND (vMID IS NULL OR tr.IDENT = vMID)
GROUP BY
c.NAMEONCARD,
TER.RETAILERCODE,
tr.ident,
tr.CREATEDATE,
acc.account
ORDER BY
tr.CREATEDATE DESC

Since acc.currency has 840 is usd and 116 is khr so its duplication row i want to listage account
like this 02929222(USD); 8202923(KHR)

### Claude

You want to aggregate the accounts by currency into a single string so you don't get duplicate rows. You can use `LISTAGG` (Oracle) to combine them into one field like `02929222(USD); 8202923(KHR)`.

Replace this:

```sql
acc.account as ACCOUNTNO
```

With:

```sql
LISTAGG(acc.account || '(' || CASE acc.currency WHEN 840 THEN 'USD' WHEN 116 THEN 'KHR' ELSE TO_CHAR(acc.currency) END || ')', '; ')
  WITHIN GROUP (ORDER BY acc.currency) AS ACCOUNTNO
```

And remove `acc.account` from the `GROUP BY` clause. Your GROUP BY becomes:

```sql
GROUP BY
  c.NAMEONCARD,
  TER.RETAILERCODE,
  tr.ident,
  tr.CREATEDATE
```

This will give you a single row per merchant with the account field showing something like `02929222(USD); 8202923(KHR)` instead of two separate rows.

### You

its still duplicate all account should all in the same column now accound usd lissttage by usd and khr lisstage by khr we want all in the same column

### Claude

You need to combine both USD and KHR accounts into a single `LISTAGG` call. The duplication is likely because the join itself produces multiple rows before aggregation.

Try wrapping with `DISTINCT` inside `LISTAGG` — but since Oracle's `LISTAGG` doesn't support `DISTINCT` in older versions, use a subquery approach instead:

```sql
SELECT
  TO_CHAR(tr.CREATEDATE, 'DD-MM-YYYY') AS CREATE_DATE,
  TER.RETAILERCODE AS RETAILER_ID,
  tr.IDENT AS MID,
  c.NAMEONCARD,
  MAX(case when substr(c.pan,1,6)='412778' then c.pan else '' end) as CAD_MVISA,
  MAX(case when substr(c.pan,1,6)='518352' then c.pan else '' end) as CAD_MPQR,
  (SELECT LISTAGG(sub.account || '(' || CASE sub.currency WHEN 840 THEN 'USD' WHEN 116 THEN 'KHR' ELSE TO_CHAR(sub.currency) END || ')', '; ')
     WITHIN GROUP (ORDER BY sub.currency)
   FROM (SELECT DISTINCT ag.account, ag.currency
         FROM a4m.taccgroup ag
         WHERE ag.code = tr.accountgroupcode) sub
  ) AS ACCOUNTNO
FROM a4m.treferenceterminal TER
LEFT JOIN a4m.tReferenceRetailer tr
  ON TER.RETAILERCODE = tr.code AND ter.branch = tr.branch
LEFT JOIN a4m.tobjaddpropdata_card oc
  ON oc.valuenum = tr.code AND oc.branch = tr.branch
LEFT JOIN A4M.TCARD C
  ON oc.ownerid = c.objectuid
  AND oc.branch = c.branch
  AND substr(c.pan,1,6) IN ('412778','518352')
WHERE
  tr.createdate >= vStart_date
  AND tr.createdate < vEnd_date + (23/24)+(59/1440)+(59/86400)
  AND (vRetailerID IS NULL OR TER.RETAILERCODE = vRetailerID)
  AND (vMID IS NULL OR tr.IDENT = vMID)
GROUP BY
  c.NAMEONCARD,
  TER.RETAILERCODE,
  tr.ident,
  tr.CREATEDATE,
  tr.accountgroupcode
ORDER BY
  tr.CREATEDATE DESC
```

The key change is using a **correlated subquery** with `SELECT DISTINCT` inside it. This way it first deduplicates the accounts, then `LISTAGG` combines them all into one string like:

```
02929222(USD); 8202923(KHR)
```

All in a single column, single row per merchant — no more duplication from the currency split.

### You

its there is any simple solution and look more clean than that

### Claude

If you're on Oracle 19c+, `LISTAGG` supports `DISTINCT` directly:

```sql
LISTAGG(DISTINCT acc.account || '(' || CASE acc.currency WHEN 840 THEN 'USD' WHEN 116 THEN 'KHR' ELSE TO_CHAR(acc.currency) END || ')', '; ')
  WITHIN GROUP (ORDER BY acc.account) AS ACCOUNTNO
```

Just replace `acc.account as ACCOUNTNO` with that, and remove `acc.account` from your `GROUP BY`. That's the cleanest approach — one line change, no subqueries needed.

### You

ORA-00904: "ACC"."ACCOUNT": invalid identifier
00904. 00000 -  "%s: invalid identifier"
*Cause:    
*Action:
Error at Line: 9 Column: 26

SELECT
  TO_CHAR(tr.CREATEDATE, 'DD-MM-YYYY') AS CREATE_DATE,
  TER.RETAILERCODE AS RETAILER_ID,
  tr.IDENT AS MID,
  c.NAMEONCARD,
  MAX(case when substr(c.pan,1,6)='412778' then c.pan else '' end) as CAD_MVISA,
  MAX(case when substr(c.pan,1,6)='518352' then c.pan else '' end) as CAD_MPQR,
  LISTAGG(DISTINCT acc.account || '(' || CASE acc.currency WHEN 840 THEN 'USD' WHEN 116 THEN 'KHR' ELSE TO_CHAR(acc.currency) END || ')', '; ')
  WITHIN GROUP (ORDER BY acc.account) AS ACCOUNTNO
FROM a4m.treferenceterminal TER
LEFT JOIN a4m.tReferenceRetailer tr
  ON TER.RETAILERCODE = tr.code AND ter.branch = tr.branch
LEFT JOIN a4m.tobjaddpropdata_card oc
  ON oc.valuenum = tr.code AND oc.branch = tr.branch
LEFT JOIN A4M.TCARD C
  ON oc.ownerid = c.objectuid
  AND oc.branch = c.branch
  AND substr(c.pan,1,6) IN ('412778','518352')
--WHERE
--  tr.createdate >= vStart_date
--  AND tr.createdate < vEnd_date + (23/24)+(59/1440)+(59/86400)
--  AND (vRetailerID IS NULL OR TER.RETAILERCODE = vRetailerID)
--  AND (vMID IS NULL OR tr.IDENT = vMID)
GROUP BY
  c.NAMEONCARD,
  TER.RETAILERCODE,
  tr.ident,
  tr.CREATEDATE,
  tr.accountgroupcode
ORDER BY
  tr.CREATEDATE DESC

### Claude

You removed the `taccgroup` join. The `acc` alias doesn't exist anymore. Add the join back:

```sql
LEFT JOIN a4m.taccgroup acc ON acc.code = tr.accountgroupcode
```

Put it after the `TCARD` join, before the `WHERE` (or `GROUP BY` since your WHERE is commented out). You had it in the original query but it's missing from this version.

### You

write full code

### Claude

```sql
SELECT
  TO_CHAR(tr.CREATEDATE, 'DD-MM-YYYY') AS CREATE_DATE,
  TER.RETAILERCODE AS RETAILER_ID,
  tr.IDENT AS MID,
  c.NAMEONCARD,
  MAX(case when substr(c.pan,1,6)='412778' then c.pan else '' end) as CAD_MVISA,
  MAX(case when substr(c.pan,1,6)='518352' then c.pan else '' end) as CAD_MPQR,
  LISTAGG(DISTINCT acc.account || '(' || CASE acc.currency WHEN 840 THEN 'USD' WHEN 116 THEN 'KHR' ELSE TO_CHAR(acc.currency) END || ')', '; ')
    WITHIN GROUP (ORDER BY acc.account) AS ACCOUNTNO
FROM a4m.treferenceterminal TER
LEFT JOIN a4m.tReferenceRetailer tr
  ON TER.RETAILERCODE = tr.code AND ter.branch = tr.branch
LEFT JOIN a4m.tobjaddpropdata_card oc
  ON oc.valuenum = tr.code AND oc.branch = tr.branch
LEFT JOIN A4M.TCARD C
  ON oc.ownerid = c.objectuid
  AND oc.branch = c.branch
  AND substr(c.pan,1,6) IN ('412778','518352')
LEFT JOIN a4m.taccgroup acc
  ON acc.code = tr.accountgroupcode
WHERE
  tr.createdate >= vStart_date
  AND tr.createdate < vEnd_date + (23/24)+(59/1440)+(59/86400)
  AND (vRetailerID IS NULL OR TER.RETAILERCODE = vRetailerID)
  AND (vMID IS NULL OR tr.IDENT = vMID)
GROUP BY
  c.NAMEONCARD,
  TER.RETAILERCODE,
  tr.ident,
  tr.CREATEDATE
ORDER BY
  tr.CREATEDATE DESC
```

Key changes from your original: the `taccgroup` join is back, `acc.account` is replaced with `LISTAGG(DISTINCT ...)`, and `acc.account` plus `tr.accountgroupcode` are removed from the `GROUP BY` since they're now aggregated.

### You

its seem the name on card make its duplicate too i want to listagg them only if the duplicate i want its show like this name(pan) on name on card if not duplicate just show name

### Claude

```sql
SELECT
  TO_CHAR(tr.CREATEDATE, 'DD-MM-YYYY') AS CREATE_DATE,
  TER.RETAILERCODE AS RETAILER_ID,
  tr.IDENT AS MID,
  CASE
    WHEN COUNT(DISTINCT c.NAMEONCARD) > 1 THEN
      LISTAGG(DISTINCT c.NAMEONCARD || '(' || c.PAN || ')', '; ')
        WITHIN GROUP (ORDER BY c.NAMEONCARD)
    ELSE
      MAX(c.NAMEONCARD)
  END AS NAMEONCARD,
  MAX(case when substr(c.pan,1,6)='412778' then c.pan else '' end) as CAD_MVISA,
  MAX(case when substr(c.pan,1,6)='518352' then c.pan else '' end) as CAD_MPQR,
  LISTAGG(DISTINCT acc.account || '(' || CASE acc.currency WHEN 840 THEN 'USD' WHEN 116 THEN 'KHR' ELSE TO_CHAR(acc.currency) END || ')', '; ')
    WITHIN GROUP (ORDER BY acc.account) AS ACCOUNTNO
FROM a4m.treferenceterminal TER
LEFT JOIN a4m.tReferenceRetailer tr
  ON TER.RETAILERCODE = tr.code AND ter.branch = tr.branch
LEFT JOIN a4m.tobjaddpropdata_card oc
  ON oc.valuenum = tr.code AND oc.branch = tr.branch
LEFT JOIN A4M.TCARD C
  ON oc.ownerid = c.objectuid
  AND oc.branch = c.branch
  AND substr(c.pan,1,6) IN ('412778','518352')
LEFT JOIN a4m.taccgroup acc
  ON acc.code = tr.accountgroupcode
WHERE
  tr.createdate >= vStart_date
  AND tr.createdate < vEnd_date + (23/24)+(59/1440)+(59/86400)
  AND (vRetailerID IS NULL OR TER.RETAILERCODE = vRetailerID)
  AND (vMID IS NULL OR tr.IDENT = vMID)
GROUP BY
  TER.RETAILERCODE,
  tr.ident,
  tr.CREATEDATE
ORDER BY
  tr.CREATEDATE DESC
```

Key changes: `c.NAMEONCARD` is removed from `GROUP BY`, and the `CASE` expression checks if there are multiple distinct names — if yes, it shows `name(pan); name(pan)`, if only one name it just shows the name alone.

### You

i think card should listagg too

### Claude

```sql
SELECT
  TO_CHAR(tr.CREATEDATE, 'DD-MM-YYYY') AS CREATE_DATE,
  TER.RETAILERCODE AS RETAILER_ID,
  tr.IDENT AS MID,
  CASE
    WHEN COUNT(DISTINCT c.NAMEONCARD) > 1 THEN
      LISTAGG(DISTINCT c.NAMEONCARD || '(' || c.PAN || ')', '; ')
        WITHIN GROUP (ORDER BY c.NAMEONCARD)
    ELSE
      MAX(c.NAMEONCARD)
  END AS NAMEONCARD,
  LISTAGG(DISTINCT CASE WHEN substr(c.pan,1,6)='412778' THEN c.pan END, '; ')
    WITHIN GROUP (ORDER BY c.pan) AS CAD_MVISA,
  LISTAGG(DISTINCT CASE WHEN substr(c.pan,1,6)='518352' THEN c.pan END, '; ')
    WITHIN GROUP (ORDER BY c.pan) AS CAD_MPQR,
  LISTAGG(DISTINCT acc.account || '(' || CASE acc.currency WHEN 840 THEN 'USD' WHEN 116 THEN 'KHR' ELSE TO_CHAR(acc.currency) END || ')', '; ')
    WITHIN GROUP (ORDER BY acc.account) AS ACCOUNTNO
FROM a4m.treferenceterminal TER
LEFT JOIN a4m.tReferenceRetailer tr
  ON TER.RETAILERCODE = tr.code AND ter.branch = tr.branch
LEFT JOIN a4m.tobjaddpropdata_card oc
  ON oc.valuenum = tr.code AND oc.branch = tr.branch
LEFT JOIN A4M.TCARD C
  ON oc.ownerid = c.objectuid
  AND oc.branch = c.branch
  AND substr(c.pan,1,6) IN ('412778','518352')
LEFT JOIN a4m.taccgroup acc
  ON acc.code = tr.accountgroupcode
WHERE
  tr.createdate >= vStart_date
  AND tr.createdate < vEnd_date + (23/24)+(59/1440)+(59/86400)
  AND (vRetailerID IS NULL OR TER.RETAILERCODE = vRetailerID)
  AND (vMID IS NULL OR tr.IDENT = vMID)
GROUP BY
  TER.RETAILERCODE,
  tr.ident,
  tr.CREATEDATE
ORDER BY
  tr.CREATEDATE DESC
```

Now `CAD_MVISA` and `CAD_MPQR` also use `LISTAGG(DISTINCT ...)`, so if a merchant has multiple VISA or MPQR cards they'll all show in one cell separated by `; ` instead of creating duplicate rows.
