# Oracle SQL Query with Terminal and Currency Filters

- **Created:** 2025-05-19 08:34:08 UTC
- **Updated:** 2025-05-20 06:27:21 UTC
- **Messages:** 6

---

### You

and case when :vTerminal='ALL' and t.termname in ('MTF00001','MTF00002','MTF00003') then 'Y'
          when t.termname=:vTerminal then 'Y' else 'N' end = 'Y'
          AND t.TRANCODE = '132' 
          AND CASE WHEN t.TERMNAME = 'MTF00001' AND t.BAI = 'PP' THEN 'TRUE'
          WHEN t.TERMNAME = 'MTF00002' THEN 'TRUE'
          WHEN t.TERMNAME = 'MTF00003' THEN 'TRUE' ELSE 'FALSE' END = 'TRUE' -- can add curreny filter here for MTF00003
          AND t.TERMPSNAME = 'ABOA'  

when MTF00003 i want to add filter currency

oracle

### Claude

I'll help you add a currency filter specifically for the MTF00003 terminal in your Oracle SQL query. Here's the modified version with a currency filter:

*[Claude used a tool]*

I've added a currency filter for MTF00003 in the CASE statement. The key changes:

1. **Modified the condition for MTF00003**: Changed from `WHEN t.TERMNAME = 'MTF00003' THEN 'TRUE'` to `WHEN t.TERMNAME = 'MTF00003' AND t.CURRENCY = 'USD' THEN 'TRUE'`

2. **Assumed USD as the currency**: I used 'USD' as an example. You can replace this with whatever currency code you need (e.g., 'EUR', 'GBP', etc.).

If you need a different currency or want to make it configurable, you could also:

**Option 1: Use a parameter for currency**
```sql
WHEN t.TERMNAME = 'MTF00003' AND t.CURRENCY = :vCurrency THEN 'TRUE'
```

**Option 2: Allow multiple currencies**
```sql
WHEN t.TERMNAME = 'MTF00003' AND t.CURRENCY IN ('USD', 'EUR', 'GBP') THEN 'TRUE'
```

What specific currency would you like to filter for MTF00003?

### You

but we will use it procedure and sometime user dont filter so its should return all currency

### Claude

You're right! For a procedure where the currency filter is optional, you'll want to handle the case where the user doesn't specify a currency. Here's the modified version that returns all currencies when no filter is provided:

*[Claude used a tool]*

*[Claude used a tool]*

Perfect! Now the query uses `:vCurrency` as a parameter that:

1. **When `:vCurrency IS NULL`** - Returns all currencies for MTF00003 (no filter applied)
2. **When `:vCurrency` has a value** - Filters MTF00003 records to only that specific currency

This way:
- If the user calls the procedure without specifying a currency (or passes NULL), it will return all currency records for MTF00003
- If the user specifies a currency (like 'USD', 'EUR', etc.), it will only return MTF00003 records with that currency

The condition `(:vCurrency IS NULL OR t.CURRENCY = :vCurrency)` evaluates to:
- `TRUE` when no currency filter is provided (returns all)
- `TRUE` when the currency matches the specified filter
- `FALSE` when a currency filter is provided but doesn't match

### You

now we have one problem we must give value which is number we cant give null in case number is 10000 we no filter currency we return all expect it as null

### Claude

I understand the issue. If you're using a numeric value like 10000 to indicate "no filter" for the currency (since you can't pass NULL), we need to adjust the query to handle this special case. Here's how we can modify it:

*[Claude used a tool]*



Now the query is updated to handle the special case:

1. When the user passes `:vCurrency = 10000`, the condition `(:vCurrency = 10000 OR t.CURRENCY = :vCurrency)` will always evaluate to TRUE, meaning all currencies will be returned for MTF00003

2. When the user passes any other value for `:vCurrency`, only records where the currency matches that value will be returned

This way, you can use 10000 as your special "no filter" value since you mentioned you can't pass NULL to the procedure parameter.

If the currency values in your system are stored as strings (like 'USD', 'EUR'), you might also need to handle the type conversion in your procedure, depending on how your procedure is set up. If needed, you can adjust the procedure to convert the numeric parameter to the appropriate string currency code before passing it to this query.
