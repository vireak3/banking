# Exporting CLOB data from transaction query

- **Created:** 2025-10-30 02:54:14 UTC
- **Updated:** 2025-10-30 04:37:24 UTC
- **Messages:** 18

---

### You

select
t.id TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.PAN, 1, 6) || '******' || SUBSTR(t.PAN, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' ||dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name mcc,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(
        c.NAMEONCARD,
        '^[^;]+'
    ) AS customer,
   REGEXP_SUBSTR(
        to_char(ilg.MESS),  -- 1. Convert the CLOB to a character string
        '"visaRiskBasedAuthenticationScore":"(\d+)"',  -- 2. Define the pattern to find
        1,             -- 3. Start searching from the first character
        1,             -- 4. Find the first occurrence
        NULL,          -- 5. Use default match parameters
        1              -- 6. Extract the 1st "capturing group"
    ) AS visa_risk_score
from 
tla t 
left join ilg on ilg.tranid = t.id and ilg.ISINCOMING = 1
left join a4m.tcard@TWCMS c on c.pan = t.pan -- some card was no longer have in two
left join dic_country dc on t.TERMINSTCOUNTRY = dc.id
left join dic_trancode dt on dt.id = t.trancode
left join dic_respcode dr on dr.id = t.respcode
left join DIC_POSCONDITION dp on t.poscondition=dp.id
left join dic_sic mcc on t.TERMSIC = mcc.id
where  1=1
and t.trancode = '623'
and substr(t.pan,1,1) = '4'
and t.authpsname = 'ABOA'
and t.termpsname = 'ABOA'
and t.time >= to_date('01-10-2025 00:00:00','dd-mm-yyyy HH24:MI:SS')
        and t.time <= to_date('28-10-2025 23:59:59','dd-mm-yyyy HH24:MI:SS') +(23/24)+(59/1440)+(59/86400) 
;
here is the problem i cant export its all record due to clob issue 
its maximum is only 4000

and also ilg.MESS clob is xml

### Claude

The issue you're facing is that Oracle's VARCHAR2 has a 4000-byte limit (or 32767 in some contexts), and your CLOB field `ilg.MESS` exceeds this when converted to a string.

Here are several solutions:

## Solution 1: Extract Only What You Need (Recommended)

Since you're only extracting a specific value (visa_risk_score), use `DBMS_LOB.SUBSTR` to search within a reasonable chunk:

```sql
REGEXP_SUBSTR(
    DBMS_LOB.SUBSTR(ilg.MESS, 4000, 1),  -- Get first 4000 chars
    '"visaRiskBasedAuthenticationScore":"(\d+)"',
    1, 1, NULL, 1
) AS visa_risk_score
```

If the score might appear later in the CLOB, increase the length or search position:

```sql
REGEXP_SUBSTR(
    DBMS_LOB.SUBSTR(ilg.MESS, 8000, 1),  -- Get first 8000 chars
    '"visaRiskBasedAuthenticationScore":"(\d+)"',
    1, 1, NULL, 1
) AS visa_risk_score
```

## Solution 2: Use XMLType for Proper XML Parsing

Since `ilg.MESS` is XML, parse it properly instead of using regex:

```sql
EXTRACTVALUE(
    XMLTYPE(ilg.MESS),
    '//visaRiskBasedAuthenticationScore'
) AS visa_risk_score
```

Or if the XML has a more complex structure:

```sql
XMLCAST(
    XMLQUERY('$x/*/visaRiskBasedAuthenticationScore/text()'
        PASSING XMLTYPE(ilg.MESS) AS "x"
        RETURNING CONTENT)
    AS VARCHAR2(100)
) AS visa_risk_score
```

## Solution 3: Handle CLOB Conversion More Carefully

If you need to convert the entire CLOB, use `TO_CLOB` and keep it as CLOB:

```sql
REGEXP_SUBSTR(
    ilg.MESS,  -- Keep as CLOB, don't convert
    '"visaRiskBasedAuthenticationScore":"(\d+)"',
    1, 1, NULL, 1
) AS visa_risk_score
```

Oracle's `REGEXP_SUBSTR` can work directly on CLOBs without conversion.

## Complete Modified Query

```sql
SELECT
    t.id TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.PAN, 1, 6) || '******' || SUBSTR(t.PAN, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' || dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name mcc,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(c.NAMEONCARD, '^[^;]+') AS customer,
    -- FIX: Use REGEXP_SUBSTR directly on CLOB without TO_CHAR
    REGEXP_SUBSTR(
        ilg.MESS,
        '"visaRiskBasedAuthenticationScore":"(\d+)"',
        1, 1, NULL, 1
    ) AS visa_risk_score
FROM 
    tla t 
    LEFT JOIN ilg ON ilg.tranid = t.id AND ilg.ISINCOMING = 1
    LEFT JOIN a4m.tcard@TWCMS c ON c.pan = t.pan
    LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
    LEFT JOIN dic_trancode dt ON dt.id = t.trancode
    LEFT JOIN dic_respcode dr ON dr.id = t.respcode
    LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
    LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE 1=1
    AND t.trancode = '623'
    AND SUBSTR(t.pan, 1, 1) = '4'
    AND t.authpsname = 'ABOA'
    AND t.termpsname = 'ABOA'
    AND t.time >= TO_DATE('01-10-2025 00:00:00', 'dd-mm-yyyy HH24:MI:SS')
    AND t.time <= TO_DATE('28-10-2025 23:59:59', 'dd-mm-yyyy HH24:MI:SS') + (23/24) + (59/1440) + (59/86400);
```

The key change is removing `TO_CHAR()` around `ilg.MESS`, allowing Oracle to handle the CLOB natively in `REGEXP_SUBSTR`.

### You

each solution just dont work

### Claude

Let me provide more targeted solutions for the CLOB export issue:

## Solution 1: Cast the Result to VARCHAR2

```sql
CAST(
    REGEXP_SUBSTR(
        ilg.MESS,
        '"visaRiskBasedAuthenticationScore":"(\d+)"',
        1, 1, NULL, 1
    ) AS VARCHAR2(100)
) AS visa_risk_score
```

## Solution 2: Use DBMS_LOB.SUBSTR with Larger Buffer

```sql
REGEXP_SUBSTR(
    DBMS_LOB.SUBSTR(ilg.MESS, 32767, 1),
    '"visaRiskBasedAuthenticationScore":"(\d+)"',
    1, 1, NULL, 1
) AS visa_risk_score
```

## Solution 3: Remove the CLOB Column Entirely from Export

If the regex extraction isn't working, temporarily remove it:

```sql
-- Comment out or remove this line:
-- REGEXP_SUBSTR(...) AS visa_risk_score

-- And export without it, then add it back in a second query
NULL AS visa_risk_score  -- placeholder
```

## Solution 4: Use a Subquery to Pre-Process

```sql
SELECT 
    t.id TWOID,
    -- ... all your other fields ...
    ilg_data.visa_risk_score
FROM 
    tla t 
    LEFT JOIN (
        SELECT 
            tranid,
            CAST(REGEXP_SUBSTR(
                DBMS_LOB.SUBSTR(MESS, 10000, 1),
                '"visaRiskBasedAuthenticationScore":"(\d+)"',
                1, 1, NULL, 1
            ) AS VARCHAR2(50)) AS visa_risk_score
        FROM ilg 
        WHERE ISINCOMING = 1
    ) ilg_data ON ilg_data.tranid = t.id
    -- ... rest of your joins ...
```

## Solution 5: Export in Two Steps

**Query 1** - Export main data without CLOB:
```sql
-- Your original query WITHOUT the visa_risk_score column
```

**Query 2** - Export just the IDs and risk scores:
```sql
SELECT 
    t.id,
    DBMS_LOB.SUBSTR(
        REGEXP_SUBSTR(ilg.MESS, '"visaRiskBasedAuthenticationScore":"[^"]*"'),
        100
    ) AS visa_risk_score
FROM tla t
LEFT JOIN ilg ON ilg.tranid = t.id AND ilg.ISINCOMING = 1
WHERE t.trancode = '623'
-- ... same WHERE conditions
```

Then join them in Excel/your tool.

## What specific error are you getting?

Please share:
1. The exact error message you're seeing
2. What tool you're using to export (SQL Developer, Toad, script?)
3. Are ALL rows failing or just some?

This will help me give you a more precise solution.

### You

REGEXP_SUBSTR(
    DBMS_LOB.SUBSTR(ilg.MESS, 32767, 1),
    '"visaRiskBasedAuthenticationScore":"(\d+)"',
    1, 1, NULL, 1
) AS visa_risk_score

its error raw variable too long

### Claude

The "raw variable too long" error occurs because `DBMS_LOB.SUBSTR` returns a RAW type when the CLOB contains multi-byte characters. Here's the fix:

## Solution: Convert to VARCHAR2 First

```sql
REGEXP_SUBSTR(
    TO_CHAR(DBMS_LOB.SUBSTR(ilg.MESS, 4000, 1)),
    '"visaRiskBasedAuthenticationScore":"(\d+)"',
    1, 1, NULL, 1
) AS visa_risk_score
```

## Alternative: Use DBMS_LOB.SUBSTR with Smaller Chunk

Since you only need the score (probably near the beginning), use a smaller chunk:

```sql
REGEXP_SUBSTR(
    TO_CHAR(DBMS_LOB.SUBSTR(ilg.MESS, 2000, 1)),
    '"visaRiskBasedAuthenticationScore":"(\d+)"',
    1, 1, NULL, 1
) AS visa_risk_score
```

## Better Solution: Search in Chunks If Needed

If the score might be further in the XML:

```sql
COALESCE(
    REGEXP_SUBSTR(TO_CHAR(DBMS_LOB.SUBSTR(ilg.MESS, 3000, 1)), '"visaRiskBasedAuthenticationScore":"(\d+)"', 1, 1, NULL, 1),
    REGEXP_SUBSTR(TO_CHAR(DBMS_LOB.SUBSTR(ilg.MESS, 3000, 3001)), '"visaRiskBasedAuthenticationScore":"(\d+)"', 1, 1, NULL, 1),
    REGEXP_SUBSTR(TO_CHAR(DBMS_LOB.SUBSTR(ilg.MESS, 3000, 6001)), '"visaRiskBasedAuthenticationScore":"(\d+)"', 1, 1, NULL, 1)
) AS visa_risk_score
```

## Most Reliable: Use XMLType Parsing

Since it's XML, this is the proper way:

```sql
EXTRACTVALUE(
    XMLTYPE(DBMS_LOB.SUBSTR(ilg.MESS, 4000, 1)),
    '//visaRiskBasedAuthenticationScore/text()'
) AS visa_risk_score
```

Or if the XML structure is different:

```sql
EXTRACT(
    XMLTYPE(TO_CHAR(DBMS_LOB.SUBSTR(ilg.MESS, 4000, 1))),
    '//visaRiskBasedAuthenticationScore'
).getStringVal() AS visa_risk_score
```

**Try the first solution with TO_CHAR wrapping the DBMS_LOB.SUBSTR - this should resolve the "raw variable too long" error.**

### You

i got the same error

### Claude

Let's try a different approach. The issue is that we need to convert CLOB to VARCHAR2 properly:

## Solution 1: Use TO_CLOB explicitly

```sql
REGEXP_SUBSTR(
    SUBSTR(ilg.MESS, 1, 4000),
    '"visaRiskBasedAuthenticationScore":"(\d+)"',
    1, 1, NULL, 1
) AS visa_risk_score
```

## Solution 2: Use CASE to handle conversion

```sql
CASE 
    WHEN DBMS_LOB.GETLENGTH(ilg.MESS) > 0 THEN
        REGEXP_SUBSTR(
            SUBSTR(ilg.MESS, 1, 3000),
            '"visaRiskBasedAuthenticationScore":"(\d+)"',
            1, 1, NULL, 1
        )
    ELSE NULL
END AS visa_risk_score
```

## Solution 3: Use XMLQUERY for proper XML parsing

```sql
CAST(
    XMLQUERY(
        'for $i in $doc return 
         substring-before(substring-after($i, "visaRiskBasedAuthenticationScore&quot;:&quot;"), "&quot;")'
        PASSING ilg.MESS AS "doc"
        RETURNING CONTENT
    ).getStringVal() AS VARCHAR2(100)
) AS visa_risk_score
```

## Solution 4: Create a Function (Most Reliable)

Create this function first:

```sql
CREATE OR REPLACE FUNCTION extract_visa_score(p_clob CLOB) 
RETURN VARCHAR2 IS
    v_chunk VARCHAR2(4000);
BEGIN
    IF p_clob IS NULL THEN
        RETURN NULL;
    END IF;
    
    v_chunk := SUBSTR(p_clob, 1, 4000);
    
    RETURN REGEXP_SUBSTR(
        v_chunk,
        '"visaRiskBasedAuthenticationScore":"(\d+)"',
        1, 1, NULL, 1
    );
EXCEPTION
    WHEN OTHERS THEN
        RETURN NULL;
END;
/
```

Then use it in your query:

```sql
extract_visa_score(ilg.MESS) AS visa_risk_score
```

**Try Solution 1 first (using SUBSTR directly on CLOB) - this should work without the RAW conversion issue.**

### You

i dont have permission to create Create a Function and most above cant convert clob to char since its has maximum

### Claude

I understand - you can't create functions and the CLOB is too large to convert. Let's try a workaround that doesn't require conversion:

## Solution: Use INSTR to Find Position, Then Extract Small Chunk

```sql
CASE 
    WHEN DBMS_LOB.INSTR(ilg.MESS, '"visaRiskBasedAuthenticationScore"') > 0 THEN
        REGEXP_SUBSTR(
            DBMS_LOB.SUBSTR(
                ilg.MESS, 
                200, 
                DBMS_LOB.INSTR(ilg.MESS, '"visaRiskBasedAuthenticationScore"')
            ),
            '(\d+)',
            1, 1, NULL, 1
        )
    ELSE NULL
END AS visa_risk_score
```

This:
1. Finds the position of the string
2. Extracts only 200 characters starting from that position
3. Then regex matches just the number

## Alternative: Even Simpler - Just Get the Number

```sql
CASE 
    WHEN DBMS_LOB.INSTR(ilg.MESS, '"visaRiskBasedAuthenticationScore":"') > 0 THEN
        SUBSTR(
            ilg.MESS,
            DBMS_LOB.INSTR(ilg.MESS, '"visaRiskBasedAuthenticationScore":"') + 33,
            3
        )
    ELSE NULL
END AS visa_risk_score
```

This extracts just 3 characters (the score) starting right after `"visaRiskBasedAuthenticationScore":"`.

## If Those Still Fail: Remove the Column Entirely

Just export without the visa_risk_score for now:

```sql
-- Comment out this entire section:
/*
REGEXP_SUBSTR(
    ...
) AS visa_risk_score
*/
```

And add a simple placeholder:

```sql
NULL AS visa_risk_score
```

**Try the first INSTR solution - it only extracts 200 bytes from the exact location, so it shouldn't hit the size limit.**

### You

can we create temporary procedure just for our case

### Claude

Yes! You can create a temporary procedure that will be dropped after use. Here's how:

## Step 1: Create the Procedure

```sql
CREATE OR REPLACE PROCEDURE temp_export_visa_scores AS
BEGIN
    FOR rec IN (
        SELECT
            t.id TWOID,
            t.time,
            t.type AS transaction_type,
            t.trancode || ' - ' || dt.name AS transaction_code,
            t.amount AS Analysis_Amount,
            SUBSTR(t.PAN, 1, 6) || '******' || SUBSTR(t.PAN, -4) AS pan,
            t.termowner,
            t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
            t.TERMINSTID AS Acquirer_BIN,
            t.respcode || ' - ' || dr.name AS Response_Code,
            t.declinereason,
            t.termsic || ' - ' || mcc.name mcc,
            t.poscondition || ' - ' || dp.name AS post_condition_code,
            CASE LENGTH(t.posentrymode)
                WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
                WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
                WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
            END AS posentrymode,
            t.TERMRETAILERNAME AS Merchant_Name,
            REGEXP_SUBSTR(c.NAMEONCARD, '^[^;]+') AS customer,
            ilg.MESS AS clob_data,
            ilg.tranid
        FROM 
            tla t 
            LEFT JOIN ilg ON ilg.tranid = t.id AND ilg.ISINCOMING = 1
            LEFT JOIN a4m.tcard@TWCMS c ON c.pan = t.pan
            LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
            LEFT JOIN dic_trancode dt ON dt.id = t.trancode
            LEFT JOIN dic_respcode dr ON dr.id = t.respcode
            LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
            LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
        WHERE 1=1
            AND t.trancode = '623'
            AND SUBSTR(t.pan, 1, 1) = '4'
            AND t.authpsname = 'ABOA'
            AND t.termpsname = 'ABOA'
            AND t.time >= TO_DATE('01-10-2025 00:00:00', 'dd-mm-yyyy HH24:MI:SS')
            AND t.time <= TO_DATE('28-10-2025 23:59:59', 'dd-mm-yyyy HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    ) LOOP
        DECLARE
            v_visa_score VARCHAR2(100);
            v_pos NUMBER;
            v_chunk VARCHAR2(500);
        BEGIN
            IF rec.clob_data IS NOT NULL THEN
                v_pos := DBMS_LOB.INSTR(rec.clob_data, '"visaRiskBasedAuthenticationScore":"');
                
                IF v_pos > 0 THEN
                    DBMS_LOB.READ(rec.clob_data, 100, v_pos + 33, v_chunk);
                    v_visa_score := REGEXP_SUBSTR(v_chunk, '^\d+');
                ELSE
                    v_visa_score := NULL;
                END IF;
            ELSE
                v_visa_score := NULL;
            END IF;
            
            DBMS_OUTPUT.PUT_LINE(
                rec.TWOID || '|' ||
                TO_CHAR(rec.time, 'DD-MON-YYYY HH24:MI:SS') || '|' ||
                rec.transaction_type || '|' ||
                rec.transaction_code || '|' ||
                rec.Analysis_Amount || '|' ||
                rec.pan || '|' ||
                rec.termowner || '|' ||
                rec.Acquirer_Country || '|' ||
                rec.Acquirer_BIN || '|' ||
                rec.Response_Code || '|' ||
                rec.declinereason || '|' ||
                rec.mcc || '|' ||
                rec.post_condition_code || '|' ||
                rec.posentrymode || '|' ||
                rec.Merchant_Name || '|' ||
                rec.customer || '|' ||
                v_visa_score
            );
        END;
    END LOOP;
END;
/
```

## Step 2: Execute the Procedure

```sql
SET SERVEROUTPUT ON SIZE UNLIMITED
EXEC temp_export_visa_scores;
```

## Step 3: Drop the Procedure When Done

```sql
DROP PROCEDURE temp_export_visa_scores;
```

## Alternative: Even Simpler - Anonymous PL/SQL Block

You don't even need a procedure, just run this directly:

```sql
SET SERVEROUTPUT ON SIZE UNLIMITED

DECLARE
    v_visa_score VARCHAR2(100);
    v_pos NUMBER;
    v_chunk VARCHAR2(500);
BEGIN
    FOR rec IN (
        -- YOUR ENTIRE SELECT QUERY HERE (without the visa_risk_score column)
        SELECT
            t.id TWOID,
            ilg.MESS AS clob_data
            -- ... add other columns ...
        FROM tla t
        LEFT JOIN ilg ON ilg.tranid = t.id AND ilg.ISINCOMING = 1
        -- ... rest of your query ...
    ) LOOP
        v_visa_score := NULL;
        
        IF rec.clob_data IS NOT NULL THEN
            v_pos := DBMS_LOB.INSTR(rec.clob_data, '"visaRiskBasedAuthenticationScore":"');
            
            IF v_pos > 0 THEN
                DBMS_LOB.READ(rec.clob_data, 100, v_pos + 33, v_chunk);
                v_visa_score := REGEXP_SUBSTR(v_chunk, '^\d+');
            END IF;
        END IF;
        
        -- Print the result
        DBMS_OUTPUT.PUT_LINE(rec.TWOID || '|' || v_visa_score);
    END LOOP;
END;
/
```

The anonymous block doesn't require CREATE privileges. Which approach would you prefer?

### You

CREATE OR REPLACE PROCEDURE we cant dont have permission but normal pl/sql can

### Claude

Perfect! Let's use an anonymous PL/SQL block then. Here's the complete solution:

```sql
SET SERVEROUTPUT ON SIZE UNLIMITED

DECLARE
    v_visa_score VARCHAR2(100);
    v_pos NUMBER;
    v_chunk VARCHAR2(500);
BEGIN
    FOR rec IN (
        SELECT
            t.id TWOID,
            t.time,
            t.type AS transaction_type,
            t.trancode || ' - ' || dt.name AS transaction_code,
            t.amount AS Analysis_Amount,
            SUBSTR(t.PAN, 1, 6) || '******' || SUBSTR(t.PAN, -4) AS pan,
            t.termowner,
            t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
            t.TERMINSTID AS Acquirer_BIN,
            t.respcode || ' - ' || dr.name AS Response_Code,
            t.declinereason,
            t.termsic || ' - ' || mcc.name mcc,
            t.poscondition || ' - ' || dp.name AS post_condition_code,
            CASE LENGTH(t.posentrymode)
                WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
                WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
                WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
            END AS posentrymode,
            t.TERMRETAILERNAME AS Merchant_Name,
            REGEXP_SUBSTR(c.NAMEONCARD, '^[^;]+') AS customer,
            ilg.MESS AS clob_data
        FROM 
            tla t 
            LEFT JOIN ilg ON ilg.tranid = t.id AND ilg.ISINCOMING = 1
            LEFT JOIN a4m.tcard@TWCMS c ON c.pan = t.pan
            LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
            LEFT JOIN dic_trancode dt ON dt.id = t.trancode
            LEFT JOIN dic_respcode dr ON dr.id = t.respcode
            LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
            LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
        WHERE 1=1
            AND t.trancode = '623'
            AND SUBSTR(t.pan, 1, 1) = '4'
            AND t.authpsname = 'ABOA'
            AND t.termpsname = 'ABOA'
            AND t.time >= TO_DATE('01-10-2025 00:00:00', 'dd-mm-yyyy HH24:MI:SS')
            AND t.time <= TO_DATE('28-10-2025 23:59:59', 'dd-mm-yyyy HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    ) LOOP
        -- Extract visa risk score from CLOB
        v_visa_score := NULL;
        
        IF rec.clob_data IS NOT NULL THEN
            BEGIN
                v_pos := DBMS_LOB.INSTR(rec.clob_data, '"visaRiskBasedAuthenticationScore":"');
                
                IF v_pos > 0 THEN
                    DBMS_LOB.READ(rec.clob_data, 100, v_pos + 33, v_chunk);
                    v_visa_score := REGEXP_SUBSTR(v_chunk, '^\d+');
                END IF;
            EXCEPTION
                WHEN OTHERS THEN
                    v_visa_score := NULL;
            END;
        END IF;
        
        -- Output as pipe-delimited
        DBMS_OUTPUT.PUT_LINE(
            rec.TWOID || '|' ||
            TO_CHAR(rec.time, 'DD-MON-YYYY HH24:MI:SS') || '|' ||
            NVL(rec.transaction_type, '') || '|' ||
            NVL(rec.transaction_code, '') || '|' ||
            NVL(TO_CHAR(rec.Analysis_Amount), '') || '|' ||
            NVL(rec.pan, '') || '|' ||
            NVL(rec.termowner, '') || '|' ||
            NVL(rec.Acquirer_Country, '') || '|' ||
            NVL(rec.Acquirer_BIN, '') || '|' ||
            NVL(rec.Response_Code, '') || '|' ||
            NVL(rec.declinereason, '') || '|' ||
            NVL(rec.mcc, '') || '|' ||
            NVL(rec.post_condition_code, '') || '|' ||
            NVL(rec.posentrymode, '') || '|' ||
            NVL(rec.Merchant_Name, '') || '|' ||
            NVL(rec.customer, '') || '|' ||
            NVL(v_visa_score, '')
        );
    END LOOP;
    
    DBMS_OUTPUT.PUT_LINE('--- Completed ---');
END;
/
```

**To export the results:**

1. Run this in SQL*Plus, SQL Developer, or Toad
2. Copy the output from the DBMS_OUTPUT window
3. Paste into a text file
4. Import into Excel as pipe-delimited

**If you prefer CSV format**, change the delimiter:

```sql
DBMS_OUTPUT.PUT_LINE(
    rec.TWOID || ',' ||
    -- ... use comma instead of pipe
);
```

**Or if you want tab-delimited:**

```sql
DBMS_OUTPUT.PUT_LINE(
    rec.TWOID || CHR(9) ||
    -- ... CHR(9) is tab character
);
```

This should work without any permission issues and handle the CLOB properly by reading only the specific part needed!

### You

sorry my bad its blob on clob 

here is how ilg.MESS look like

HTTP/1.1 200 OK
Accept: text/xml, text/html, image/gif, image/jpeg, *; q=.2, */*; q=.2
Cache-Control: no-cache
Close: false
Connection: keep-alive
Content-Length: 2273
Content-Type: text/xml; charset=utf-8
Host: twoapp.ababank.com:6111
Pragma: no-cache
User-Agent: Java/1.8.0_461
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"><SOAP-ENV:Header/><SOAP-ENV:Body><Tran><Request InitiatorRid="ACS" Kind="TdsPrepareAuth" LifePhase="Single" LocalTime="2025-10-13T21:36:59.034+07:00" NetworkRid="VISA" ProcessorInstRid="ABOA"><Parties><Cust Presence="true"><Token Kind="Card"><Card ExpDate="2028-04-01T00:00:00" Pan="428609******0949"><Tds NetworkType="VISA"/></Card></Token></Cust><Term AcquirerRid="490602"><Caps DeviceCategory="02"/><Owner Country="410" Mcc="5969" MerchantRid="10091288" MerchantTitle="NEXONESOFT" Rid="EXIMBAY" Title="EXIMBAY" Url="https://secureapi.ext.eximbay.com:443"/></Term></Parties><Match Key="1C9714AACACE0AFCDBC7C6B8FC76E43D51E20B3C6586B21631EC75B230B1CFF850f6a607-eabb-4382-8ea9-7e1e0a20aac7" Nrn="50f6a607-eabb-4382-8ea9-7e1e0a20aac7" Rrn="def8ad6b-e511-4514-a4b5-ee0c6128c443"/><Moneys><Cust Amt="2.88" Ccy="840"/></Moneys><Specific><Tds Version="2.2.0"><Extensions><Extension criticalityIndicator="false" id="A000000003-002" name="Visa Risk Based Authentication Score Extension">{"version":"1.0","visaRiskBasedAuthenticationScore":"19"}</Extension></Extensions><CardholderInfo><Emails><Email>taatoch@gmail.com</Email></Emails><HomeAddress RecipientName="Sathya Munineath"/></CardholderInfo><TranDetails BrowserAcceptHeaders="text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8" BrowserColorDepth="32" BrowserInfo="eyJ2ZXJzaW9uIjoiMS4wIn0=" BrowserIpAddress="175.100.53.246" BrowserJavaEnabled="true" BrowserJavascriptEnabled="true" BrowserLanguage="en-US" BrowserScreenHeight="610" BrowserScreenWidth="435" BrowserTimeZone="-480" BrowserUserAgent="Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 Safari/0" DsReferenceNumber="VISA.V 17 0003" MessageCategory="01" PurchaseDate="20251013143657" TdsReqAuthIndicator="01" TdsServerTranId="c3972c70-6918-450a-b58e-cb4f6325d0ef"/></Tds></Specific></Request></Tran></SOAP-ENV:Body></SOAP-ENV:Envelope>

### Claude

Ah! It's a BLOB, not a CLOB! That changes everything. BLOBs store binary data, so we need to convert it to text first.

Here's the corrected anonymous PL/SQL block:

```sql
SET SERVEROUTPUT ON SIZE UNLIMITED

DECLARE
    v_visa_score VARCHAR2(100);
    v_pos NUMBER;
    v_text_chunk VARCHAR2(32767);
    v_blob_length NUMBER;
BEGIN
    FOR rec IN (
        SELECT
            t.id TWOID,
            t.time,
            t.type AS transaction_type,
            t.trancode || ' - ' || dt.name AS transaction_code,
            t.amount AS Analysis_Amount,
            SUBSTR(t.PAN, 1, 6) || '******' || SUBSTR(t.PAN, -4) AS pan,
            t.termowner,
            t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
            t.TERMINSTID AS Acquirer_BIN,
            t.respcode || ' - ' || dr.name AS Response_Code,
            t.declinereason,
            t.termsic || ' - ' || mcc.name mcc,
            t.poscondition || ' - ' || dp.name AS post_condition_code,
            CASE LENGTH(t.posentrymode)
                WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
                WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
                WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
            END AS posentrymode,
            t.TERMRETAILERNAME AS Merchant_Name,
            REGEXP_SUBSTR(c.NAMEONCARD, '^[^;]+') AS customer,
            ilg.MESS AS blob_data
        FROM 
            tla t 
            LEFT JOIN ilg ON ilg.tranid = t.id AND ilg.ISINCOMING = 1
            LEFT JOIN a4m.tcard@TWCMS c ON c.pan = t.pan
            LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
            LEFT JOIN dic_trancode dt ON dt.id = t.trancode
            LEFT JOIN dic_respcode dr ON dr.id = t.respcode
            LEFT JOIN DIC_POSCONDITION dp ON t.poscondition = dp.id
            LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
        WHERE 1=1
            AND t.trancode = '623'
            AND SUBSTR(t.pan, 1, 1) = '4'
            AND t.authpsname = 'ABOA'
            AND t.termpsname = 'ABOA'
            AND t.time >= TO_DATE('01-10-2025 00:00:00', 'dd-mm-yyyy HH24:MI:SS')
            AND t.time <= TO_DATE('28-10-2025 23:59:59', 'dd-mm-yyyy HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    ) LOOP
        -- Extract visa risk score from BLOB
        v_visa_score := NULL;
        
        IF rec.blob_data IS NOT NULL THEN
            BEGIN
                v_blob_length := DBMS_LOB.GETLENGTH(rec.blob_data);
                
                -- Convert BLOB to VARCHAR2 (read up to 32K bytes)
                IF v_blob_length > 0 THEN
                    v_text_chunk := UTL_RAW.CAST_TO_VARCHAR2(
                        DBMS_LOB.SUBSTR(rec.blob_data, LEAST(v_blob_length, 32767), 1)
                    );
                    
                    -- Extract the visa score
                    v_visa_score := REGEXP_SUBSTR(
                        v_text_chunk,
                        '"visaRiskBasedAuthenticationScore":"(\d+)"',
                        1, 1, NULL, 1
                    );
                END IF;
            EXCEPTION
                WHEN OTHERS THEN
                    v_visa_score := NULL;
            END;
        END IF;
        
        -- Output as pipe-delimited
        DBMS_OUTPUT.PUT_LINE(
            rec.TWOID || '|' ||
            TO_CHAR(rec.time, 'DD-MON-YYYY HH24:MI:SS') || '|' ||
            NVL(rec.transaction_type, '') || '|' ||
            NVL(rec.transaction_code, '') || '|' ||
            NVL(TO_CHAR(rec.Analysis_Amount), '') || '|' ||
            NVL(rec.pan, '') || '|' ||
            NVL(rec.termowner, '') || '|' ||
            NVL(rec.Acquirer_Country, '') || '|' ||
            NVL(rec.Acquirer_BIN, '') || '|' ||
            NVL(rec.Response_Code, '') || '|' ||
            NVL(rec.declinereason, '') || '|' ||
            NVL(rec.mcc, '') || '|' ||
            NVL(rec.post_condition_code, '') || '|' ||
            NVL(rec.posentrymode, '') || '|' ||
            NVL(rec.Merchant_Name, '') || '|' ||
            NVL(rec.customer, '') || '|' ||
            NVL(v_visa_score, '')
        );
    END LOOP;
    
    DBMS_OUTPUT.PUT_LINE('--- Completed ---');
END;
/
```

## Or, even simpler - use it directly in your SELECT query:

```sql
SELECT
    t.id TWOID,
    t.time,
    t.type AS transaction_type,
    t.trancode || ' - ' || dt.name AS transaction_code,
    t.amount AS Analysis_Amount,
    SUBSTR(t.PAN, 1, 6) || '******' || SUBSTR(t.PAN, -4) AS pan,
    t.termowner,
    t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
    t.TERMINSTID AS Acquirer_BIN,
    t.respcode || ' - ' ||dr.name AS Response_Code,
    t.declinereason,
    t.termsic || ' - ' || mcc.name mcc,
    t.poscondition || ' - ' || dp.name AS post_condition_code,
    CASE LENGTH(t.posentrymode)
        WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
        WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
        WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
    END AS posentrymode,
    t.TERMRETAILERNAME AS Merchant_Name,
    REGEXP_SUBSTR(c.NAMEONCARD, '^[^;]+') AS customer,
    REGEXP_SUBSTR(
        UTL_RAW.CAST_TO_VARCHAR2(DBMS_LOB.SUBSTR(ilg.MESS, 10000, 1)),
        '"visaRiskBasedAuthenticationScore":"(\d+)"',
        1, 1, NULL, 1
    ) AS visa_risk_score
FROM 
    tla t 
    LEFT JOIN ilg ON ilg.tranid = t.id AND ilg.ISINCOMING = 1
    LEFT JOIN a4m.tcard@TWCMS c ON c.pan = t.pan
    LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
    LEFT JOIN dic_trancode dt ON dt.id = t.trancode
    LEFT JOIN dic_respcode dr ON dr.id = t.respcode
    LEFT JOIN DIC_POSCONDITION dp ON t.poscondition=dp.id
    LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
WHERE 1=1
    AND t.trancode = '623'
    AND SUBSTR(t.pan,1,1) = '4'
    AND t.authpsname = 'ABOA'
    AND t.termpsname = 'ABOA'
    AND t.time >= TO_DATE('01-10-2025 00:00:00','dd-mm-yyyy HH24:MI:SS')
    AND t.time <= TO_DATE('28-10-2025 23:59:59','dd-mm-yyyy HH24:MI:SS') + (23/24) + (59/1440) + (59/86400);
```

The key is **`UTL_RAW.CAST_TO_VARCHAR2`** which converts BLOB to text!

### You

UTL_RAW.CAST_TO_VARCHAR2

the error its say raw value length is too long

### Claude

The issue is that `UTL_RAW.CAST_TO_VARCHAR2` has a 32KB limit. Let's use a different approach - convert smaller chunks:

## Solution: Use UTL_RAW with smaller chunk size

```sql
REGEXP_SUBSTR(
    UTL_RAW.CAST_TO_VARCHAR2(DBMS_LOB.SUBSTR(ilg.MESS, 4000, 1)),
    '"visaRiskBasedAuthenticationScore":"(\d+)"',
    1, 1, NULL, 1
) AS visa_risk_score
```

## Or better: Search for the position first, then extract only that part

```sql
CASE 
    WHEN DBMS_LOB.INSTR(ilg.MESS, UTL_RAW.CAST_TO_RAW('"visaRiskBasedAuthenticationScore"')) > 0 THEN
        REGEXP_SUBSTR(
            UTL_RAW.CAST_TO_VARCHAR2(
                DBMS_LOB.SUBSTR(
                    ilg.MESS, 
                    200, 
                    DBMS_LOB.INSTR(ilg.MESS, UTL_RAW.CAST_TO_RAW('"visaRiskBasedAuthenticationScore"'))
                )
            ),
            '(\d+)',
            1, 1, NULL, 1
        )
    ELSE NULL
END AS visa_risk_score
```

## Most reliable: Use the PL/SQL block with chunked reading

```sql
SET SERVEROUTPUT ON SIZE UNLIMITED

DECLARE
    v_visa_score VARCHAR2(100);
    v_pos NUMBER;
    v_search_pattern RAW(100);
    v_chunk RAW(500);
    v_text VARCHAR2(1000);
BEGIN
    v_search_pattern := UTL_RAW.CAST_TO_RAW('"visaRiskBasedAuthenticationScore":"');
    
    FOR rec IN (
        SELECT
            t.id TWOID,
            t.time,
            t.type AS transaction_type,
            t.trancode || ' - ' || dt.name AS transaction_code,
            t.amount AS Analysis_Amount,
            SUBSTR(t.PAN, 1, 6) || '******' || SUBSTR(t.PAN, -4) AS pan,
            t.termowner,
            t.TERMINSTCOUNTRY || ' - ' || dc.name AS Acquirer_Country,
            t.TERMINSTID AS Acquirer_BIN,
            t.respcode || ' - ' ||dr.name AS Response_Code,
            t.declinereason,
            t.termsic || ' - ' || mcc.name mcc,
            t.poscondition || ' - ' || dp.name AS post_condition_code,
            CASE LENGTH(t.posentrymode)
                WHEN 1 THEN DECODE(t.posentrymode, 0, 'unknown', 1, 'PIN ACCEPTED', 2, 'CANNOT ACCEPT PIN', '')
                WHEN 2 THEN DECODE(SUBSTR(t.posentrymode, 1, 1), 1, '1-manual key entry', 2, '2-mag stripe read, CVV not reliable', 5, '5-EMV transaction, CVV reliable', 7, '7-contactless EMV', 0, '0-unknown or no terminal', '')
                WHEN 3 THEN DECODE(SUBSTR(t.posentrymode, 1, 2), 90, '90-mag stripe read, CVV reliable', 91, '91-contactless magnetic stripe data', 95, '95-ICC, CVV not reliable', '')
            END AS posentrymode,
            t.TERMRETAILERNAME AS Merchant_Name,
            REGEXP_SUBSTR(c.NAMEONCARD, '^[^;]+') AS customer,
            ilg.MESS AS blob_data
        FROM 
            tla t 
            LEFT JOIN ilg ON ilg.tranid = t.id AND ilg.ISINCOMING = 1
            LEFT JOIN a4m.tcard@TWCMS c ON c.pan = t.pan
            LEFT JOIN dic_country dc ON t.TERMINSTCOUNTRY = dc.id
            LEFT JOIN dic_trancode dt ON dt.id = t.trancode
            LEFT JOIN dic_respcode dr ON dr.id = t.respcode
            LEFT JOIN DIC_POSCONDITION dp ON t.poscondition=dp.id
            LEFT JOIN dic_sic mcc ON t.TERMSIC = mcc.id
        WHERE 1=1
            AND t.trancode = '623'
            AND SUBSTR(t.pan,1,1) = '4'
            AND t.authpsname = 'ABOA'
            AND t.termpsname = 'ABOA'
            AND t.time >= TO_DATE('01-10-2025 00:00:00','dd-mm-yyyy HH24:MI:SS')
            AND t.time <= TO_DATE('28-10-2025 23:59:59','dd-mm-yyyy HH24:MI:SS') + (23/24) + (59/1440) + (59/86400)
    ) LOOP
        v_visa_score := NULL;
        
        IF rec.blob_data IS NOT NULL THEN
            BEGIN
                -- Find position of the search string
                v_pos := DBMS_LOB.INSTR(rec.blob_data, v_search_pattern, 1, 1);
                
                IF v_pos > 0 THEN
                    -- Read 300 bytes starting from that position
                    v_chunk := DBMS_LOB.SUBSTR(rec.blob_data, 300, v_pos);
                    
                    -- Convert to text
                    v_text := UTL_RAW.CAST_TO_VARCHAR2(v_chunk);
                    
                    -- Extract just the number
                    v_visa_score := REGEXP_SUBSTR(v_text, '(\d+)', 1, 1, NULL, 1);
                END IF;
            EXCEPTION
                WHEN OTHERS THEN
                    v_visa_score := 'ERROR';
            END;
        END IF;
        
        -- Output as pipe-delimited
        DBMS_OUTPUT.PUT_LINE(
            rec.TWOID || '|' ||
            TO_CHAR(rec.time, 'DD-MON-YYYY HH24:MI:SS') || '|' ||
            NVL(rec.transaction_type, '') || '|' ||
            NVL(rec.transaction_code, '') || '|' ||
            NVL(TO_CHAR(rec.Analysis_Amount), '') || '|' ||
            NVL(rec.pan, '') || '|' ||
            NVL(rec.termowner, '') || '|' ||
            NVL(rec.Acquirer_Country, '') || '|' ||
            NVL(rec.Acquirer_BIN, '') || '|' ||
            NVL(rec.Response_Code, '') || '|' ||
            NVL(rec.declinereason, '') || '|' ||
            NVL(rec.mcc, '') || '|' ||
            NVL(rec.post_condition_code, '') || '|' ||
            NVL(rec.posentrymode, '') || '|' ||
            NVL(rec.Merchant_Name, '') || '|' ||
            NVL(rec.customer, '') || '|' ||
            NVL(v_visa_score, '')
        );
    END LOOP;
    
    DBMS_OUTPUT.PUT_LINE('--- Completed ---');
END;
/
```

The PL/SQL block approach is your best bet because it:
1. Finds the exact position of the text we need
2. Reads only 300 bytes from that position
3. Converts just that small chunk to text
4. Extracts the score

This avoids the "raw value length too long" error by never converting more than 300 bytes at once.
