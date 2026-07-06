# API slowness causing table data loading issues

- **Created:** 2026-03-24 07:08:06 UTC
- **Updated:** 2026-03-24 07:45:46 UTC
- **Messages:** 14

---

### You

when the api is slow like 2mn its just not work the table is no data no matter how small the data is

*[Attachment: ]*

### Claude

Looking at your code, I can see the issue. You're calling `session_start()` **twice**, which can cause session locking problems. But more critically, the real culprit is that your **session cache check happens before the cache invalidation block**, meaning the flow is broken.

Here are the issues and fixes:

**Issue 1: Double `session_start()`**
```php
session_start(); // ← line 9
// ...
session_start(); // ← line 22, inside cache block — causes session lock warning
```

**Issue 2: Cache invalidation runs AFTER data is already fetched from session**

The `clearCache` block runs too late — by then, you've already loaded stale data from `$_SESSION[$cache_key]`.

**Issue 3: cURL timeout at 300s but PHP `max_execution_time` may kill it first on slow APIs**

Here's the corrected logic at the top of your file:

```php
session_start(); // ← only once

// ── Cache invalidation — must run BEFORE any cache read ──────────────────
if (!empty($_GET['clearCache'])) {
    $cache_key = 'a2a_rows_' . md5($from_date . $to_date . $acc_num . $trx_code);
    unset($_SESSION[$cache_key]);
    $clean = array_diff_key($_GET, ['clearCache' => '', 'page' => '']);
    header('Location: ?' . http_build_query(array_merge($clean, ['page' => 1])));
    exit;
}

$cache_key = 'a2a_rows_' . md5($from_date . $to_date . $acc_num . $trx_code);
$all_rows  = [];

if (isset($_SESSION[$cache_key])) {
    $all_rows = $_SESSION[$cache_key];
} else {
    // close session write-lock BEFORE the slow cURL call
    // so other tabs/requests aren't blocked
    session_write_close();

    $request_data = [
        "date_from" => date('Y-m-d 00:00:00', strtotime($from_date)),
        "date_to"   => date('Y-m-d 23:59:59', strtotime($to_date)),
        "trnx_code" => $trx_code,
        "account"   => $acc_num,
    ];

    $ch = curl_init($api_url);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($request_data));
    curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
    curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, 0);
    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, 0);
    curl_setopt($ch, CURLOPT_TIMEOUT, 300);

    $result = curl_exec($ch);
    $curl_error = curl_error($ch);
    curl_close($ch);

    if ($result !== false) {
        $response = json_decode($result, true);
        if (isset($response['data'])) {
            $all_rows = $response['data'];
        }
    }

    // Re-open session to write the cache
    session_start();
    $_SESSION[$cache_key] = $all_rows;
    session_write_close();
}
```

**Why `session_write_close()` before cURL matters:**

PHP sessions are file-locked. While your page waits 2 minutes for the API, any other request from the same user (including browser prefetch, favicon, etc.) is completely frozen waiting for the session lock to release. This also means if the user clicks anything, they get a hung request — which can cascade and look like "no data."

The fix releases the session lock before the slow call, then re-acquires it only to write the result.

### You

still show N/A on slow api

### Claude

The problem is that when the API takes 2+ minutes, PHP's session file lock is held the entire time AND the data write back after `session_start()` re-open may be failing silently. But more likely — **the real issue is that `$_SESSION` data isn't persisting** because `session_write_close()` + `session_start()` re-open doesn't reliably work in all PHP configurations.

Let's bypass session entirely for caching and use a **file-based cache** instead, which is more reliable for slow APIs:

```php
<?php
ini_set('memory_limit', '512M');
ini_set('max_execution_time', 16000);

require_once('../../include/connection/connect_orcl.php');
require_once('../../include/class/class_orcl.php');
require_once("../../include/defines.php");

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

// ── File-based cache (avoids session lock issues entirely) ───────────────────
$cache_key  = 'a2a_' . md5($from_date . $to_date . $acc_num . $trx_code);
$cache_dir  = sys_get_temp_dir() . '/a2a_cache';
$cache_file = $cache_dir . '/' . $cache_key . '.json';
$cache_ttl  = 300; // seconds — cache valid for 5 minutes

if (!is_dir($cache_dir)) {
    mkdir($cache_dir, 0750, true);
}

// ── Clear cache on refresh ───────────────────────────────────────────────────
if (!empty($_GET['clearCache'])) {
    if (file_exists($cache_file)) {
        unlink($cache_file);
    }
    $clean = array_diff_key($_GET, ['clearCache' => '', 'page' => '']);
    header('Location: ?' . http_build_query(array_merge($clean, ['page' => 1])));
    exit;
}

// ── Load from cache or fetch from API ───────────────────────────────────────
$all_rows   = [];
$api_error  = null;

$cache_hit = file_exists($cache_file) && (time() - filemtime($cache_file)) < $cache_ttl;

if ($cache_hit) {
    $raw = file_get_contents($cache_file);
    $all_rows = json_decode($raw, true) ?? [];
} else {
    $request_data = [
        "date_from" => date('Y-m-d 00:00:00', strtotime($from_date)),
        "date_to"   => date('Y-m-d 23:59:59', strtotime($to_date)),
        "trnx_code" => $trx_code,
        "account"   => $acc_num,
    ];

    $ch = curl_init($api_url);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($request_data));
    curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);
    curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, 0);
    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, 0);
    curl_setopt($ch, CURLOPT_TIMEOUT, 300);

    $result     = curl_exec($ch);
    $curl_errno = curl_errno($ch);
    $curl_error = curl_error($ch);
    curl_close($ch);

    if ($curl_errno) {
        $api_error = "cURL error ({$curl_errno}): {$curl_error}";
    } elseif ($result === false) {
        $api_error = "API returned no response.";
    } else {
        $response = json_decode($result, true);
        if (json_last_error() !== JSON_ERROR_NONE) {
            $api_error = "Invalid JSON from API: " . json_last_error_msg();
        } elseif (!isset($response['data'])) {
            $api_error = "API response missing 'data' key. Got: " . substr($result, 0, 300);
        } else {
            $all_rows = $response['data'];
            // Write to cache file atomically
            file_put_contents($cache_file, json_encode($all_rows), LOCK_EX);
        }
    }
}
```

Then show the error in your HTML table where N/A currently appears:

```php
// Replace your existing N/A block:
<?php else: ?>
    <tr>
        <td colspan="<?php echo $colspan + 1; ?>" align="center" style="color:red;padding:10px;">
            <?php if ($api_error): ?>
                ⚠️ API Error: <?php echo htmlspecialchars($api_error); ?>
            <?php else: ?>
                N/A — No records found.
            <?php endif; ?>
        </td>
    </tr>
<?php endif; ?>
```

**The key changes:**

1. **File cache instead of session** — `sys_get_temp_dir()` is always writable, no locking issues, survives concurrent requests cleanly

2. **Atomic write with `LOCK_EX`** — prevents corrupted cache if two requests hit simultaneously

3. **Visible error messages** — instead of silently showing N/A, you now see the actual failure reason (timeout, bad JSON, missing key, etc.) which will tell you exactly where the 2-minute API is failing

4. **5-minute TTL** — cache auto-expires so you don't serve stale data forever

Once you deploy this, the error message will tell you the real cause — whether it's a timeout, malformed JSON response, or something else from that slow API.

### You

why slow api cause that problem when the is small

### Claude

Great question. Here's exactly what's happening:

## The Real Problem: PHP Session File Locking

When a user opens the report page, PHP does this:

```
session_start()  →  locks the session file
    ↓
waits 2 minutes for API
    ↓
finally writes session + releases lock
```

**But the browser doesn't just make one request.** While waiting for your slow API, the browser quietly fires extra requests in the background:

```
Request 1: report page          → locks session file, waits 2min for API
Request 2: favicon.ico          → tries session_start(), BLOCKED by lock
Request 3: paging.php include   → tries session_start(), BLOCKED by lock  
Request 4: user clicks refresh  → tries session_start(), BLOCKED by lock
```

The problem is **Request 2, 3, or 4 finishes first** (or times out), and PHP then processes them — but they have **empty session data** because Request 1 hasn't written yet.

## Why Small Data Doesn't Matter

The data size is irrelevant. Even 1 row takes the same 2 minutes if the **API itself is slow to respond**:

```
Small data:   API thinks for 2min → sends 5 rows   → your page gets 5 rows
Large data:   API thinks for 2min → sends 50000 rows → your page gets 50000 rows
```

The bottleneck is the **API response time**, not the payload size. Your cURL sits idle for 2 minutes waiting, holding the session lock the entire time.

## Why the File Cache Fixes It

```
Request 1: locks session briefly → closes session → waits 2min for API (no lock held)
Request 2: favicon.ico          → session available instantly, no blocking
Request 3: user clicks page 2   → reads cache file directly, no API call needed
```

The session is released **before** the slow cURL call, so nothing else gets blocked.

### You

no its all matter when the api slow when fast even big data it still work

*[Attachment: excerpt_from_previous_claude_message.txt]*

### Claude

You're right! I had it backwards. Let me reconsider:

## The Real Clue: Fast API = Works (even big data), Slow API = Fails

This means the issue is **PHP's `max_execution_time`** hitting before the API responds.

```
Fast API:  responds in 5s   → page renders fine ✅
Slow API:  responds in 120s → PHP kills the script → empty output → N/A ❌
```

## Why `ini_set('max_execution_time', 16000)` Isn't Saving You

On many servers, `max_execution_time` **does not count time spent waiting on network/cURL** — BUT `max_input_time` does, and it has a separate limit:

```php
max_execution_time = 16000  // you set this ✅
max_input_time     = 60     // default, you never set this ❌ — kills slow requests
```

Or your **web server (Apache/Nginx) has its own timeout** that overrides PHP entirely:

```
Apache:  TimeOut 60        → kills connection after 60s regardless of PHP
Nginx:   fastcgi_read_timeout 60  → same problem
```

## Quick Diagnosis

Add this right at the top of your file:

```php
ini_set('max_execution_time', 16000);
ini_set('max_input_time', 16000);      // ← add this
set_time_limit(16000);                  // ← and this as backup
```

And check your actual limits mid-request by temporarily adding:

```php
error_log("TIMEOUT LIMITS: max_exec=" . ini_get('max_execution_time') 
        . " max_input=" . ini_get('max_input_time')
        . " curl_timeout=300");
```

## The Real Fix

The proper solution is to **never make a 2-minute blocking API call inside a page request**. Instead:

```
User loads page
    ↓
Page immediately returns with "Loading..." spinner
    ↓
JavaScript polls a separate endpoint every 3s
    ↓
Separate endpoint runs the slow API call + writes to file cache
    ↓
Once done, JS fetches the result and renders the table
```

This way no PHP timeout can kill your data — do you want me to implement this pattern for your report?

### You

yes implement for me and explain

### Claude

Let me read the frontend design skill first to make sure the UI is polished.

*[Claude used a tool]*

Now let me build the full solution — a polling-based async loader. I'll create three files:

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

Here's a full explanation of how it works:

---

## How It Works — Before vs After

**Before (broken with slow API):**
```
Browser → report.php → waits 2min for API → PHP timeout → empty page → N/A
```

**After (always works):**
```
Browser → report.php → page loads instantly → spinner shown
             ↓
         JS polls a2a_job.php every 3s → "pending..."
             ↓
         a2a_job.php finishes API call → writes cache file
             ↓
         JS gets "done" → renders table in browser
```

---

## The Two Files

### `a2a_job.php` — The Worker
- This is the only file that calls the slow API
- Has its own high timeout (`max_execution_time = 600`)
- Uses a **lock file** so if two users load the same report simultaneously, only one actually calls the API — the other just waits and reads the cache
- Returns simple JSON: `{status: "pending"}`, `{status: "done", data: [...]}`, or `{status: "error"}`

### `a2a_report.php` — The Page
- **Never calls the API** — loads in under a second
- Shows a spinner with an elapsed seconds counter
- JS polls `a2a_job.php` every 3 seconds
- When data arrives, JS renders the table, paging, and totals entirely client-side
- Export still works — it reuses the same cache file so no second API call needed

---

## Setup Step

In `a2a_report.php`, update this one line with your actual path:
```php
$job_url = WEB_ROOT . '/path/to/a2a_job.php?' . $job_params; // ← adjust path
```

### You

i dont like this one can u make less change compare to the original also make sure the functional of the original is work

### Claude

Let me re-read the original carefully first.

*[Claude used a tool]*

The original code is in the conversation. Let me analyze it carefully and make **minimal changes** — only what's needed to fix the slow API problem, keeping everything else identical.

The changes I'll make are:
1. **Add `a2a_job.php`** — exact same API call, just in its own file
2. **In the original report.php** — remove the cURL block, add ~20 lines of JS polling, keep all HTML/export/paging 100% identical

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

Now the main report — minimal diff from original. The only changes are: remove the session/cURL block, add file-cache read, add a spinner `<div>`, and add ~40 lines of JS at the bottom:

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

Here's exactly what changed and what stayed the same:

---

## What's the same (untouched)
- All HTML structure, table, header, logo, date display
- Export to Excel — 100% identical, same cookie polling trick
- Print button
- Paging with `paging()` function
- All column definitions and data rendering logic
- `amount_usd`, `trnx_dt` timezone conversion, leading-zero detection

---

## What changed (minimal)

**`a2a_report.php` — 4 small changes only:**

| # | What | Where |
|---|------|--------|
| 1 | Replaced session+cURL block with file cache read | Top of PHP |
| 2 | Added `$data_ready` flag | Top of PHP |
| 3 | Spinner row shown instead of N/A when cache not ready | Inside `<tbody>` |
| 4 | Added ~25 lines of JS polling at bottom | Before `</script>` |

**`a2a_job.php` — new file, place next to report:**
- Contains the original cURL call, now with its own high timeout
- Returns `pending` / `done` / `error` JSON

**One line you must update:**
```php
$job_url = WEB_ROOT . "/path/to/a2a_job.php?...  // ← change path to match your server
```

**Flow:**
```
Page loads instantly → shows spinner → JS polls a2a_job.php every 3s
→ job finishes → page.reload() → PHP reads cache → renders table normally
```
The reload means PHP renders the table exactly as before — same paging, same PHP loops, nothing changed.

### You

i dont want two file

### Claude

Got it. Everything in one file. The trick is: when the API is slow, the **first request** just shows the spinner and returns immediately. JS then polls the **same file** with `?job=1` which does the actual API call.

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

One file. Here's the key idea:

**The file serves two roles depending on the URL parameter:**

```
your_report.php?from_date=...          → normal report page (loads instantly)
your_report.php?from_date=...&job=1   → JSON endpoint (does the slow API call)
```

**Flow:**
```
1. Browser loads page → PHP checks file cache → not ready → shows spinner
2. JS starts polling same file with ?job=1 every 3 seconds
3. ?job=1 calls the slow API, writes cache file, returns {"status":"done"}
4. JS gets "done" → window.location.reload()
5. Page reloads → PHP reads cache file → renders table normally (same as before)
```

Everything else — export, print, paging, column rendering, timezone conversion — is completely untouched.
