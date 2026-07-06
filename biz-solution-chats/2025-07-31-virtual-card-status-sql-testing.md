# Virtual Card Status SQL Testing

- **Created:** 2025-07-31 02:07:14 UTC
- **Updated:** 2025-07-31 02:08:14 UTC
- **Messages:** 2

---

### You

WITH 

-- This CTE identifies specific cards (Pan, Mbr) that were "active" (status '1')
-- at any point on or before '14/07/2025 23:59:59', based on tCardLog or tcard fallback.
GET_ACTIVE_CARDS_BEFORE_CUTOFF AS (
    select c.Pan, c.Mbr, c.IDCLIENT,c.cardproduct,c.branch,nvl(tab.stat, c.CRD_STAT) CRD_STAT,
        tab.log_event_date,c.UPDATEDATE,c.Crd_Stat as stat_now
                    from a4m.tcard c,
                        (select  Pan as pan2, Mbr, substr(Eventkey,1,1) stat, EVENTDATE as log_event_date
                            from (select l.Pan, l.MBR , l.Eventkey, EVENTDATE,
                                        dense_rank() over (partition by l.Pan, l.Mbr order by  l.EVENTDATE, l.recid)  as FirstChange
                                from a4m.tCardLog l
                                where l.branch = 1 and l.eventtype = 5 and l.EVENTDATE > TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY  HH24:MI:SS')) 
                            where FirstChange = 1) tab
                    where c.branch = 1 
                    and c.orderdate <=TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY  HH24:MI:SS')
                    and (c.closedate >=  TO_DATE('14/07/2025 23:59:59','DD/MM/YYYY  HH24:MI:SS') or  c.closedate is null)
                    -- and c.UPDATEDATE <= TO_DATE('14/07/2025 23:59:59', 'DD/MM/YYYY HH24:MI:SS')
                    and tab.Pan2 (+) = c.Pan
                    and tab.mbr(+) = c.Mbr

                    and nvl(tab.Stat,c.Crd_Stat) = '1'
)
--Identifies user that has plastic card 
,GET_PLASTICT_CARD AS(
    select 
    count(*) AS TOTAL_CARD,ca.IDCLIENT
    FROM GET_ACTIVE_CARDS_BEFORE_CUTOFF ca  
    inner JOIN a4m.treferencecardproduct tr ON ca.cardproduct = tr.code AND tr.branch = ca.branch 
    where   tr.VIRTUAL !=1 
    and CA.CRD_STAT = '1'  --and ca.IDCLIENT = '23884'
             and tr.prefix not in ('412778', '518352')
    group by ca.IDCLIENT HAVING COUNT(*)>=1
)
,GET_CARD_DATA_VIRTUAl  AS( 
   SELECT 
        ca.branch,
        ca.mbr,
        p.IDCLIENT,
        p.EXTERNALID AS CIF,
        nvl(nvl(REPLACE(p.phone, '()', ''), REPLACE(p.mobilephone, '()', '')), 
            SUBSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), 1, 
                   INSTR(SUBSTR(ca.NAMEONCARD, INSTR(ca.NAMEONCARD, ';', 1, 1) + 1), ';') - 1)) AS Phone_number,
        ca.pan,
        NVL(p.EMAIL, REGEXP_SUBSTR(ca.nameoncard, '[^;]+@[^;]+')) AS EMAIL,
        ca.nameoncard,
        tr.name AS Card_Type
    FROM a4m.tcard ca 
    LEFT JOIN a4m.tclientpersone p ON ca.branch = p.branch AND ca.IDCLIENT = p.IDCLIENT 
    LEFT JOIN a4m.treferencecardproduct tr ON ca.cardproduct = tr.code AND tr.branch = ca.branch
    -- INNER JOIN to the CTE that identifies cards active before the cutoff
    INNER JOIN GET_ACTIVE_CARDS_BEFORE_CUTOFF active_filter ON ca.Pan = active_filter.Pan AND ca.Mbr = active_filter.Mbr
    where  active_filter.CRD_STAT = '1' -- active only 
    and tr.VIRTUAL =1 
    AND ca.IDCLIENT NOT IN(SELECT IDCLIENT FROM GET_PLASTICT_CARD)
    -- AND CA.IDCLIENT NOT IN(SELECT IDCLIENT FROM GET_PLASTICT_CARD)
) 


select 
c.IDCLIENT,
--listagg (distinct c.pan, ':') pan,
--listagg (distinct c.Card_Type,';') Card_Type,
    c.CIF ,
    cns.ADDRESS as APP_ID,
    listagg(distinct c.Phone_number, ';')  Phone_number,
    listagg(distinct c.EMAIL, ';' ) email
from a4m.tcardcns cns
    join GET_CARD_DATA_VIRTUAl c on cns.branch = c.branch and cns.pan = c.pan and cns.mbr = c.mbr
where cns.channel = 5
group by c.cif, c.IDCLIENT, cns.ADDRESS


They have at least one virtual card.

This virtual card must be currently active.

They do not have any active physical (plastic) cards.

check in the list there is only virtual 

select all card of users that expect to have only virtual to see if they have any other than that

check verify total active user in that periods

total active virtual card only user in that periods

total active virtual card user in that periods

test change status in card to see active card change or not in the periods




can u write sql for each test case

### Claude

I'll analyze your SQL query and create test cases to verify the logic for identifying users with only virtual cards. Let me break down the requirements and create SQL queries for each test case.

*[Claude used a tool]*

I've created comprehensive test cases to validate your virtual card logic. Here's what each test case does:

**Test Case 1**: Verifies that users in your final result truly have only virtual cards by checking all their cards and flagging any errors.

**Test Case 2**: Shows all cards (virtual and physical) for users that your query identified as "virtual only" to spot any inconsistencies.

**Test Case 3**: Counts total active users and cards in the specified period to validate your base dataset.

**Test Case 4**: Counts users who have only virtual cards (no physical cards) to verify your main logic.

**Test Case 5**: Counts all users who have at least one virtual card (including those who also have physical cards) for comparison.

**Test Case 6**: Shows card status changes around your cutoff date to verify that status transitions are handled correctly.

**Test Case 7**: Validates your card status logic by showing the distribution of card statuses at the cutoff point.

Key things to look for when running these tests:

1. **Test Case 1** should show "PASS: Virtual Only" for all users
2. **Test Case 2** should only show virtual cards (VIRTUAL = 1)
3. **Test Case 4** count should match your final result count
4. **Test Case 6** should help you verify if status changes around the cutoff are handled correctly
5. **Test Case 7** should show that only status '1' (active) cards are being considered

Run these queries to validate your logic and identify any potential issues with the virtual card identification process.
