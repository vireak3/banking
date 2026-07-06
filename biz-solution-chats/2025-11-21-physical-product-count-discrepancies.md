# Physical product count discrepancies

- **Created:** 2025-11-21 09:24:06 UTC
- **Updated:** 2025-11-21 09:24:24 UTC
- **Messages:** 2

---

### You

the total and physical product is not i identical when i count physical product 
like Total Reissued in physical product and Physical Reissue in total its not the same also the closed card as well maybe other state that not i dentical when count compare to total

*[Attachment: ]*

*[Attachment: ]*

### Claude

Looking at your two queries, I can see several issues that would cause discrepancies between the totals and the physical product breakdowns:

## Main Issues:

### 1. **Reissued Cards Logic Inconsistency**
In **Query 1** (Total):
```sql
COUNT(CASE WHEN cs.VIRTUAL = 0 AND rc.PAN IS NOT NULL THEN 1 END) AS total_physical_reissue_cards
```

In **Query 2** (By Product):
```sql
COUNT(
    CASE 
        WHEN rc.PAN IS NOT NULL 
            OR cs.parentpan IS NOT NULL 
            OR EXISTS (SELECT 1 FROM a4m.vw_fc_card b ...) 
        THEN 1 
    END
) AS total_new_reissued_physical
```

**Problem**: Query 2 has additional conditions (`parentpan` and `vw_fc_card` check) that Query 1 doesn't have, so they'll count different cards.

### 2. **Status Breakdown Logic Error in Query 2**
```sql
COUNT(CASE WHEN cs.status_code = '1' AND cs.status_code = '9' THEN 1 END) AS issued_phys_stat_closed_count
```

**Problem**: `cs.status_code = '1' AND cs.status_code = '9'` can NEVER be true! The same field cannot equal both '1' and '9' simultaneously. This means all your status breakdowns in Query 2 will return 0.

### 3. **Missing NULL Handling**
Query 2 groups by `cs.product_name` and `cs.prefix`, but if there are cards with NULL product names or prefixes, they'll be grouped separately or excluded.

## Recommended Fixes:

### Fix Query 2's Status Breakdown:
```sql
-- Remove the redundant status_code = '1' check
COUNT(CASE WHEN cs.status_code = '0' THEN 1 END) AS phys_stat_inactive_count,
COUNT(CASE WHEN cs.status_code = '1' THEN 1 END) AS phys_stat_open_count,
COUNT(CASE WHEN cs.status_code = '2' THEN 1 END) AS phys_stat_lost_count,
-- ... etc for all statuses
COUNT(CASE WHEN cs.status_code = '9' THEN 1 END) AS phys_stat_closed_count,
```

### Standardize Reissued Cards Logic:
Choose ONE definition and use it in both queries. Either:

**Option A** - Simple (matches Query 1):
```sql
COUNT(CASE WHEN rc.PAN IS NOT NULL THEN 1 END) AS total_physical_reissue_cards
```

**Option B** - Comprehensive (matches Query 2 intent):
```sql
COUNT(
    CASE 
        WHEN rc.PAN IS NOT NULL 
            OR cs.parentpan IS NOT NULL 
            OR EXISTS (SELECT 1 FROM a4m.vw_fc_card b WHERE b.request_reference_no = cs.externalid AND b.reissue_card = 'Y')
        THEN 1 
    END
) AS total_physical_reissue_cards
```

### Verify Your Totals:
After fixing Query 2, verify the sum across all products:
```sql
SELECT 
    month_key,
    SUM(total_issued_physical_by_product) as total_check,
    SUM(phys_stat_closed_count) as closed_check
    -- etc
FROM your_query_2_results
GROUP BY month_key
```

These sums should match Query 1's totals exactly.

Would you like me to provide the complete corrected Query 2?
