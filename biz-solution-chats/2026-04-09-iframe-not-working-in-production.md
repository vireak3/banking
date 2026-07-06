# iframe not working in production

- **Created:** 2026-04-09 03:27:41 UTC
- **Updated:** 2026-04-13 07:21:52 UTC
- **Messages:** 18

---

### You

stop using iframe its not work in production

*[Attachment: ]*

### Claude

Looking at your code, I'll replace the iframe + cookie-polling export with a straightforward `fetch()` → Blob download approach.

Here's the issue: the iframe method relies on cookies and hidden frames which can be unreliable in production (SameSite cookie policies, CSP headers, cross-origin issues, etc.). A `fetch()` Blob download is simpler and more reliable.

Replace your `startServerExport()` function with this:

```javascript
function startServerExport() {
    let exportUrl = window.location.pathname + '?' + new URLSearchParams(urlParams).toString() + '&export=1';

    Swal.fire({
        title: '<div class="swal-title-container"><div class="loading-spinner"></div></div><br/>',
        html: '<div style="font-size:20px;">Generating Excel file, please wait...</div>' +
              '<div style="font-size:16px;margin-top:8px;color:#666;">Exporting <b>' + TOTAL_RECORDS.toLocaleString() + '</b> rows</div>',
        showCancelButton: false,
        showConfirmButton: false,
        allowOutsideClick: false,
    });

    fetch(exportUrl)
        .then(function(response) {
            if (!response.ok) throw new Error('Export failed: ' + response.status);
            return response.blob();
        })
        .then(function(blob) {
            var url = window.URL.createObjectURL(blob);
            var a = document.createElement('a');
            a.href = url;
            a.download = REP_TITLE + '.xls';
            document.body.appendChild(a);
            a.click();
            a.remove();
            window.URL.revokeObjectURL(url);

            Swal.fire({
                title: 'Success!',
                type: 'success',
                text: 'Export complete — ' + TOTAL_RECORDS.toLocaleString() + ' rows',
                showConfirmButton: false,
                timer: 3000
            });
        })
        .catch(function(err) {
            Swal.fire({
                title: 'Export Failed',
                type: 'error',
                text: err.message || 'Something went wrong during export.',
                showConfirmButton: true
            });
        });
}
```

And on the PHP side, you can remove the cookie-related lines from the export handler since they're no longer needed:

```php
// DELETE these lines from the export block:
$export_token = $_GET['export_token'] ?? '';
if ($export_token) {
    setcookie($export_token, '1', time() + 60, '/');
}
```

Also remove the hidden iframe element creation — the entire `let iframe = ...` block and the `pollInterval` are gone now.

That's it. The flow is now: click Export → `fetch()` gets the full response as a Blob → browser triggers a download via a temporary `<a>` link → SweetAlert shows success or error. No iframes, no cookies, no polling.

### You

write a full file code for me

### Claude

Here's the full file with the iframe/cookie approach replaced by `fetch()` Blob download:

*[Claude used a tool]*

*[Claude used a tool]*

What changed from your original:

**Removed** the entire iframe + cookie-polling mechanism — the `export_token` cookie logic in PHP, the hidden iframe creation, and the `setInterval` polling in JS.

**Replaced with** a clean `fetch()` → Blob → `<a>.click()` download flow. When the user clicks "Export To Excel", `fetch()` calls the same `?export=1` endpoint, receives the response as a Blob, creates a temporary download link, clicks it programmatically, then cleans up. SweetAlert shows spinner during the fetch and success/error afterward.

Everything else (session caching, pagination, data rendering, export HTML generation) is untouched.

### You

can we change from session to file cache and make sure after the file is create 10mn latter its auto delete

### Claude

Good call — file-based caching avoids session lock contention issues (the `session_write_close()` problem we dealt with before) and gives you direct control over TTL.

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

Here's what changed from session to file cache:

**Cache location:** `/tmp/a2a_cache/` directory (via `sys_get_temp_dir()`). Each unique query gets its own `.json` file named by the MD5 hash of the parameters.

**10-minute auto-delete:** On every request, the cleanup loop runs `glob()` over all `a2a_*.json` files and deletes any where `filemtime() + 600 < time()`. So expired files get cleaned up passively — no cron needed.

**Atomic writes:** Cache files are written to a `.tmp` file first, then `rename()`'d into place. This prevents a concurrent request from reading a half-written file.

**Refresh button:** Still works — `?clearCache=1` does `@unlink($cache_file)` and redirects, forcing a fresh API call on the next load.

**No more `session_start()`** — the entire session dependency is gone, so no more lock contention between page loads and export requests.

### You

does this one will load page faster than the session or not

### Claude

Honest answer: **it depends on the scenario.** Here's the breakdown:

**File cache is FASTER when:**
- Multiple browser tabs are open — session locks (`session_write_close()` problem we fixed before) block each other. File cache has zero locking, so parallel requests don't wait.
- Export + pagination at the same time — with session, clicking "Export" while browsing pages could hang because PHP locks the session file. File cache doesn't block.
- Large datasets — session serialization/deserialization processes *all* session data (not just your cache key). File cache reads only the one JSON file you need.

**Session is FASTER when:**
- Very small datasets (under ~100 rows) — session is already in memory for the request, so reading from it is near-instant. File cache has disk I/O overhead (`file_get_contents` + `json_decode`).
- Single user, single tab — no lock contention, so session's simplicity wins slightly.

**The cleanup loop** (`glob` + `unlink` on every request) adds a tiny overhead. On a directory with 5-10 cache files it's negligible. If you're worried about hundreds of files piling up, you can throttle the cleanup to run only ~10% of the time:

```php
// Only run cleanup on ~10% of requests to reduce glob overhead
if (mt_rand(1, 10) === 1) {
    foreach (glob($cache_dir . '/a2a_*.json') as $f) {
        if (filemtime($f) + $cache_ttl < time()) {
            @unlink($f);
        }
    }
}
```

**Bottom line:** For your use case — multiple users hitting the same report, exporting while paginating, slow Bakong API calls — file cache will feel noticeably faster because it eliminates the session locking bottleneck that was your main pain point. The raw read speed difference is minimal either way.

Want me to add the probabilistic cleanup to the file?

### You

can u improve its speed

### Claude

There are a few concrete optimizations we can do. Let me think through what's actually slow:

1. **The cleanup `glob()` runs on every single request** — wasteful
2. **`json_decode` on large files** — can be slow on big datasets
3. **The HTML table rendering** — PHP echoing thousands of rows one-by-one is slow
4. **Export re-reads the same data** — no streaming, builds entire HTML in memory

Here's the optimized version:

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

Here's what's faster and why:

**1. Probabilistic cleanup (`mt_rand(1, 20)`)** — the `glob()` scan only runs on ~5% of requests instead of every single one. On 20 requests, 19 skip the directory scan entirely.

**2. `clearCache` moved BEFORE cache read** — previously it read the cache file first, then deleted it and redirected. Now it short-circuits immediately without wasting time loading data it's about to throw away.

**3. `curl_setopt_array()` instead of 7 separate calls** — single internal call, minor but free.

**4. `CURLOPT_CONNECTTIMEOUT => 10`** — fails fast if the Bakong API server is unreachable instead of waiting the full 300s timeout.

**5. `unset($all_rows)` after slicing** — on a 10k row dataset this frees significant memory before the HTML rendering phase. Same with `unset($raw)`, `unset($result)`, `unset($response)` right after use.

**6. Pre-built `$rows_html` string** — instead of switching between PHP and HTML mode 100+ times per page (each `<?php ?>` tag switch has overhead), it builds the entire table body in one PHP pass, then echoes it once with `<?php echo $rows_html; ?>`.

**7. Export streams in 500-row chunks** — instead of holding the entire HTML export in memory, it flushes to the browser every 500 rows using string concatenation + `flush()`. This means the browser starts receiving the file sooner and PHP memory stays flat regardless of dataset size.

**8. Shared `format_trnx_dt()` function** — avoids duplicating the DateTime conversion logic between web display and export, and the function call overhead is negligible compared to the clarity gain.

### You

does the date convert logic still work as before not wrong date conversion

### Claude

Yes, the date conversion logic is identical. Let me walk through both paths to confirm:

**Before (your original):**
```php
// Web display
$dt = new DateTime($val, $tz_utc);    // parse as UTC
$dt->setTimezone($tz_local);           // convert to Asia/Phnom_Penh
$val = $dt->format('Y-m-d H:i:s');

// Export
$dt = new DateTime($val, new DateTimeZone('UTC'));
$dt->setTimezone(new DateTimeZone('Asia/Phnom_Penh'));
$val = $dt->format('Y-m-d H:i:s');
```

**Now (shared function):**
```php
function format_trnx_dt($val, $tz_utc, $tz_local) {
    if ($val === '' || $val === '-' || $val === null) return $val ?: '-';
    try {
        $dt = new DateTime($val, $tz_utc);       // parse as UTC
        $dt->setTimezone($tz_local);              // convert to Asia/Phnom_Penh
        return $dt->format('Y-m-d H:i:s');
    } catch (Exception $e) {
        return $val;
    }
}
```

Same three steps: `new DateTime($val, UTC)` → `setTimezone(Asia/Phnom_Penh)` → `format('Y-m-d H:i:s')`. The `$tz_utc` and `$tz_local` objects are created once at the top of the file and passed in, which is actually slightly better than the export block in your original where it created `new DateTimeZone('UTC')` and `new DateTimeZone('Asia/Phnom_Penh')` inside the loop for every row.

One thing worth noting: there's a subtle edge case in your **original** code that's also preserved. PHP's `DateTime` constructor ignores the second parameter (`$tz_utc`) if the input string already contains a timezone offset like `2024-01-15T10:30:00+07:00`. In that case it uses the embedded offset instead. This behavior is unchanged — the function works exactly the same way.

### You

change write temp file to its directory that live

### Claude

You want the cache files written to the same directory as the report PHP file itself, not `/tmp`. That way the cache lives alongside the code and you can see/manage it easily.

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

Changed `sys_get_temp_dir() . '/a2a_cache'` to `__DIR__ . '/a2a_cache'`.

So if your report file lives at `/var/www/html/reports/a2a/report_a2a.php`, the cache folder will be `/var/www/html/reports/a2a/a2a_cache/`. Make sure the web server user (`www-data` or similar) has write permission to that directory. The auto-cleanup and 10-minute TTL still work exactly the same.

### You

may u help check the delete its not delete the file

### Claude

Let me check the cleanup logic carefully:

*[Claude used a tool]*

Found two problems:

1. **`@unlink`** — the `@` suppresses errors silently, so if the file can't be deleted (permission issue), you'd never know.
2. **`filemtime()` can be cached by PHP's stat cache** — PHP caches file stat results within a request. If the file was just written, `filemtime()` might return a stale value. But more importantly, the real issue is that `glob()` pattern might not match if the files have `.tmp` leftovers, or PHP's `realpath_cache` is stale.

But the **biggest actual problem** is: the probabilistic cleanup only runs 5% of the time (`mt_rand(1, 20)`), and even when it does run, it only deletes files older than 10 minutes. If you're testing and expecting files to disappear immediately — they won't. Let me also check the atomic write for leftover `.tmp` files:

*[Claude used a tool]*

*[Claude used a tool]*

Now I see the full picture. Here's a fix that addresses all the issues:

*[Claude used a tool]*

Now fix the manual Refresh delete and the cache read to also clear stat cache:

*[Claude used a tool]*

Now fix the cache read to also clear stat cache before checking file age:

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

Here's what was wrong and what's fixed:

**`@unlink()` hiding errors** — removed the `@` on all `unlink()` calls. If there's a permission issue (e.g. `www-data` can't delete files in that directory), you'll now see the actual PHP warning in your error log instead of silent failure.

**PHP stat cache** — this was likely the real culprit. PHP caches `file_exists()` and `filemtime()` results within a single request. If another request just wrote the file, or if the cleanup ran and deleted it, PHP might still see stale metadata. Added `clearstatcache()` before the cleanup loop, before the `clearCache` delete, and before the cache read check.

**Leftover `.tmp` files** — if a request crashed mid-write, the `.tmp` file would sit there forever. The cleanup now also deletes `.tmp` files older than 5 minutes.

If files still aren't deleting after this, check your directory permissions — run `ls -la` on the `a2a_cache/` folder and make sure the web server user owns it.

### You

its risk in production we might cant write or delete file just used session its safer

### Claude

Fair point — file permissions on production servers can be a real headache, and session storage is already guaranteed to work since PHP handles it internally. Let me switch back to session but keep all the speed optimizations.

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

Back to session cache — safe for production, no file permission risks. Here's what you get:

**Session cache with 10-minute TTL** — stores a separate `a2a_time_` key alongside `a2a_rows_`. On each request, if the timestamp is older than 10 minutes, both keys get cleared automatically before the cache is read.

**`session_write_close()` right after cache read/write** — this is the key speed fix. PHP locks the session file for the entire request by default. By closing it early, export and pagination requests won't block each other anymore.

**All the speed optimizations from before are kept:** `curl_setopt_array()` with `CONNECTTIMEOUT`, `unset()` to free memory early, pre-built `$rows_html` string for the web table, chunked 500-row streaming for export with `flush()`, shared `format_trnx_dt()` function.
