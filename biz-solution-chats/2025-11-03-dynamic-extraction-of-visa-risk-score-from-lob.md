# Dynamic extraction of visa risk score from LOB

- **Created:** 2025-11-03 02:42:44 UTC
- **Updated:** 2025-11-03 02:43:56 UTC
- **Messages:** 6

---

### You

```plsql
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

this code is not dynamic yet please make its dynamic
```

### Claude

I'll help you make this code more dynamic by creating a reusable function. Here are two approaches:

## Option 1: Parameterized Function

```plsql
CREATE OR REPLACE FUNCTION extract_json_numeric_value(
    p_clob IN CLOB,
    p_json_field IN VARCHAR2,
    p_search_length IN NUMBER DEFAULT 200
) RETURN VARCHAR2
IS
    v_position NUMBER;
    v_substring VARCHAR2(4000);
BEGIN
    -- Find the position of the JSON field
    v_position := DBMS_LOB.INSTR(
        p_clob, 
        UTL_RAW.CAST_TO_RAW('"' || p_json_field || '"')
    );
    
    -- If field exists, extract the numeric value
    IF v_position > 0 THEN
        v_substring := UTL_RAW.CAST_TO_VARCHAR2(
            DBMS_LOB.SUBSTR(
                p_clob,
                p_search_length,
                v_position
            )
        );
        
        RETURN REGEXP_SUBSTR(v_substring, '(\d+)', 1, 1, NULL, 1);
    ELSE
        RETURN NULL;
    END IF;
EXCEPTION
    WHEN OTHERS THEN
        RETURN NULL;
END;
/
```

**Usage:**
```plsql
SELECT 
    extract_json_numeric_value(ilg.MESS, 'visaRiskBasedAuthenticationScore') AS visa_risk_score,
    extract_json_numeric_value(ilg.MESS, 'transactionAmount') AS transaction_amount,
    extract_json_numeric_value(ilg.MESS, 'merchantId') AS merchant_id
FROM your_table ilg;
```

## Option 2: Generic Value Extractor (handles any data type)

```plsql
CREATE OR REPLACE FUNCTION extract_json_value(
    p_clob IN CLOB,
    p_json_field IN VARCHAR2,
    p_search_length IN NUMBER DEFAULT 500,
    p_value_pattern IN VARCHAR2 DEFAULT ':\s*"?([^",}]+)"?'
) RETURN VARCHAR2
IS
    v_position NUMBER;
    v_substring VARCHAR2(4000);
BEGIN
    v_position := DBMS_LOB.INSTR(
        p_clob, 
        UTL_RAW.CAST_TO_RAW('"' || p_json_field || '"')
    );
    
    IF v_position > 0 THEN
        v_substring := UTL_RAW.CAST_TO_VARCHAR2(
            DBMS_LOB.SUBSTR(p_clob, p_search_length, v_position)
        );
        
        RETURN TRIM(
            REGEXP_SUBSTR(
                v_substring,
                '"' || p_json_field || '"' || p_value_pattern,
                1, 1, NULL, 1
            )
        );
    ELSE
        RETURN NULL;
    END IF;
EXCEPTION
    WHEN OTHERS THEN
        RETURN NULL;
END;
/
```

**Usage:**
```plsql
SELECT 
    extract_json_value(ilg.MESS, 'visaRiskBasedAuthenticationScore') AS visa_risk_score,
    extract_json_value(ilg.MESS, 'customerName') AS customer_name,
    extract_json_value(ilg.MESS, 'status') AS status
FROM your_table ilg;
```

## Option 3: Modern Approach with JSON_VALUE (Oracle 12c+)

If you're on Oracle 12c or higher, consider using native JSON functions:

```plsql
SELECT 
    JSON_VALUE(ilg.MESS, '$.visaRiskBasedAuthenticationScore') AS visa_risk_score
FROM your_table ilg;
```

**Key improvements:**
- ✅ Reusable across multiple fields
- ✅ Parameterized field names
- ✅ Adjustable search length
- ✅ Error handling included
- ✅ Cleaner, more maintainable code

Which approach would work best for your use case?

### You

just write sql its blob and its data is xml

### Claude

Here's a dynamic SQL solution for extracting values from XML stored in BLOB:

```plsql
CREATE OR REPLACE FUNCTION extract_xml_value(
    p_blob IN BLOB,
    p_xpath IN VARCHAR2,
    p_namespace IN VARCHAR2 DEFAULT NULL
) RETURN VARCHAR2
IS
    v_clob CLOB;
    v_xml XMLTYPE;
    v_result VARCHAR2(4000);
BEGIN
    -- Convert BLOB to CLOB
    v_clob := UTL_RAW.CAST_TO_VARCHAR2(DBMS_LOB.SUBSTR(p_blob, DBMS_LOB.GETLENGTH(p_blob), 1));
    
    -- Parse as XML
    v_xml := XMLTYPE(v_clob);
    
    -- Extract value using XPath
    IF p_namespace IS NOT NULL THEN
        v_result := v_xml.extract(p_xpath, p_namespace).getStringVal();
    ELSE
        v_result := v_xml.extract(p_xpath).getStringVal();
    END IF;
    
    RETURN v_result;
EXCEPTION
    WHEN OTHERS THEN
        RETURN NULL;
END;
/
```

**Usage in your query:**

```plsql
SELECT 
    extract_xml_value(ilg.MESS, '//visaRiskBasedAuthenticationScore/text()') AS visa_risk_score,
    extract_xml_value(ilg.MESS, '//transactionAmount/text()') AS transaction_amount,
    extract_xml_value(ilg.MESS, '//merchantId/text()') AS merchant_id
FROM your_table ilg;
```

## Alternative: Inline Dynamic Version (No Function)

```plsql
SELECT 
    CASE 
        WHEN DBMS_LOB.INSTR(ilg.MESS, UTL_RAW.CAST_TO_RAW('visaRiskBasedAuthenticationScore')) > 0 THEN
            XMLTYPE(UTL_RAW.CAST_TO_VARCHAR2(ilg.MESS))
            .extract('//visaRiskBasedAuthenticationScore/text()')
            .getStringVal()
        ELSE NULL
    END AS visa_risk_score
FROM your_table ilg;
```

## More Robust Version with XMLQUERY (Oracle 11g+)

```plsql
SELECT 
    XMLQUERY('//visaRiskBasedAuthenticationScore/text(

### You

just write sql its blob and its data is xml not write pl/sql

### Claude

Here's a dynamic SQL approach using a WITH clause to parameterize the field name:

```sql
WITH params AS (
    SELECT 'visaRiskBasedAuthenticationScore' AS field_name FROM DUAL
)
SELECT 
    CASE 
        WHEN DBMS_LOB.INSTR(ilg.MESS, UTL_RAW.CAST_TO_RAW('"' || p.field_name || '"')) > 0 THEN
            REGEXP_SUBSTR(
                UTL_RAW.CAST_TO_VARCHAR2(
                    DBMS_LOB.SUBSTR(
                        ilg.MESS, 
                        200, 
                        DBMS_LOB.INSTR(ilg.MESS, UTL_RAW.CAST_TO_RAW('"' || p.field_name || '"'))
                    )
                ),
                '(\d+)',
                1, 1, NULL, 1
            )
        ELSE NULL
    END AS extracted_value
FROM your_table ilg
CROSS JOIN params p;
```

Or if you want to extract **multiple fields dynamically** in one query:

```sql
WITH field_list AS (
    SELECT 'visaRiskBasedAuthenticationScore' AS field_name, 'visa_risk_score' AS column_alias FROM DUAL
    UNION ALL
    SELECT 'transactionAmount', 'transaction_amt' FROM DUAL
    UNION ALL
    SELECT 'merchantId', 'merchant_id' FROM DUAL
)
SELECT 
    ilg.primary_key_column,
    f.column_alias,
    CASE 
        WHEN DBMS_LOB.INSTR(ilg.MESS, UTL_RAW.CAST_TO_RAW('"' || f.field_name || '"')) > 0 THEN
            REGEXP_SUBSTR(
                UTL_RAW.CAST_TO_VARCHAR2(
                    DBMS_LOB.SUBSTR(
                        ilg.MESS, 
                        200, 
                        DBMS_LOB.INSTR(ilg.MESS, UTL_RAW.CAST_TO_RAW('"' || f.field_name || '"'))
                    )
                ),
                '(\d+)',
                1, 1, NULL, 1
            )
        ELSE NULL
    END AS field_value
FROM your_table ilg
CROSS JOIN field_list f;
```

**For XML data in BLOB**, use this approach instead:

```sql
WITH params AS (
    SELECT 'visaRiskBasedAuthenticationScore' AS xml_tag FROM DUAL
)
SELECT 
    EXTRACTVALUE(
        XMLTYPE(ilg.MESS),
        '//' || p.xml_tag
    ) AS extracted_value
FROM your_table ilg
CROSS JOIN params p;
```

Just change the `field_name` or `xml_tag` value in the WITH clause to extract different fields!
