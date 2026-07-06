# SQL Code to Generate JSON

- **Created:** 2024-12-18 03:56:23 UTC
- **Updated:** 2024-12-18 03:56:39 UTC
- **Messages:** 2

---

### You

Write sql code that generates json

### Claude

I'll provide a few SQL examples that demonstrate different ways to generate JSON output using various SQL databases.

<antThinking>This is a good candidate for a code artifact as it's a substantive technical solution involving multiple code snippets.</antThinking>

<antArtifact identifier="sql-json-generation" type="application/vnd.ant.code" language="sql" title="SQL JSON Generation Techniques">
-- PostgreSQL JSON Generation Examples
-- Example 1: Basic row to JSON
SELECT row_to_json(users) AS user_json
FROM (
    SELECT id, username, email 
    FROM users 
    WHERE active = true
) users;

-- Example 2: Nested JSON objects
SELECT json_build_object(
    'user_id', u.id,
    'username', u.username,
    'contact', json_build_object(
        'email', u.email,
        'phone', u.phone_number
    ),
    'orders', (
        SELECT json_agg(
            json_build_object(
                'order_id', o.id,
                'total', o.total_amount,
                'date', o.order_date
            )
        )
        FROM orders o
        WHERE o.user_id = u.id
    )
) AS user_details
FROM users u;

-- MySQL JSON Generation (8.0+)
-- Example 3: JSON_OBJECT function
SELECT JSON_OBJECT(
    'customer_name' VALUE name,
    'total_purchases' VALUE total_spend,
    'active' VALUE is_active
) AS customer_json
FROM customers;

-- SQL Server JSON Generation
-- Example 4: FOR JSON PATH
SELECT 
    id, 
    name, 
    email,
    (SELECT id, product_name, quantity 
     FROM orders 
     WHERE orders.customer_id = customers.id
     FOR JSON PATH) AS order_details
FROM customers
FOR JSON PATH;

-- SQLite JSON Generation (with SQLite 3.38.0+)
-- Example 5: JSON functions
SELECT json_object(
    'name', first_name || ' ' || last_name,
    'age', age,
    'city', city
) AS person_json
FROM people;

-- Oracle JSON Generation (12c+)
-- Example 6: JSON_OBJECT constructor
SELECT 
    JSON_OBJECT(
        'employee_name' VALUE first_name || ' ' || last_name,
        'department' VALUE department,
        'salary' VALUE salary
    ) AS employee_json
FROM employees;
</antArtifact>

I've provided JSON generation examples for several major SQL databases:

1. PostgreSQL: Most advanced JSON generation with `row_to_json()` and `json_build_object()`
2. MySQL (8.0+): Uses `JSON_OBJECT()` function
3. SQL Server: Uses `FOR JSON PATH`
4. SQLite (3.38.0+): Basic JSON object creation
5. Oracle (12c+): JSON object constructor

Key points to note:
- Each database has slightly different JSON generation syntax
- Examples show various complexity levels from simple to nested objects
- Some methods can aggregate related records into JSON arrays
- Performance and exact syntax vary by database version

Would you like me to elaborate on any of these JSON generation techniques?
