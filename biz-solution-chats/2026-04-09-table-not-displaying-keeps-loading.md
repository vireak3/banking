# Table not displaying, keeps loading

- **Created:** 2026-04-09 02:02:26 UTC
- **Updated:** 2026-04-09 02:48:30 UTC
- **Messages:** 6

---

### You

why its keep loading no show table

*[Attachment: ]*

### Claude

Looking at your code, the issue is likely in the polling loop logic. Let me trace through what happens:

When `DATA_READY` is `false`, the JS fires `fetch(triggerUrl)` and then calls `startPolling()`. But there's a subtle problem — `startPolling` doesn't check the trigger response, and the polling flow has a scenario that can loop forever.

Here's the key issue in `startPolling()`:

```javascript
if (data.status === 'ready') {
    // ✅ works fine — reload page
} else if (data.status === 'idle') {
    clearInterval(pollInterval);
    fetch(triggerUrl).then(startPolling); // re-trigger
}
// 'running' — keep polling
```

**The most likely cause:** your mock API at `http://10.152.1.4:69/...` is returning empty data or failing. Look at the PHP:

```php
$all_rows = fetchBakongData(...);

session_start();
if (!empty($all_rows)) {
    $_SESSION[$data_key]   = $all_rows;
    $_SESSION[$status_key] = 'ready';
} else {
    $_SESSION[$status_key] = 'idle';   // ← resets to idle!
    unset($_SESSION[$data_key]);
}
```

**When the API returns empty data, status goes back to `idle`**, and then JS sees `idle` → re-triggers → API returns empty again → `idle` again → infinite loop. The spinner never goes away.

**To debug, check these things:**

1. **Test the mock API directly** — open a browser or use curl:
   ```bash
   curl -X POST http://10.152.1.4:69/cardcds/webindex/twcms_app/a2a/mock_data.php \
     -H "Content-Type: application/json" \
     -d '{"date_from":"2026-04-08T17:00:00.000Z","date_to":"2026-04-09T16:59:59.000Z","trnx_code":null,"account":null}'
   ```
   If this returns empty or errors, that's your problem.

2. **Check if `curl_exec` is actually failing** — `fetchBakongData` silently returns `[]` on failure. Add some logging:
   ```php
   $result = curl_exec($ch);
   $err = curl_error($ch);
   error_log("Bakong result: " . substr($result, 0, 200));
   error_log("Bakong error: " . $err);
   curl_close($ch);
   ```

3. **Check your PHP error log** — `tail -f /var/log/php-fpm/error.log` (or wherever your logs are) while loading the page.

**Quick fix** to at least stop the infinite loop — set a retry limit or change the empty-data behavior to show "no data" instead of looping:

```php
// Instead of resetting to 'idle' on empty:
} else {
    $_SESSION[$status_key] = 'ready';  // still mark ready
    $_SESSION[$data_key]   = [];       // just with empty array
}
```

This way the page will reload and show "N/A" in the table instead of spinning forever. The root cause is almost certainly the mock API endpoint not returning the expected `{"data": [...]}` structure.

### You

mock api working normal

### Claude

If the mock API is working, then the data is coming back but something else is causing the loop. Let me look more carefully at the **session** side.

**Most likely culprit: session ID mismatch between the trigger request and the poll request.**

Look at how you build the URLs in JS:

```javascript
var triggerUrl = window.location.pathname + '?' + baseParams.toString() + '&trigger=1';
var pollUrl    = window.location.pathname + '?' + baseParams.toString() + '&poll=1';
```

These are **fetch() calls** (AJAX), and they should carry the same PHP session cookie. That part looks fine.

**But here's the real problem — check this sequence:**

1. Page loads → `session_start()` at line ~164, reads status as `idle`, calls `session_write_close()`
2. JS fires `fetch(triggerUrl)` → PHP sets status to `running`, calls `fastcgi_finish_request()`, then starts the API call
3. JS immediately starts polling with `fetch(pollUrl)`
4. **The background worker is still running** — it finishes, calls `session_start()` and writes `ready`
5. But poll might hit **before** the background finishes → sees `running` → keeps polling ✅ this is fine

So the flow should work. Let me check one more thing...

**The actual issue is likely `fastcgi_finish_request()` availability.** You're on nginx + PHP-FPM, so it should exist, but **if for some reason it's not available**, PHP won't error — it just won't exist as a function, and the script would behave differently.

But more practically — **add logging to confirm what's actually happening:**

```php
// In the trigger block, after fetchBakongData:
$all_rows = fetchBakongData($bakong_url, $bakong_api_key, $from_date, $to_date, $trx_code, $acc_num);

error_log("A2A trigger: got " . count($all_rows) . " rows");
error_log("A2A trigger: cache_key = " . $cache_key);

session_start();
error_log("A2A trigger: session_id = " . session_id());
```

And in the poll block:

```php
if (!empty($_GET['poll'])) {
    session_start();
    $status = $_SESSION[$status_key] ?? 'idle';
    error_log("A2A poll: status = " . $status . ", session_id = " . session_id() . ", key = " . $status_key);
    session_write_close();
    echo json_encode(['status' => $status]);
    exit;
}
```

Then check your PHP error log. **What you'll probably find is one of these:**

1. **Different `session_id`** between trigger and poll — meaning the session cookie isn't being shared (unlikely with fetch but possible if there's a cookie path issue)
2. **Different `$status_key`** — if `$_GET` params differ slightly between the page load, trigger, and poll requests, the `md5()` hash changes and they're writing/reading different session keys
3. **`count($all_rows)` is 0** — the mock API returns data but not in the expected `$decoded['data']` structure

**My bet is #2 or #3.** To quickly test #3, open your browser DevTools → Network tab → look at the trigger request URL and the poll request URL. Make sure the `from_date`, `to_date`, `acc_num`, `trx_code` params are **identical** in both. If any param is missing or different, the `$cache_key` won't match and poll will never see `ready`.

Can you check the PHP error log after adding those `error_log` lines and share what you see?

### You

write me full code file

### Claude

Looking at your code, the most likely issue is the infinite loop when data comes back empty, plus potential session key mismatches. Let me give you the fixed full file.

Key fixes:
1. Empty API result now sets `ready` instead of `idle` (stops infinite loop)
2. Added retry limit (max 3 attempts) to prevent endless re-triggering
3. Added `error_log` calls at critical points for debugging
4. Session key consistency safeguard

*[Claude used a tool]*

*[Claude used a tool]*

Here's what I changed to fix the loading issue:

**Main fix — empty data no longer loops forever:** The trigger block now always sets status to `ready` even when the API returns empty data. Previously it reset to `idle`, which caused JS to re-trigger → empty again → `idle` → infinite loop.

**Other improvements:**

- **Retry limit** with `$retry_key` — max 3 re-triggers before showing an error
- **Poll timeout** — JS stops after 120 polls (6 minutes) instead of polling forever
- **`error_log()` calls** throughout trigger, poll, and fetchBakongData so you can `tail -f` your PHP log and see exactly what's happening
- **Cleaned baseParams** in JS — explicitly deletes `trigger`, `poll`, `export`, `clearCache` to prevent key mismatches between trigger/poll URLs
- **`fastcgi_finish_request()` guard** — wrapped in `function_exists()` check so it won't silently fail if unavailable
- **Trigger response handles `ready` and `error`** — if data is already cached, it reloads immediately instead of starting a poll loop

After deploying, check your PHP error log — the `A2A` prefixed log lines will tell you exactly where it's getting stuck.
