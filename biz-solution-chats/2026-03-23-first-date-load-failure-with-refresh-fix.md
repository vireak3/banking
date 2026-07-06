# First date load failure with refresh fix

- **Created:** 2026-03-23 08:24:38 UTC
- **Updated:** 2026-03-23 08:55:12 UTC
- **Messages:** 10

---

### You

the problem its fail on first new date but show result when refresh

*[Attachment: ]*

### Claude

Looking at your code, the issue is a **race condition between session_start() and the cache invalidation logic**. The cache key is generated before `session_start()` is called, and more critically, the `clearCache` redirect happens *after* the session is already populated — but the real bug is this:

**The `clearCache` check happens after the API call and session write**, meaning on a fresh date search, the old session cache from a previous date combination might not exist, but the *new* cache is written and then immediately the page loads — except the issue is actually the **session is started after the cache key is defined but the API call reads from the session before writing**.

The real culprit is this ordering problem:

```php
$cache_key = '...';   // ← defined
$all_rows  = [];

if (isset($_SESSION[$cache_key])) {  // ← session not started yet!
    $all_rows = $_SESSION[$cache_key];
} else {
    // API call...
    $_SESSION[$cache_key] = $all_rows;
}

// ← clearCache check is TOO LATE, data already written
if (!empty($_GET['clearCache'])) { ... }
```

**`session_start()` must come before everything, and `clearCache` must be handled before the cache read.** Here's the fix:

```php
// ✅ Move session_start() to the very top, before cache_key and all logic
session_start();

$rep_title = 'Merchant Transaction Account to Account QR (A2A) Report';
$from_date = $_GET['from_date'] ?? date('d-m-Y');
$to_date   = $_GET['to_date']   ?? date('d-m-Y');
$acc_num   = $_GET['acc_num']   ?? '';
$trx_code  = strtoupper($_GET['trx_code'] ?? '');

$api_url = WEB_ROOT . "/twcms_app/a2a/bz-api.php";

$param_list = [
    'Account No'       => 'acc_num',
    'Transaction Code' => 'trx_code',
];

$max_rows_per_page = 100;
$pageid = isset($_GET['page']) && $_GET['page'] !== '' ? (int)$_GET['page'] : 1;

$cache_key = 'a2a_rows_' . md5($from_date . $to_date . $acc_num . $trx_code);
$all_rows  = [];

// ✅ Handle clearCache BEFORE reading from session
if (!empty($_GET['clearCache'])) {
    unset($_SESSION[$cache_key]);
    $clean = array_diff_key($_GET, ['clearCache' => '', 'page' => '']);
    header('Location: ?' . http_build_query(array_merge($clean, ['page' => 1])));
    exit;
}

if (isset($_SESSION[$cache_key])) {
    $all_rows = $_SESSION[$cache_key];
} else {
    // ... API call unchanged ...
    $_SESSION[$cache_key] = $all_rows;
}
```

**Summary of changes:**

| Problem | Fix |
|---|---|
| `session_start()` called after `$_SESSION` is accessed | Move `session_start()` to the very top |
| `clearCache` redirect happens after session is written | Move `clearCache` block before the session read/write block |

This ensures on the first load with new dates, the session is properly initialized and there's no stale cache interfering.

### You

when why on fake generate data we can it on the first start but on real api its slower and first fail even the data is even less

### Claude

The issue is that your **cURL request has no retry logic and the API is simply too slow to respond within the expected window on first load** — but there's a deeper architectural problem:

## Root Cause

On first load, the sequence is:
1. Page request comes in
2. PHP makes a **synchronous cURL call** to the API (can be slow)
3. If the API takes too long or hiccups → `curl_exec` returns `false` or empty
4. `$all_rows` stays `[]`
5. **Empty array gets cached in session** ← this is the silent killer

```php
$_SESSION[$cache_key] = $all_rows; // ← caches empty result on failure!
```

On **refresh**, the browser hits the cached (empty) session... but if you manually refresh again or the timing is better, you get data. With fake/local data it's instant so you never hit this.

---

## Fix: Never Cache Failures + Add Retry

```php
if (isset($_SESSION[$cache_key])) {
    $all_rows = $_SESSION[$cache_key];
} else {
    $request_data = [
        "date_from" => date('Y-m-d 00:00:00', strtotime($from_date)),
        "date_to"   => date('Y-m-d 23:59:59', strtotime($to_date)),
        "trnx_code" => $trx_code,
        "account"   => $acc_num,
    ];

    $max_retries = 3;
    $attempt     = 0;
    $all_rows    = [];

    while ($attempt < $max_retries && empty($all_rows)) {
        $attempt++;

        $ch = curl_init($api_url);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($ch, CURLOPT_POST, true);
        curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($request_data));
        curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
        curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, 0);
        curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, 0);
        curl_setopt($ch, CURLOPT_TIMEOUT, 300);
        // ✅ Add connect timeout — don't wait forever just to connect
        curl_setopt($ch, CURLOPT_CONNECTTIMEOUT, 10);

        $result = curl_exec($ch);
        $curl_error = curl_error($ch);
        $http_code  = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_close($ch);

        if ($result !== false && $http_code === 200) {
            $response = json_decode($result, true);
            if (isset($response['data']) && is_array($response['data'])) {
                $all_rows = $response['data'];
            }
        }

        // Small back-off before retry (skip on last attempt)
        if (empty($all_rows) && $attempt < $max_retries) {
            sleep(1);
        }
    }

    // ✅ Only cache if we actually got data
    if (!empty($all_rows)) {
        $_SESSION[$cache_key] = $all_rows;
    }
    // ✅ If still empty after retries, show the user why (optional debug)
    // error_log("A2A API failed after {$attempt} attempts. HTTP: {$http_code}, cURL: {$curl_error}");
}
```

---

## What Each Change Does

| Change | Why |
|---|---|
| `CURLOPT_CONNECTTIMEOUT, 10` | Fails fast on dead connections instead of hanging |
| Retry loop (3 attempts) | Handles slow/flaky API on first cold start |
| `sleep(1)` back-off | Gives the API a moment to recover between retries |
| `!empty($all_rows)` before caching | **Never writes an empty failure into the session** |
| Check `$http_code === 200` | Distinguishes a real empty result from a server error |

---

## Optional: Surface the Error to the User

Right now if all retries fail, the user just sees a blank table with no explanation. Add this after the while loop:

```php
$api_failed = empty($all_rows) && !isset($_SESSION[$cache_key]);
```

Then in your HTML where you render the table body:

```php
<?php if ($api_failed): ?>
    <tr>
        <td colspan="<?php echo $colspan + 1; ?>" align="center" style="color:red;">
            ⚠️ Failed to load data from the server. Please 
            <a href="?<?php echo http_build_query(array_merge($_GET, ['clearCache' => 1])); ?>">
                try refreshing
            </a>.
        </td>
    </tr>
<?php elseif (count($rows) > 0): ?>
    ...your normal rows...
<?php else: ?>
    <tr><td colspan="..." align="center">N/A</td></tr>
<?php endif; ?>
```

### You

also in real api and the production its trigger the download even download already the modal is still show

### Claude

The cookie polling is the problem. Here's what's happening:

## Root Cause

```javascript
if (document.cookie.indexOf(exportToken) !== NOT_FOUND) {
```

**Cookie polling is unreliable** in production because:
1. The cookie may be blocked/delayed by the browser's cookie policy or `SameSite` settings
2. The `setcookie()` in PHP fires with the response headers — but the iframe response is a **file download**, so the browser may never process the response headers/cookies normally
3. The `clearInterval` fires but `Swal.fire` (success) overlaps with the previous `Swal.fire` (loading) and they conflict

---

## Fix: Replace Cookie Polling with `iframe onload`

The iframe's `onload` fires reliably when the download response is fully received, regardless of file type.

```javascript
function startServerExport() {
    const exportParams = new URLSearchParams(urlParams);
    exportParams.set('export', '1');
    const exportUrl = window.location.pathname + '?' + exportParams.toString();

    // Show loading modal
    Swal.fire({
        title: '<div class="swal-title-container"><div class="loading-spinner"></div></div><br/>',
        html: '<div style="font-size:20px;">Generating Excel file, please wait...</div>' +
              '<div style="font-size:16px;margin-top:8px;color:#666;">Exporting <b>' + TOTAL_RECORDS.toLocaleString() + '</b> rows</div>',
        showCancelButton: false,
        showConfirmButton: false,
        allowOutsideClick: false,
    });

    // Reuse or create iframe
    let iframe = document.getElementById('export_iframe');
    if (!iframe) {
        iframe = document.createElement('iframe');
        iframe.id = 'export_iframe';
        iframe.style.display = 'none';
        document.body.appendChild(iframe);
    }

    // ✅ onload fires when browser receives the full download response
    iframe.onload = function () {
        // ✅ Check if iframe has an error page inside (PHP error, empty data, etc.)
        let errorText = '';
        try {
            // If the response was HTML (error page), we can read it
            const body = iframe.contentDocument?.body?.innerText || '';
            if (body.trim().length > 0) {
                errorText = body.trim();
            }
        } catch (e) {
            // Cross-origin or download — treat as success
        }

        if (errorText) {
            Swal.fire({
                title: 'Export Failed',
                type: 'error',
                text: errorText,
                showConfirmButton: true,
            });
        } else {
            // ✅ Close loading, show success
            Swal.fire({
                title: 'Success!',
                type: 'success',
                text: 'Export complete — ' + TOTAL_RECORDS.toLocaleString() + ' rows',
                showConfirmButton: false,
                timer: 3000
            });
        }

        // ✅ Reset onload so re-exports don't double-fire
        iframe.onload = null;
    };

    iframe.src = exportUrl;
}
```

---

Then **remove the cookie approach entirely from PHP** — you no longer need it:

```php
// ❌ Remove these lines from the export handler
$export_token = $_GET['export_token'] ?? '';
if ($export_token) {
    setcookie($export_token, '1', time() + 60, '/');
}
```

---

## Why This Works Better

| Old (cookie polling) | New (iframe onload) |
|---|---|
| Polls every 500ms hoping cookie arrives | Fires exactly once when download completes |
| Cookie may be blocked/delayed in production | `onload` is a native browser event, always fires |
| Modal stays open if cookie never arrives | Modal always closes when download finishes |
| Conflicts between two `Swal.fire` calls | Single clean transition loading → success |
| Leaves orphan cookies in the browser | No cookies, no cleanup needed |

---

## One Edge Case to Handle

If the user clicks export **twice**, the second click reuses the same iframe and the old `onload` could still be attached. The `iframe.onload = null` reset after firing handles this — but also add a guard at the top:

```javascript
function startServerExport() {
    // ✅ Prevent double-click during active export
    if (document.getElementById('export_iframe') && 
        document.getElementById('export_iframe').onload) {
        return; // export already in progress
    }
    // ... rest of function
}
```

### You

the problem i will make sure with u the main one is its error on first try on the real slow api but when browser refresh ctr f5 its show data

### Claude

So to confirm the exact flow:

**First load** (new date params) → blank/no data
**Ctrl+F5 (hard refresh)** → data shows fine

This tells me Ctrl+F5 is **clearing the session cache** (because it forces a new session or kills cookies), so the API call runs fresh and succeeds — meaning **the first API call actually works**, but the result is never stored properly.

The real culprit is almost certainly this:

```php
session_start(); // ← too late, headers may already be sent or session not ready
```

Let me ask to be sure:

*[Claude used a tool]*

### You

Q: What happens on the very first load — what does the page show?
A: White/empty page

Q: When you Ctrl+F5 and it works — does it work every single time after that?
A: Yes, always works after first refresh

Q: Does the issue happen with ALL date ranges or only specific ones?
A: Only large date ranges (lots of data)

### Claude

White page + only large data + always works after first refresh = **PHP is timing out or hitting memory limits before it can output anything**, and Ctrl+F5 works because the session cache is already populated from the first (failed but partially executed) attempt.

## The Real Problem

```php
// Large dataset from API → PHP runs out of time/memory mid-response
// → white page, nothing sent to browser
// → BUT session was already written with the data before the crash
$_SESSION[$cache_key] = $all_rows; // ← this line already succeeded

// So Ctrl+F5 → reads from session → works fine
```

The API itself is **not failing** — PHP is crashing after receiving the data while trying to render the HTML table for large datasets.

---

## Confirm First

Add this at the very top of your file, line 1:

```php
<?php
ini_set('memory_limit', '512M');
ini_set('max_execution_time', 600);
output_buffering = false; // we'll handle this manually
ob_end_clean();           // kill any existing buffer

// Flush something to browser immediately so it's not a white page
header('Content-Type: text/html; charset=utf-8');
echo str_pad('', 4096); // force browser to start rendering
flush();
```

---

## Real Fix: Never Render Large Data in PHP — Paginate After Cache

The root issue is you're fetching ALL rows into PHP memory AND trying to render them. For large datasets this is a death sentence. The correct flow:

```
First load → fetch from API → save to session → render ONLY page 1 (100 rows)
```

But right now if the page crashes mid-render, the user sees white. Fix this by **flushing output early** before the heavy table render:

```php
<?php
ini_set('memory_limit', '512M');
ini_set('max_execution_time', 600);

// Core includes
require_once('../../include/connection/connect_orcl.php');
require_once('../../include/class/class_orcl.php');
require_once("../../include/defines.php");

session_start();

$rep_title = 'Merchant Transaction Account to Account QR (A2A) Report';
$from_date = $_GET['from_date'] ?? date('d-m-Y');
$to_date   = $_GET['to_date']   ?? date('d-m-Y');
$acc_num   = $_GET['acc_num']   ?? '';
$trx_code  = strtoupper($_GET['trx_code'] ?? '');
$api_url   = WEB_ROOT . "/twcms_app/a2a/bz-api.php";

$param_list = [
    'Account No'       => 'acc_num',
    'Transaction Code' => 'trx_code',
];

$max_rows_per_page = 100;
$pageid    = isset($_GET['page']) && $_GET['page'] !== '' ? (int)$_GET['page'] : 1;
$cache_key = 'a2a_rows_' . md5($from_date . $to_date . $acc_num . $trx_code);
$all_rows  = [];
$api_error = false;

// Handle cache clear
if (!empty($_GET['clearCache'])) {
    unset($_SESSION[$cache_key]);
    $clean = array_diff_key($_GET, ['clearCache' => '', 'page' => '']);
    header('Location: ?' . http_build_query(array_merge($clean, ['page' => 1])));
    exit;
}

// Read from session or fetch from API
if (isset($_SESSION[$cache_key])) {
    $all_rows = $_SESSION[$cache_key];
} else {
    $request_data = [
        "date_from" => date('Y-m-d 00:00:00', strtotime($from_date)),
        "date_to"   => date('Y-m-d 23:59:59', strtotime($to_date)),
        "trnx_code" => $trx_code,
        "account"   => $acc_num,
    ];

    $max_retries = 3;
    $attempt     = 0;

    while ($attempt < $max_retries && empty($all_rows)) {
        $attempt++;
        $ch = curl_init($api_url);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($ch, CURLOPT_POST, true);
        curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($request_data));
        curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
        curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, 0);
        curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, 0);
        curl_setopt($ch, CURLOPT_CONNECTTIMEOUT, 10);
        curl_setopt($ch, CURLOPT_TIMEOUT, 300);

        $result    = curl_exec($ch);
        $http_code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_close($ch);

        if ($result !== false && $http_code === 200) {
            $response = json_decode($result, true);
            if (isset($response['data']) && is_array($response['data'])) {
                $all_rows = $response['data'];
            }
        }

        if (empty($all_rows) && $attempt < $max_retries) {
            sleep(1);
        }
    }

    if (!empty($all_rows)) {
        $_SESSION[$cache_key] = $all_rows;
    } else {
        $api_error = true;
    }
}

// Export handler
if (!empty($_GET['export'])) {
    // ... your existing export code unchanged ...
}

// Pagination slice — only 100 rows ever rendered
$total_records = count($all_rows);
$total_pages   = $total_records > 0 ? (int)ceil($total_records / $max_rows_per_page) : 1;
$pageid        = max(1, min($pageid, $total_pages));
$offset        = ($pageid - 1) * $max_rows_per_page;
$rows          = array_slice($all_rows, $offset, $max_rows_per_page);

$title_array = ['Type', 'Merchant Name', 'TID', 'MID', 'Payer Account', 'Amount', 'CCY', 'Transaction ref_no', 'Ext_ref_id', 'Amount(USD)', 'Approval Code', 'Trxn Date'];
$col_array   = ['channel', 'outlet_name', 'tid', 'mid', 'payer_account', 'amount', 'ccy', 'trnx_ref', 'ext_ref', 'amount_usd', 'apv', 'trnx_dt'];
$colspan     = count($title_array);

$tz_utc   = new DateTimeZone('UTC');
$tz_local = new DateTimeZone('Asia/Phnom_Penh');
?>
```

Then in the HTML, show a clear error instead of white page:

```php
<?php if ($api_error): ?>
    <tr>
        <td colspan="<?php echo $colspan + 1; ?>" align="center" 
            style="color:red; padding:20px; font-size:14px;">
            ⚠️ Failed to load data after 3 attempts. 
            <a href="?<?php echo http_build_query(array_merge($_GET, ['clearCache' => 1, 'page' => 1])); ?>">
                Click here to retry
            </a>
        </td>
    </tr>
<?php elseif (count($rows) > 0): ?>
    <?php foreach ($rows as $i => $row): ?>
        ... your existing row rendering ...
    <?php endforeach; ?>
<?php else: ?>
    <tr>
        <td colspan="<?php echo $colspan + 1; ?>" align="center">N/A</td>
    </tr>
<?php endif; ?>
```

---

## Summary of What Was Actually Wrong

| Symptom | Cause |
|---|---|
| White page on first load | PHP memory/time limit hit while rendering large dataset |
| Works after Ctrl+F5 | Session was already written before crash, so second load skips API and renders fine |
| Only happens on large date ranges | Small datasets render fine within limits |
| Fake data never fails | Local fake data is instant, no timeout risk |

The `ini_set` lines at the top and the `$api_error` flag are the critical additions — everything else is already correct in your structure.
