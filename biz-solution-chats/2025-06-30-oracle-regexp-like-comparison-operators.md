# Oracle REGEXP_LIKE Comparison Operators

- **Created:** 2025-06-30 08:14:01 UTC
- **Updated:** 2025-06-30 08:24:37 UTC
- **Messages:** 6

---

### You

in oracle user input operation like > < or other comparation operation a long with number to compare our specific column how can i handle that with REGEXP_LIKE

### Claude

You can handle user input comparison operations with `REGEXP_LIKE` by parsing the operator and value, then building dynamic SQL. Here are a few approaches:

## Approach 1: Extract Operator and Value with REGEXP_LIKE

```sql
-- Example: user input is ">100", "<50", ">=200", "!=30"
WITH user_inputs AS (
  SELECT '>100' as input FROM dual UNION ALL
  SELECT '<50' FROM dual UNION ALL
  SELECT '>=200' FROM dual UNION ALL
  SELECT '!=30' FROM dual UNION ALL
  SELECT '=25' FROM dual
)
SELECT 
  input,
  CASE 
    WHEN REGEXP_LIKE(input, '^>=\d+$') THEN 
      REGEXP_SUBSTR(input, '\d+')
    WHEN REGEXP_LIKE(input, '^<=\d+$') THEN 
      REGEXP_SUBSTR(input, '\d+')
    WHEN REGEXP_LIKE(input, '^>\d+$') THEN 
      REGEXP_SUBSTR(input, '\d+')
    WHEN REGEXP_LIKE(input, '^<\d+$') THEN 
      REGEXP_SUBSTR(input, '\d+')
    WHEN REGEXP_LIKE(input, '^!=\d+$') THEN 
      REGEXP_SUBSTR(input, '\d+')
    WHEN REGEXP_LIKE(input, '^=?\d+$') THEN 
      REGEXP_SUBSTR(input, '\d+')
  END as extracted_value,
  CASE 
    WHEN REGEXP_LIKE(input, '^>=') THEN '>='
    WHEN REGEXP_LIKE(input, '^<=') THEN '<='
    WHEN REGEXP_LIKE(input, '^>') THEN '>'
    WHEN REGEXP_LIKE(input, '^<') THEN '<'
    WHEN REGEXP_LIKE(input, '^!=') THEN '!='
    WHEN REGEXP_LIKE(input, '^=?\d+$') THEN '='
  END as operator
FROM user_inputs;
```

## Approach 2: Using REGEXP_SUBSTR to Parse Components

```sql
-- More robust parsing
SELECT 
  input,
  REGEXP_SUBSTR(input, '^(>=|<=|>|<|!=|=)?', 1, 1, NULL, 1) as operator,
  TO_NUMBER(REGEXP_SUBSTR(input, '\d+')) as value
FROM (
  SELECT '>100' as input FROM dual
);
```

## Approach 3: Practical Implementation with Dynamic WHERE Clause

```sql
-- Function to build WHERE clause condition
CREATE OR REPLACE FUNCTION build_condition(
  p_column_name VARCHAR2,
  p_user_input VARCHAR2
) RETURN VARCHAR2
IS
  v_operator VARCHAR2(10);
  v_value NUMBER;
  v_condition VARCHAR2(100);
BEGIN
  -- Extract operator
  v_operator := CASE 
    WHEN REGEXP_LIKE(p_user_input, '^>=') THEN '>='
    WHEN REGEXP_LIKE(p_user_input, '^<=') THEN '<='
    WHEN REGEXP_LIKE(p_user_input, '^>') THEN '>'
    WHEN REGEXP_LIKE(p_user_input, '^<') THEN '<'
    WHEN REGEXP_LIKE(p_user_input, '^!=') THEN '!='
    WHEN REGEXP_LIKE(p_user_input, '^=?\d+$') THEN '='
    ELSE NULL
  END;
  
  -- Extract value
  v_value := TO_NUMBER(REGEXP_SUBSTR(p_user_input, '\d+'));
  
  -- Build condition
  IF v_operator IS NOT NULL AND v_value IS NOT NULL THEN
    v_condition := p_column_name || ' ' || v_operator || ' ' || v_value;
  END IF;
  
  RETURN v_condition;
END;
/
```

## Approach 4: Complete Example with Table Query

```sql
-- Assuming you have a products table
-- User input: ">50"
DECLARE
  v_user_input VARCHAR2(20) := '>50';
  v_sql VARCHAR2(1000);
  v_operator VARCHAR2(10);
  v_value NUMBER;
BEGIN
  -- Parse input
  v_operator := CASE 
    WHEN REGEXP_LIKE(v_user_input, '^>=') THEN '>='
    WHEN REGEXP_LIKE(v_user_input, '^<=') THEN '<='
    WHEN REGEXP_LIKE(v_user_input, '^>') THEN '>'
    WHEN REGEXP_LIKE(v_user_input, '^<') THEN '<'
    WHEN REGEXP_LIKE(v_user_input, '^!=') THEN '<>'
    WHEN REGEXP_LIKE(v_user_input, '^=?\d+$') THEN '='
  END;
  
  v_value := TO_NUMBER(REGEXP_SUBSTR(v_user_input, '\d+'));
  
  -- Build dynamic SQL
  v_sql := 'SELECT * FROM products WHERE price ' || v_operator || ' ' || v_value;
  
  DBMS_OUTPUT.PUT_LINE('Generated SQL: ' || v_sql);
  
  -- Execute using EXECUTE IMMEDIATE or ref cursor
END;
/
```

## Key REGEXP_LIKE Patterns:
- `^>=\d+$` - Matches ">=123"
- `^<=\d+$` - Matches "<=123"  
- `^>\d+$` - Matches ">123"
- `^<\d+$` - Matches "<123"
- `^!=\d+$` - Matches "!=123"
- `^=?\d+$` - Matches "=123" or "123"

**Security Note**: Always validate and sanitize user input before building dynamic SQL to prevent SQL injection attacks. Consider using bind variables when possible.

### You

i want to do this when ^>=\d+$ then our column >=number

### Claude

You can achieve this using a CASE statement with REGEXP_LIKE to dynamically apply the comparison operations. Here's how:

## Method 1: Using CASE with REGEXP_LIKE in WHERE clause

```sql
SELECT *
FROM your_table
WHERE 
  CASE 
    WHEN REGEXP_LIKE(:user_input, '^>=\d+$') THEN 
      CASE WHEN your_column >= TO_NUMBER(REGEXP_SUBSTR(:user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(:user_input, '^<=\d+$') THEN 
      CASE WHEN your_column <= TO_NUMBER(REGEXP_SUBSTR(:user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(:user_input, '^>\d+$') THEN 
      CASE WHEN your_column > TO_NUMBER(REGEXP_SUBSTR(:user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(:user_input, '^<\d+$') THEN 
      CASE WHEN your_column < TO_NUMBER(REGEXP_SUBSTR(:user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(:user_input, '^!=\d+$') THEN 
      CASE WHEN your_column != TO_NUMBER(REGEXP_SUBSTR(:user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(:user_input, '^=?\d+$') THEN 
      CASE WHEN your_column = TO_NUMBER(REGEXP_SUBSTR(:user_input, '\d+')) THEN 1 ELSE 0 END
    ELSE 0
  END = 1;
```

## Method 2: More Readable Version with Subquery

```sql
WITH parsed_input AS (
  SELECT 
    :user_input as original_input,
    CASE 
      WHEN REGEXP_LIKE(:user_input, '^>=') THEN '>='
      WHEN REGEXP_LIKE(:user_input, '^<=') THEN '<='
      WHEN REGEXP_LIKE(:user_input, '^>') THEN '>'
      WHEN REGEXP_LIKE(:user_input, '^<') THEN '<'
      WHEN REGEXP_LIKE(:user_input, '^!=') THEN '!='
      WHEN REGEXP_LIKE(:user_input, '^=?\d+$') THEN '='
    END as operator,
    TO_NUMBER(REGEXP_SUBSTR(:user_input, '\d+')) as value
  FROM dual
)
SELECT t.*
FROM your_table t
CROSS JOIN parsed_input p
WHERE 
  (p.operator = '>=' AND t.your_column >= p.value) OR
  (p.operator = '<=' AND t.your_column <= p.value) OR
  (p.operator = '>' AND t.your_column > p.value) OR
  (p.operator = '<' AND t.your_column < p.value) OR
  (p.operator = '!=' AND t.your_column != p.value) OR
  (p.operator = '=' AND t.your_column = p.value);
```

## Method 3: Using PL/SQL Function (Recommended for Reusability)

```sql
CREATE OR REPLACE FUNCTION check_condition(
  p_column_value NUMBER,
  p_user_input VARCHAR2
) RETURN NUMBER
IS
BEGIN
  RETURN CASE 
    WHEN REGEXP_LIKE(p_user_input, '^>=\d+$') THEN 
      CASE WHEN p_column_value >= TO_NUMBER(REGEXP_SUBSTR(p_user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(p_user_input, '^<=\d+$') THEN 
      CASE WHEN p_column_value <= TO_NUMBER(REGEXP_SUBSTR(p_user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(p_user_input, '^>\d+$') THEN 
      CASE WHEN p_column_value > TO_NUMBER(REGEXP_SUBSTR(p_user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(p_user_input, '^<\d+$') THEN 
      CASE WHEN p_column_value < TO_NUMBER(REGEXP_SUBSTR(p_user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(p_user_input, '^!=\d+$') THEN 
      CASE WHEN p_column_value != TO_NUMBER(REGEXP_SUBSTR(p_user_input, '\d+')) THEN 1 ELSE 0 END
    WHEN REGEXP_LIKE(p_user_input, '^=?\d+$') THEN 
      CASE WHEN p_column_value = TO_NUMBER(REGEXP_SUBSTR(p_user_input, '\d+')) THEN 1 ELSE 0 END
    ELSE 0
  END;
END;
/

-- Usage:
SELECT *
FROM your_table
WHERE check_condition(your_column, :user_input) = 1;
```

## Method 4: Simple Example with Specific User Input

```sql
-- Example: user_input = '>=100'
SELECT *
FROM employees
WHERE 
  CASE 
    WHEN REGEXP_LIKE('>=100', '^>=\d+$') THEN 
      CASE WHEN salary >= TO_NUMBER(REGEXP_SUBSTR('>=100', '\d+')) THEN 1 ELSE 0 END
    ELSE 0
  END = 1;

-- This will return employees with salary >= 100
```

## Test Examples:

```sql
-- Test different inputs
SELECT 
  '>=100' as input,
  CASE WHEN 150 >= TO_NUMBER(REGEXP_SUBSTR('>=100', '\d+')) THEN 'TRUE' ELSE 'FALSE' END as result
FROM dual WHERE REGEXP_LIKE('>=100', '^>=\d+$')
UNION ALL
SELECT 
  '<50' as input,
  CASE WHEN 30 < TO_NUMBER(REGEXP_SUBSTR('<50', '\d+')) THEN 'TRUE' ELSE 'FALSE' END as result
FROM dual WHERE REGEXP_LIKE('<50', '^<\d+$');
```

The key is using `REGEXP_LIKE` to identify the pattern, `REGEXP_SUBSTR` to extract the number, and then applying the appropriate comparison operation in the CASE statement.

### You

write regex that allow input only operation with number

### Claude

Here are regex patterns that allow only operation symbols with numbers:

## Basic Operations with Numbers

```sql
-- Allows: >=123, <=456, >789, <100, !=50, =25, 123
^(>=|<=|>|<|!=|=)?\d+$
```

## More Specific Patterns

### 1. All comparison operators with required numbers
```sql
-- Allows: >=123, <=456, >789, <100, !=50, =25
-- Does NOT allow: just numbers without operators
^(>=|<=|>|<|!=|=)\d+$
```

### 2. All operators including plain numbers
```sql
-- Allows: >=123, <=456, >789, <100, !=50, =25, 123
^(>=|<=|>|<|!=|=)?\d+$
```

### 3. With optional whitespace
```sql
-- Allows spaces: >= 123, <= 456, > 789, etc.
^(>=|<=|>|<|!=|=)?\s*\d+$
```

### 4. With decimal numbers support
```sql
-- Allows: >=123.45, <100.5, =25.0
^(>=|<=|>|<|!=|=)?\d+(\.\d+)?$
```

### 5. With negative numbers support
```sql
-- Allows: >=-123, <-45, =25
^(>=|<=|>|<|!=|=)?-?\d+$
```

## Complete Oracle Implementation

```sql
-- Function to validate input
CREATE OR REPLACE FUNCTION is_valid_operation_input(p_input VARCHAR2) 
RETURN NUMBER
IS
BEGIN
  IF REGEXP_LIKE(p_input, '^(>=|<=|>|<|!=|=)?\d+$') THEN
    RETURN 1;
  ELSE
    RETURN 0;
  END IF;
END;
/

-- Usage examples:
SELECT 
  input,
  CASE WHEN REGEXP_LIKE(input, '^(>=|<=|>|<|!=|=)?\d+$') 
       THEN 'VALID' 
       ELSE 'INVALID' 
  END as validation_result
FROM (
  SELECT '>=100' as input FROM dual UNION ALL
  SELECT '<=50' FROM dual UNION ALL
  SELECT '>200' FROM dual UNION ALL
  SELECT '<75' FROM dual UNION ALL
  SELECT '!=30' FROM dual UNION ALL
  SELECT '=25' FROM dual UNION ALL
  SELECT '123' FROM dual UNION ALL
  SELECT 'abc' FROM dual UNION ALL        -- Invalid
  SELECT '>>100' FROM dual UNION ALL      -- Invalid
  SELECT '100>' FROM dual UNION ALL       -- Invalid
  SELECT '' FROM dual                     -- Invalid
);
```

## Pattern Breakdown

| Pattern | Explanation |
|---------|-------------|
| `^` | Start of string |
| `(>=\|<=\|>\|<\|!=\|=)?` | Optional operator group |
| `\d+` | One or more digits |
| `$` | End of string |

## Advanced Validation with Error Messages

```sql
CREATE OR REPLACE FUNCTION validate_operation_input(p_input VARCHAR2)
RETURN VARCHAR2
IS
BEGIN
  IF p_input IS NULL OR LENGTH(TRIM(p_input)) = 0 THEN
    RETURN 'Input cannot be empty';
  ELSIF NOT REGEXP_LIKE(p_input, '^(>=|<=|>|<|!=|=)?\d+$') THEN
    RETURN 'Invalid format. Use: >=123, <=456, >789, <100, !=50, =25, or 123';
  ELSE
    RETURN 'VALID';
  END IF;
END;
/

-- Test validation
SELECT 
  input,
  validate_operation_input(input) as validation_message
FROM (
  SELECT '>=100' as input FROM dual UNION ALL
  SELECT 'invalid' FROM dual UNION ALL
  SELECT '100abc' FROM dual UNION ALL
  SELECT '>>100' FROM dual
);
```

## If you want to be more restrictive:

```sql
-- Only allow specific operators (no plain numbers)
^(>=|<=|>|<|!=|=)\d+$

-- Only allow positive numbers
^(>=|<=|>|<|!=|=)?\d+$

-- Allow floating point numbers
^(>=|<=|>|<|!=|=)?(\d+\.?\d*|\.\d+)$

-- Allow negative and positive numbers with decimals
^(>=|<=|>|<|!=|=)?[+-]?(\d+\.?\d*|\.\d+)$
```

Choose the pattern that best fits your specific requirements!
