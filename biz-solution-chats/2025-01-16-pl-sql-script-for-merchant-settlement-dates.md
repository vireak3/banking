# PL/SQL Script for Merchant Settlement Dates

- **Created:** 2025-01-16 08:53:48 UTC
- **Updated:** 2025-01-16 10:24:36 UTC
- **Messages:** 6

---

### You

what is the purpose of this

*[Attachment: paste.txt]*

### Claude

This appears to be a PL/SQL script that manages settlement dates for merchant transactions in what seems to be a banking system. Let me break down its main purposes:

1. Main Function: The script creates a system to import and update settlement dates for merchant transactions within a specified date range. It specifically handles:
   - Merchant POS (Point of Sale) transactions
   - Transaction data from both local terminals and CYBS (CyberSource) transactions

2. Key Features:
   - Creates a dialog box where users can input a date range (limited to maximum 1 day period)
   - Generates an HTML report showing transaction details including:
     - Transaction IDs (TWO ID)
     - Terminal IDs (TID)
     - Account numbers
     - Settlement dates
     - Transaction dates
   - Stores/updates transaction information in a table called `ABA_TRN_INFO_OUTSIDE`
   - Handles both new insertions and updates of existing records

3. Business Logic:
   - Filters transactions based on specific criteria:
     - Only successful transactions (RESPCODE = 1)
     - Specific transaction codes (110, 112, 133)
     - Transactions from specific terminals and card prefixes
     - Non-reversed transactions

4. Data Processing:
   - Combines data from multiple sources (TTLG and TEXTWITRAN tables)
   - Converts transaction data into JSON format for storage
   - Tracks who made changes (clerk ID and name)
   - Maintains audit trail with timestamps

Based on the comments at the top of the file and the code structure, this appears to be a banking application, specifically for Advanced Bank of Asia Ltd. (ABA), used to manage and track merchant settlement dates for card transactions.

The script was originally created in May 2021 by Mr. LENG Ratana and later modified to add CYBS (CyberSource) transactions in July 2021.

### You

is there is any oracle view that involve

### Claude

Yes, there is a view referenced in the script. The main view used is:

`XAPP.VW_CARD_MERCHANT_STL_TRNX@FCC`

This appears to be a remote view (note the @FCC database link) in the XAPP schema that provides merchant settlement transaction data. It's used in the main query that joins with the derived table DATA_TTLG.

The view's data appears to contain these columns based on its usage in the script:
- ACCNO (Account Number)
- SET_DT (Settlement Date)
- TID (Terminal ID)
- TWO_ID (Transaction ID)
- TRN_DT (Transaction Date)

The script also creates several inline views using WITH clause (Common Table Expressions):
1. `OLD_DATA` - Gets previously processed transaction IDs
2. `ABA_PREFIX` - Gets distinct card prefixes 
3. `DATA_TTLG` - Combines transaction data from TTLG and TEXTWITRAN tables

The main query joins `VW_CARD_MERCHANT_STL_TRNX@FCC` with these derived tables to get the final transaction data that needs settlement date processing.

### You

how can we get settlement date in that code

### Claude

In this code, settlement dates (SET_DT) are obtained from the remote view `XAPP.VW_CARD_MERCHANT_STL_TRNX@FCC`. Here's how the settlement date is processed:

1. First retrieved through the main query:
```sql
SELECT ACCNO, SET_DT, TID, TWO_ID, TRN_DT
FROM XAPP.VW_CARD_MERCHANT_STL_TRNX@FCC V,DATA_TTLG T  
```

2. Then stored in JSON format:
```sql
SELECT JSON_OBJECT ( 
  'value' VALUE JSON_OBJECT(
    'two_id'     VALUE I.TWO_ID, 
    'accno'      VALUE I.ACCNO, 
    'set_dt'     VALUE TO_CHAR(I.SET_DT,'DD/MM/YYYY  HH24:MI:SS'),
    'trn_dt'     VALUE TO_CHAR(I.TRN_DT,'DD/MM/YYYY  HH24:MI:SS'),   
    'tid'        VALUE I.TID)
```

3. The code also checks for existing settlement dates in the filtering:
```sql
WITH OLD_DATA AS(
  SELECT ID FROM ABA_TRN_INFO_OUTSIDE 
  WHERE KEY= 'SETTLEMENT_DATE_BY_TWOID' 
  AND STATUS= 1
  AND JSON_VALUE(JSONEVALUE,'$.value.set_dt') IS NOT NULL
```

The settlement date appears to come from the remote view and gets stored in the `ABA_TRN_INFO_OUTSIDE` table. Looking at the code structure, this is likely populated from the bank's core settlement system through the `VW_CARD_MERCHANT_STL_TRNX` view.

The data is filtered for transactions where:
1. The transaction date is within the user-specified date range
2. The transactions match specific criteria (terminal types, transaction codes, etc.)
3. Haven't been previously processed (not in OLD_DATA)

The actual source of the settlement date would be in the definition of the `VW_CARD_MERCHANT_STL_TRNX` view, which isn't visible in this code.
