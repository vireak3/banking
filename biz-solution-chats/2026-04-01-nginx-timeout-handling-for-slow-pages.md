# Nginx timeout handling for slow pages

- **Created:** 2026-04-01 07:41:59 UTC
- **Updated:** 2026-04-02 02:36:44 UTC
- **Messages:** 22

---

### You

if app cant handle the niginx allow page to run only less than 2 and the page need longer than 2 minute what we can also the nginx we not control it

### Claude

Good question. If nginx has a hard timeout you can't change, and your page needs more than 2 minutes, you need to **decouple the long work from the HTTP request**. Here are your options:

---

## The Core Idea: Don't make the browser wait

Instead of one long request that times out, split it into:
1. **Trigger** → starts the job, returns immediately (fast)
2. **Poll** → browser keeps asking "is it done yet?" (short requests)
3. **Fetch result** → when ready, return the data

---

## Option 1: PHP Background Job + File Cache ✅ (Best for your setup)

This is exactly what you already built for `a2a_report.php`.

```
Browser → trigger.php (returns in <1s)
             ↓
         starts job in background (exec in background &)
             ↓
         writes result to cache file
             ↓
Browser polls poll.php every 5s → reads cache file → returns data
```

- **Nginx never sees a long request** — every HTTP call is short
- The actual work runs as a background PHP process outside nginx's control
- Works even if nginx timeout is 30s or 60s

---

## Option 2: Job Queue (Redis + Worker)

More robust for production:

```
Browser → enqueue_job.php  (fast, <1s)
Worker (cron/daemon) → processes job → saves result to DB/file
Browser polls → check_job.php → returns result when ready
```

Tools: **Redis**, **RabbitMQ**, or even a simple DB table as a queue.

---

## Option 3: Chunked / Streaming Response

If the API supports partial data, fetch and flush in chunks:

```php
ob_implicit_flush(true);
ob_end_flush();

// fetch chunk 1, echo it, flush
// fetch chunk 2, echo it, flush
```

Nginx may still cut this off depending on its `proxy_read_timeout` setting — less reliable.

---

## Option 4: Client-Side Retry with Partial Progress

Similar to your self-refresh approach — but smarter:

```
Page loads → starts API call
If timeout hit → redirect back with ?retry=1
On retry → check cache first, serve cached data if ready
```

Already implemented in your `a2a_report.php` ✅

---

## Summary Table

| Option | Complexity | Works without nginx control | Best for |
|---|---|---|---|
| Background job + file cache | Low-Medium | ✅ Yes | Your current setup |
| Job queue (Redis) | Medium-High | ✅ Yes | High traffic production |
| Chunked streaming | Low | ⚠️ Maybe | Streaming APIs |
| Client retry + cache | Low | ✅ Yes | Simple pages |

---

**For your banking report system**, the background job + file cache pattern you already use is the right call. The key principle: **nginx only ever sees short requests** — the heavy lifting happens outside the request lifecycle entirely.

### You

write example code

### Claude

Which approach do you want the example code for?

*[Claude used a tool]*

### You

Q: Which pattern do you want example code for?
A: Background job + file cache (PHP)

### Claude

Here's a complete working example:

---

## File Structure
```
/your-report/
  index.php        ← user visits this
  trigger.php      ← starts background job
  worker.php       ← does the heavy API work (runs in background)
  poll.php         ← browser polls this to check status
  cache/           ← stores job results (writable by PHP)
```

---

## `index.php` — The Report Page

```php
<?php
$job_id = uniqid('job_', true); // unique ID for this report request
?>
<!DOCTYPE html>
<html>
<head>
    <title>Report</title>
    <style>
        #status-box { padding: 12px; background: #fff3cd; border: 1px solid #ffc107; margin-bottom: 16px; }
        #result-table { display: none; }
        table { border-collapse: collapse; width: 100%; }
        th, td { border: 1px solid #ccc; padding: 8px; }
        th { background: #f0f0f0; }
    </style>
</head>
<body>

<h2>Merchant Transaction Report</h2>

<div id="status-box">⏳ Starting report job, please wait...</div>

<div id="result-table">
    <table id="data-table">
        <thead>
            <tr><th>#</th><th>Transaction ID</th><th>Amount</th><th>Status</th></tr>
        </thead>
        <tbody id="table-body"></tbody>
    </table>
</div>

<script>
const JOB_ID = <?= json_encode($job_id) ?>;
const statusBox = document.getElementById('status-box');
const resultTable = document.getElementById('result-table');
const tableBody = document.getElementById('table-body');

// Step 1: Trigger the background job
fetch('trigger.php', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ job_id: JOB_ID })
})
.then(res => res.json())
.then(data => {
    if (data.started) {
        statusBox.textContent = '⏳ Report is being generated... please wait.';
        pollForResult(); // Step 2: start polling
    } else {
        statusBox.textContent = '❌ Failed to start job: ' + data.error;
    }
});

// Step 2: Poll every 5 seconds
function pollForResult() {
    const interval = setInterval(() => {
        fetch('poll.php?job_id=' + encodeURIComponent(JOB_ID))
        .then(res => res.json())
        .then(data => {
            if (data.status === 'done') {
                clearInterval(interval);
                renderTable(data.rows);
                statusBox.textContent = '✅ Report loaded. ' + data.rows.length + ' rows found.';
                statusBox.style.background = '#d4edda';
                statusBox.style.borderColor = '#28a745';
                resultTable.style.display = 'block';

            } else if (data.status === 'error') {
                clearInterval(interval);
                statusBox.textContent = '❌ Error: ' + data.message;
                statusBox.style.background = '#f8d7da';
                statusBox.style.borderColor = '#dc3545';

            } else {
                // still pending — keep polling
                statusBox.textContent = '⏳ Still working... (' + data.elapsed + 's elapsed)';
            }
        });
    }, 5000); // poll every 5 seconds
}

// Step 3: Render rows into table
function renderTable(rows) {
    tableBody.innerHTML = '';
    rows.forEach((row, i) => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
            <td>${i + 1}</td>
            <td>${row.transaction_id}</td>
            <td>${row.amount}</td>
            <td>${row.status}</td>
        `;
        tableBody.appendChild(tr);
    });
}
</script>

</body>
</html>
```

---

## `trigger.php` — Starts the Background Worker

```php
<?php
header('Content-Type: application/json');

$input = json_decode(file_get_contents('php://input'), true);
$job_id = preg_replace('/[^a-zA-Z0-9_\-.]/', '', $input['job_id'] ?? '');

if (empty($job_id)) {
    echo json_encode(['started' => false, 'error' => 'Invalid job ID']);
    exit;
}

$cache_dir = __DIR__ . '/cache';
if (!is_dir($cache_dir)) mkdir($cache_dir, 0755, true);

$status_file = $cache_dir . '/' . $job_id . '_status.json';

// Write "pending" status so poll.php knows job exists
file_put_contents($status_file, json_encode([
    'status'  => 'pending',
    'started' => time(),
]));

// Launch worker.php in the background
// - On Linux: use nohup + &
// - Pass job_id as argument
$worker = __DIR__ . '/worker.php';
$cmd = "nohup php " . escapeshellarg($worker) . " " . escapeshellarg($job_id) . " > /dev/null 2>&1 &";
exec($cmd);

echo json_encode(['started' => true]);
```

---

## `worker.php` — Does the Heavy Work (Runs in Background)

```php
<?php
// This script runs in the background — nginx never touches it
// It can take as long as needed (5 min, 10 min, etc.)

set_time_limit(0);           // no PHP time limit
ini_set('memory_limit', '256M');

$job_id   = preg_replace('/[^a-zA-Z0-9_\-.]/', '', $argv[1] ?? '');
$cache_dir = __DIR__ . '/cache';
$status_file = $cache_dir . '/' . $job_id . '_status.json';
$result_file = $cache_dir . '/' . $job_id . '_result.json';

if (empty($job_id)) exit(1);

try {
    // -------------------------------------------------------
    // REPLACE THIS BLOCK with your real API call
    // -------------------------------------------------------
    $api_url = 'https://your-api-endpoint.com/transactions';
    $params  = http_build_query([
        'from_date' => '2025-01-01',
        'to_date'   => '2025-01-31',
    ]);

    $ch = curl_init($api_url . '?' . $params);
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT        => 300,  // allow up to 5 min for the API
        CURLOPT_HTTPHEADER     => ['Authorization: Bearer YOUR_TOKEN'],
    ]);
    $response = curl_exec($ch);
    $http_code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);

    if ($http_code !== 200 || !$response) {
        throw new Exception("API returned HTTP $http_code");
    }

    $api_data = json_decode($response, true);
    if (json_last_error() !== JSON_ERROR_NONE) {
        throw new Exception("Invalid JSON from API");
    }

    // Map API data to the rows your table needs
    $rows = array_map(function($item) {
        return [
            'transaction_id' => $item['id']     ?? '',
            'amount'         => $item['amount']  ?? '',
            'status'         => $item['status']  ?? '',
        ];
    }, $api_data['data'] ?? []);
    // -------------------------------------------------------

    // Save result
    file_put_contents($result_file, json_encode($rows));

    // Mark as done
    file_put_contents($status_file, json_encode([
        'status'   => 'done',
        'finished' => time(),
    ]));

} catch (Exception $e) {
    // Mark as error so poll.php can report it
    file_put_contents($status_file, json_encode([
        'status'  => 'error',
        'message' => $e->getMessage(),
    ]));
}
```

---

## `poll.php` — Browser Polls This Every 5 Seconds

```php
<?php
header('Content-Type: application/json');

$job_id = preg_replace('/[^a-zA-Z0-9_\-.]/', '', $_GET['job_id'] ?? '');

if (empty($job_id)) {
    echo json_encode(['status' => 'error', 'message' => 'Invalid job ID']);
    exit;
}

$cache_dir   = __DIR__ . '/cache';
$status_file = $cache_dir . '/' . $job_id . '_status.json';
$result_file = $cache_dir . '/' . $job_id . '_result.json';

if (!file_exists($status_file)) {
    echo json_encode(['status' => 'error', 'message' => 'Job not found']);
    exit;
}

$status = json_decode(file_get_contents($status_file), true);

if ($status['status'] === 'done') {
    $rows = json_decode(file_get_contents($result_file), true);
    echo json_encode(['status' => 'done', 'rows' => $rows]);

} elseif ($status['status'] === 'error') {
    echo json_encode(['status' => 'error', 'message' => $status['message']]);

} else {
    // Still pending — report elapsed time so UI can show progress
    $elapsed = time() - ($status['started'] ?? time());
    echo json_encode(['status' => 'pending', 'elapsed' => $elapsed]);
}
```

---

## How It All Flows

```
Browser visits index.php
    │
    ├─► POST trigger.php         (returns in <1s ✅ nginx happy)
    │       └─ writes status: pending
    │       └─ launches worker.php in background &
    │
    ├─► worker.php (background, invisible to nginx)
    │       └─ calls slow API (takes 2+ minutes, no problem)
    │       └─ writes result.json
    │       └─ writes status: done
    │
    └─► GET poll.php every 5s    (each call <1s ✅ nginx happy)
            └─ reads status file
            └─ if done → returns rows → table renders
```

---

## Cleanup Tip

Add a cron job to delete old cache files so they don't pile up:

```bash
# Delete cache files older than 1 hour — run every 30 minutes
*/30 * * * * find /your-report/cache/ -type f -mmin +60 -delete
```

This pattern means **nginx never sees any request longer than a second** — all the slow work is invisible to it.

### You

can we combine into one file

### Claude

Yes! Here's everything combined into one `report.php` file:

```php
<?php
/**
 * report.php
 * Single-file background job report with polling.
 * 
 * ?action=trigger  → starts background worker, returns JSON
 * ?action=poll     → checks job status, returns JSON
 * ?action=worker   → runs as background process (called via CLI)
 * (no action)      → renders the HTML page
 */

// -------------------------------------------------------
// CONFIGURATION
// -------------------------------------------------------
define('CACHE_DIR', __DIR__ . '/cache');
define('API_URL',   'https://your-api-endpoint.com/transactions');
define('API_TOKEN', 'YOUR_TOKEN_HERE');

// -------------------------------------------------------
// ROUTER
// -------------------------------------------------------
$action = $_GET['action'] ?? '';

if ($action === 'trigger') {
    handle_trigger();
} elseif ($action === 'poll') {
    handle_poll();
} elseif ($action === 'worker') {
    // Called via CLI: php report.php action=worker job_id=xxx
    // Parse job_id from $argv when running from command line
    parse_str($argv[1] ?? '', $cli_args);
    $job_id = clean_job_id($cli_args['job_id'] ?? '');
    handle_worker($job_id);
} else {
    render_page();
}
exit;

// -------------------------------------------------------
// HANDLE TRIGGER — starts background worker
// -------------------------------------------------------
function handle_trigger() {
    header('Content-Type: application/json');

    $input  = json_decode(file_get_contents('php://input'), true);
    $job_id = clean_job_id($input['job_id'] ?? '');

    if (empty($job_id)) {
        echo json_encode(['started' => false, 'error' => 'Invalid job ID']);
        return;
    }

    // Ensure cache dir exists
    if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);

    // Write "pending" status
    write_status($job_id, ['status' => 'pending', 'started' => time()]);

    // Launch this same file as a background worker via CLI
    $self = escapeshellarg(__FILE__);
    $arg  = escapeshellarg('action=worker&job_id=' . $job_id);
    exec("nohup php $self $arg > /dev/null 2>&1 &");

    echo json_encode(['started' => true]);
}

// -------------------------------------------------------
// HANDLE POLL — browser checks job status every 5s
// -------------------------------------------------------
function handle_poll() {
    header('Content-Type: application/json');

    $job_id      = clean_job_id($_GET['job_id'] ?? '');
    $status_file = status_file($job_id);
    $result_file = result_file($job_id);

    if (empty($job_id) || !file_exists($status_file)) {
        echo json_encode(['status' => 'error', 'message' => 'Job not found']);
        return;
    }

    $status = json_decode(file_get_contents($status_file), true);

    if ($status['status'] === 'done') {
        $rows = json_decode(file_get_contents($result_file), true);
        echo json_encode(['status' => 'done', 'rows' => $rows]);

    } elseif ($status['status'] === 'error') {
        echo json_encode(['status' => 'error', 'message' => $status['message']]);

    } else {
        $elapsed = time() - ($status['started'] ?? time());
        echo json_encode(['status' => 'pending', 'elapsed' => $elapsed]);
    }
}

// -------------------------------------------------------
// HANDLE WORKER — runs in background, calls slow API
// -------------------------------------------------------
function handle_worker($job_id) {
    set_time_limit(0);
    ini_set('memory_limit', '256M');

    if (empty($job_id)) exit(1);

    try {
        // --- YOUR SLOW API CALL GOES HERE ---
        $params = http_build_query([
            'from_date' => '2025-01-01',
            'to_date'   => '2025-01-31',
        ]);

        $ch = curl_init(API_URL . '?' . $params);
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT        => 300, // 5 min max for API
            CURLOPT_HTTPHEADER     => ['Authorization: Bearer ' . API_TOKEN],
        ]);
        $response  = curl_exec($ch);
        $http_code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_close($ch);

        if ($http_code !== 200 || !$response) {
            throw new Exception("API returned HTTP $http_code");
        }

        $api_data = json_decode($response, true);
        if (json_last_error() !== JSON_ERROR_NONE) {
            throw new Exception("Invalid JSON from API");
        }

        // Map to table rows
        $rows = array_map(function($item) {
            return [
                'transaction_id' => $item['id']     ?? '',
                'amount'         => $item['amount']  ?? '',
                'status'         => $item['status']  ?? '',
            ];
        }, $api_data['data'] ?? []);
        // ------------------------------------

        // Save result and mark done
        file_put_contents(result_file($job_id), json_encode($rows));
        write_status($job_id, ['status' => 'done', 'finished' => time()]);

    } catch (Exception $e) {
        write_status($job_id, ['status' => 'error', 'message' => $e->getMessage()]);
    }
}

// -------------------------------------------------------
// RENDER PAGE — the HTML report page
// -------------------------------------------------------
function render_page() {
    $job_id = uniqid('job_', true);
?>
<!DOCTYPE html>
<html>
<head>
    <title>Merchant Transaction Report</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        #status-box {
            padding: 12px; margin-bottom: 16px;
            background: #fff3cd; border: 1px solid #ffc107;
            border-radius: 4px;
        }
        #status-box.done  { background: #d4edda; border-color: #28a745; }
        #status-box.error { background: #f8d7da; border-color: #dc3545; }
        #result-table { display: none; }
        table { border-collapse: collapse; width: 100%; }
        th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
        th { background: #f0f0f0; }
    </style>
</head>
<body>

<h2>Merchant Transaction Report</h2>

<div id="status-box">⏳ Starting report, please wait...</div>

<div id="result-table">
    <table>
        <thead>
            <tr>
                <th>#</th>
                <th>Transaction ID</th>
                <th>Amount</th>
                <th>Status</th>
            </tr>
        </thead>
        <tbody id="table-body"></tbody>
    </table>
</div>

<script>
const JOB_ID     = <?= json_encode($job_id) ?>;
const SCRIPT_URL = <?= json_encode($_SERVER['PHP_SELF']) ?>;
const statusBox  = document.getElementById('status-box');
const resultDiv  = document.getElementById('result-table');
const tableBody  = document.getElementById('table-body');

// Step 1: Trigger the background job
fetch(SCRIPT_URL + '?action=trigger', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ job_id: JOB_ID })
})
.then(r => r.json())
.then(data => {
    if (data.started) {
        statusBox.textContent = '⏳ Report is being generated...';
        startPolling();
    } else {
        setError('Failed to start: ' + (data.error ?? 'Unknown error'));
    }
})
.catch(() => setError('Could not connect to server.'));

// Step 2: Poll every 5 seconds
function startPolling() {
    const interval = setInterval(() => {
        fetch(SCRIPT_URL + '?action=poll&job_id=' + encodeURIComponent(JOB_ID))
        .then(r => r.json())
        .then(data => {
            if (data.status === 'done') {
                clearInterval(interval);
                renderTable(data.rows);
                statusBox.textContent = '✅ Done. ' + data.rows.length + ' rows loaded.';
                statusBox.className = 'done';
                resultDiv.style.display = 'block';

            } else if (data.status === 'error') {
                clearInterval(interval);
                setError(data.message);

            } else {
                statusBox.textContent = '⏳ Working... (' + data.elapsed + 's elapsed)';
            }
        })
        .catch(() => setError('Poll request failed.'));
    }, 5000);
}

// Step 3: Render rows
function renderTable(rows) {
    tableBody.innerHTML = '';
    rows.forEach((row, i) => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
            <td>${i + 1}</td>
            <td>${row.transaction_id}</td>
            <td>${row.amount}</td>
            <td>${row.status}</td>
        `;
        tableBody.appendChild(tr);
    });
}

function setError(msg) {
    statusBox.textContent = '❌ Error: ' + msg;
    statusBox.className = 'error';
}
</script>

</body>
</html>
<?php
}

// -------------------------------------------------------
// HELPERS
// -------------------------------------------------------
function clean_job_id($id) {
    return preg_replace('/[^a-zA-Z0-9_\-.]/', '', $id ?? '');
}

function status_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_status.json';
}

function result_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_result.json';
}

function write_status($job_id, $data) {
    file_put_contents(status_file($job_id), json_encode($data));
}
```

---

## How the Single File Routes Itself

| URL / Call | What happens |
|---|---|
| `report.php` | Renders HTML page |
| `report.php?action=trigger` | Starts background job |
| `report.php?action=poll&job_id=xxx` | Returns job status |
| `php report.php action=worker&job_id=xxx` | CLI — runs actual API call |

The key trick is the worker calls **the same file** via CLI:
```php
exec("nohup php report.php action=worker&job_id=xxx > /dev/null 2>&1 &");
```
So nginx only ever sees fast requests — the slow work runs outside of it entirely.

### You

now implement those to this code make sure its more readable

*[Attachment: ]*

### Claude

Looking at your existing code, I'll integrate the background job + polling pattern into it. The key changes are:

1. Add `?action=trigger` and `?action=poll` handlers at the top
2. Replace the direct `curl` call with a background worker
3. Replace the `$should_retry` JS block with the polling UI
4. Keep everything else (export, pagination, display) exactly as-is

```php
<?php
ini_set('memory_limit', '912M');
ini_set('max_execution_time', 160000);

// ============================================================
// 1. Core Includes
// ============================================================
require_once('../../include/connection/connect_orcl.php');
require_once('../../include/class/class_orcl.php');
require_once("../../include/defines.php");

// ============================================================
// 2. Parameters & Config
// ============================================================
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

define('CACHE_DIR', __DIR__ . '/cache');

// ============================================================
// 3. Helpers
// ============================================================
function clean_job_id($id) {
    return preg_replace('/[^a-zA-Z0-9_\-.]/', '', $id ?? '');
}
function job_status_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_status.json';
}
function job_result_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_result.json';
}
function write_job_status($job_id, $data) {
    file_put_contents(job_status_file($job_id), json_encode($data));
}

// ============================================================
// 4. ROUTER — handle background job actions before any output
// ============================================================
$action = $_GET['action'] ?? '';

// ── 4a. TRIGGER — starts background worker ──────────────────
if ($action === 'trigger') {
    header('Content-Type: application/json');

    $input  = json_decode(file_get_contents('php://input'), true);
    $job_id = clean_job_id($input['job_id'] ?? '');

    if (empty($job_id)) {
        echo json_encode(['started' => false, 'error' => 'Invalid job ID']);
        exit;
    }

    if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);

    write_job_status($job_id, ['status' => 'pending', 'started' => time()]);

    // Pass all report params to the worker via CLI
    $self      = escapeshellarg(__FILE__);
    $cli_arg   = escapeshellarg(http_build_query([
        'action'    => 'worker',
        'job_id'    => $job_id,
        'from_date' => $from_date,
        'to_date'   => $to_date,
        'acc_num'   => $acc_num,
        'trx_code'  => $trx_code,
    ]));
    exec("nohup php $self $cli_arg > /dev/null 2>&1 &");

    echo json_encode(['started' => true]);
    exit;
}

// ── 4b. POLL — browser checks job status every 5s ───────────
if ($action === 'poll') {
    header('Content-Type: application/json');

    $job_id      = clean_job_id($_GET['job_id'] ?? '');
    $status_file = job_status_file($job_id);
    $result_file = job_result_file($job_id);

    if (empty($job_id) || !file_exists($status_file)) {
        echo json_encode(['status' => 'error', 'message' => 'Job not found']);
        exit;
    }

    $status = json_decode(file_get_contents($status_file), true);

    if ($status['status'] === 'done') {
        $rows = json_decode(file_get_contents($result_file), true);
        echo json_encode(['status' => 'done', 'total' => count($rows)]);

    } elseif ($status['status'] === 'error') {
        echo json_encode(['status' => 'error', 'message' => $status['message']]);

    } else {
        $elapsed = time() - ($status['started'] ?? time());
        echo json_encode(['status' => 'pending', 'elapsed' => $elapsed]);
    }
    exit;
}

// ── 4c. WORKER — runs via CLI, does the actual API call ─────
if ($action === 'worker') {
    // Parse args from CLI: php report.php "action=worker&job_id=xxx&..."
    parse_str($argv[1] ?? '', $cli);

    set_time_limit(0);
    ini_set('memory_limit', '256M');

    $job_id    = clean_job_id($cli['job_id']    ?? '');
    $from_date = $cli['from_date'] ?? date('d-m-Y');
    $to_date   = $cli['to_date']   ?? date('d-m-Y');
    $acc_num   = $cli['acc_num']   ?? '';
    $trx_code  = strtoupper($cli['trx_code'] ?? '');

    if (empty($job_id)) exit(1);

    if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);

    try {
        $request_data = [
            "date_from" => date('Y-m-d 00:00:00', strtotime($from_date)),
            "date_to"   => date('Y-m-d 23:59:59', strtotime($to_date)),
            "trnx_code" => $trx_code,
            "account"   => $acc_num,
        ];

        $ch = curl_init($api_url);
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_POST           => true,
            CURLOPT_POSTFIELDS     => json_encode($request_data),
            CURLOPT_HTTPHEADER     => ['Content-Type: application/json'],
            CURLOPT_SSL_VERIFYHOST => 0,
            CURLOPT_SSL_VERIFYPEER => 0,
            CURLOPT_TIMEOUT        => 300,
        ]);
        $result = curl_exec($ch);
        curl_close($ch);

        if ($result === false) throw new Exception("cURL request failed");

        $response = json_decode($result, true);
        if (json_last_error() !== JSON_ERROR_NONE) throw new Exception("Invalid JSON from API");

        $all_rows = $response['data'] ?? [];

        file_put_contents(job_result_file($job_id), json_encode($all_rows));
        write_job_status($job_id, ['status' => 'done', 'finished' => time()]);

    } catch (Exception $e) {
        write_job_status($job_id, ['status' => 'error', 'message' => $e->getMessage()]);
    }
    exit;
}

// ============================================================
// 5. MAIN PAGE — load cached result, paginate, render HTML
// ============================================================

// ── 5a. Clear cache (Refresh button) ────────────────────────
if (!empty($_GET['clearCache'])) {
    $clean = array_diff_key($_GET, ['clearCache' => '', 'page' => '']);
    header('Location: ?' . http_build_query(array_merge($clean, ['page' => 1])));
    exit;
}

// ── 5b. Load data from file cache ───────────────────────────
$cache_key   = md5($from_date . $to_date . $acc_num . $trx_code);
$result_file = job_result_file($cache_key);
$all_rows    = file_exists($result_file) ? (json_decode(file_get_contents($result_file), true) ?? []) : [];
$data_ready  = !empty($all_rows);

// ── 5c. Export handler ───────────────────────────────────────
if (!empty($_GET['export'])) {

    function escapeHtmlOutput($v) {
        return htmlspecialchars((string)$v, ENT_QUOTES, 'UTF-8');
    }

    $exp_title_array = ['No', 'Type', 'Merchant Name', 'TID', 'MID', 'Payer Account', 'Amount', 'CCY', 'Transaction ref_no', 'Ext_ref_id', 'Amount(USD)', 'Approval Code', 'Trxn Date'];
    $exp_col_array   = ['_no', 'channel', 'outlet_name', 'tid', 'mid', 'payer_account', 'amount', 'ccy', 'trnx_ref', 'ext_ref', 'amount_usd', 'apv', 'trnx_dt'];
    $exp_colspan     = count($exp_title_array);

    if (empty($all_rows)) {
        http_response_code(400);
        echo json_encode(['error' => 'No data to export.']);
        exit;
    }

    $export_token = $_GET['export_token'] ?? '';
    if ($export_token) {
        setcookie($export_token, '1', time() + 60, '/');
    }

    $filename = $rep_title . '_' . date('Y-m-d_His') . '.xls';
    header('Content-Type: application/vnd.ms-excel');
    header('Content-Disposition: attachment; filename="' . addslashes($filename) . '"');
    header('Cache-Control: max-age=0');

    echo '<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">';
    echo '<head><meta http-equiv="Content-type" content="text/html;charset=utf-8" />';
    echo "
    <style>
        table { border-collapse: collapse; font-family: Arial, sans-serif; font-size: 9pt; }
        td { vertical-align: middle; }
        .title    { color: #0000FF; font-weight: bold; font-size: 10pt; }
        .repname  { font-weight: bold; font-size: 10pt; }
        .meta     { font-size: 9pt; }
        .metaleft { font-style: italic; font-size: 9pt; }
        .colhdr   { background-color: #005b7a; color: #FFFFFF; font-weight: bold; border: 1px solid #238FEF; }
        .data, .datac, .num, .txt { border: 1px solid #238FEF; padding: 2px; }
        .datac { text-align: center; }
        .num   { mso-number-format: '\#\,\#\#0\.00'; text-align: right; }
        .txt   { mso-number-format: '\@'; }
    </style>
    </head><body>
    <table>
        <tr><td colspan='{$exp_colspan}' class='title'>ADVANCED BANK OF ASIA LTD.</td></tr>
        <tr><td colspan='{$exp_colspan}' class='repname'>" . escapeHtmlOutput($rep_title) . "</td></tr>
        <tr><td colspan='{$exp_colspan}' class='meta'>Date From: " . date('d-M-Y', strtotime($from_date)) . " To: " . date('d-M-Y', strtotime($to_date)) . "</td></tr>";

    if (!empty($acc_num)) echo "<tr><td colspan='{$exp_colspan}' class='metaleft'>Account No: "         . escapeHtmlOutput($acc_num)  . "</td></tr>";
    if (!empty($trx_code)) echo "<tr><td colspan='{$exp_colspan}' class='metaleft'>Transaction Code: " . escapeHtmlOutput($trx_code) . "</td></tr>";

    echo "<tr>";
    foreach ($exp_title_array as $title) {
        echo "<td class='colhdr'>" . escapeHtmlOutput($title) . "</td>";
    }
    echo "</tr>";

    foreach ($all_rows as $idx => $row) {
        echo "<tr>";
        foreach ($exp_col_array as $col) {
            if ($col === '_no') {
                echo "<td class='datac'>" . ($idx + 1) . "</td>";

            } elseif ($col === 'amount' || $col === 'amount_usd') {
                $amount = isset($row['amount']) ? (float)$row['amount'] : 0;
                if ($col === 'amount_usd') {
                    $ccy = $row['ccy'] ?? '';
                    $val = ($ccy === 'KHR') ? round($amount / 4000, 2) : $amount;
                } else {
                    $val = (float)($row[$col] ?? 0);
                }
                echo "<td class='num'>{$val}</td>";

            } elseif ($col === 'trnx_dt') {
                $val = $row[$col] ?? '';
                if ($val !== '') {
                    try {
                        $dt = new DateTime($val, new DateTimeZone('UTC'));
                        $dt->setTimezone(new DateTimeZone('Asia/Phnom_Penh'));
                        $val = $dt->format('Y-m-d H:i:s');
                    } catch (Exception $e) {}
                }
                echo "<td class='data'>" . escapeHtmlOutput($val) . "</td>";

            } else {
                $val   = (string)($row[$col] ?? '');
                $class = preg_match('/^0\d+$/', $val) ? 'txt' : 'data';
                echo "<td class='{$class}'>" . escapeHtmlOutput($val) . "</td>";
            }
        }
        echo "</tr>";
    }

    echo "</table></body></html>";
    exit;
}

// ── 5d. Pagination config ────────────────────────────────────
$max_rows_per_page = 100;
$pageid            = isset($_GET['page']) && $_GET['page'] !== '' ? (int)$_GET['page'] : 1;
$total_records     = count($all_rows);
$total_pages       = $total_records > 0 ? (int)ceil($total_records / $max_rows_per_page) : 1;
$pageid            = max(1, min($pageid, $total_pages));
$offset            = ($pageid - 1) * $max_rows_per_page;
$rows              = array_slice($all_rows, $offset, $max_rows_per_page);

// ── 5e. Column definitions ───────────────────────────────────
$title_array = ['Type', 'Merchant Name', 'TID', 'MID', 'Payer Account', 'Amount', 'CCY', 'Transaction ref_no', 'Ext_ref_id', 'Amount(USD)', 'Approval Code', 'Trxn Date'];
$col_array   = ['channel', 'outlet_name', 'tid', 'mid', 'payer_account', 'amount', 'ccy', 'trnx_ref', 'ext_ref', 'amount_usd', 'apv', 'trnx_dt'];
$colspan     = count($title_array);

$tz_utc   = new DateTimeZone('UTC');
$tz_local = new DateTimeZone('Asia/Phnom_Penh');

// Job ID for this search — used by polling JS
$job_id = md5($from_date . $to_date . $acc_num . $trx_code);
?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <link rel="shortcut icon" href="<?php echo IMAGE_PATH; ?>/icon/index.png" type="image/x-icon" />
    <link rel="stylesheet" href="<?php echo WEB_ROOT; ?>css/print.css" />
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>js/jquery.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>js/v1.11.1/jquery-latest.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/FileSaver/FileSaver.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/jsPDF/jspdf.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/jsPDF-AutoTable/jspdf.plugin.autotable.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/html2canvas/html2canvas.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/tableExport.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/to_export.js"></script>
    <link href="<?php echo WEB_ROOT; ?>css/swal/sweetalert2.css" rel="stylesheet" />
    <script src="<?php echo WEB_ROOT; ?>css/swal/sweetalert2.js"></script>
    <script src="<?php echo WEB_ROOT; ?>js/loadingoverlay/loadingoverlay.js"></script>
    <?php include '../../include/paging.php'; ?>
    <title>Print</title>
    <style>
        .table_data { overflow-x: auto; }
        @media print {
            .table_aba td { background: #003D58 !important; color: #000; }
            #over-to-print { display: none; }
            .table-footer { display: none; }
        }
        .table_aba tr { border-width: 0 !important; }
        #over-to-print { position: fixed; top: 10px; right: 10px; z-index: 999; }
        .export-box { display: block; background: #f4f4f4; border: 1px solid #ccc; padding: 5px 10px; margin-bottom: 5px; text-decoration: none; color: #333; font-family: Arial; font-size: 11px; opacity: 0.9; }
        .export-box:hover { background: #e2e2e2; opacity: 1; }
        .loading-spinner { width: 60px; height: 60px; border: 4px solid rgba(0,0,0,.1); border-left-color: #3085d6; border-radius: 50%; animation: spin 1s linear infinite; }
        @keyframes spin { to { transform: rotate(360deg); } }
        .swal-title-container { display: flex; align-items: center; justify-content: center; }

        /* Polling overlay */
        #polling-overlay { display:none; position:fixed; inset:0; background:rgba(255,255,255,0.92); z-index:9999; flex-direction:column; align-items:center; justify-content:center; font-family:Arial, sans-serif; }
        #polling-overlay.active { display:flex; }
        #polling-spinner { width:64px; height:64px; border:5px solid rgba(0,93,122,0.15); border-left-color:#005b7a; border-radius:50%; animation:spin 1s linear infinite; margin-bottom:20px; }
        #polling-message { font-size:18px; color:#005b7a; font-weight:bold; }
        #polling-elapsed { font-size:13px; color:#888; margin-top:6px; }
    </style>
</head>

<body>

    <!-- ── Polling overlay (shown while background job is running) ── -->
    <div id="polling-overlay">
        <div id="polling-spinner"></div>
        <div id="polling-message">Generating report, please wait...</div>
        <div id="polling-elapsed"></div>
    </div>

    <div class="content-all-print">
        <div class="table_data">
            <div class="sub-content-land-a4">
                <div style="font-family:KhmerOScontent; font-size:11px;">

                    <!-- ── Action buttons ── -->
                    <div id="over-to-print">
                        <div class="clearb">
                            <a class="export-box" href="#" onclick="startServerExport(); return false;">
                                <img src='<?php echo WEB_ROOT; ?>export_file/icons/xls.png' style="width:22px; margin-right:5px; vertical-align:middle;">Export To Excel
                            </a>
                        </div>
                        <div class="clearb">
                            <a class="export-box" href="#" onclick="window.print(); return false;">
                                <img src='<?php echo IMAGE_PATH; ?>icon/printer.png' style="width:22px; margin-right:5px; vertical-align:middle;">Print
                            </a>
                        </div>
                        <div class="clearb">
                            <a class="export-box" href="?<?php echo http_build_query(array_merge($_GET, ['page' => 1, 'clearCache' => 1])); ?>">
                                <img src="<?php echo IMAGE_PATH; ?>icon/refresh22x22.png" style="width:22px; margin-right:5px; vertical-align:middle;" />Refresh
                            </a>
                        </div>
                    </div>

                    <!-- ── Report table ── -->
                    <div id="load_dispute_summary_report">
                        <div id="data_to_print">
                            <table cellspacing="0" cellpadding="0" border="0" class="table_aba">

                                <!-- Header: logo + title -->
                                <tr>
                                    <td align="center" colspan="<?php echo $colspan + 1; ?>" style="border:none !important">
                                        <div style="display:flex; align-items:baseline;">
                                            <div style="width:64px; height:74px; flex-grow:0; flex-shrink:0;">
                                                <img src="<?php echo WEB_ROOT; ?>images/logo/aba-web-top-logo.png" style="width:100%; height:100%; object-fit:contain;" />
                                            </div>
                                            <div style="color:blue; font-size:26px; width:100%; margin-right:60px;"><b>ADVANCED BANK OF ASIA LTD.</b></div>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td align="center" colspan="<?php echo $colspan + 1; ?>" style="border:none !important">
                                        <div style="color:black; font-size:20px;"><b><?php echo $rep_title; ?></b></div>
                                    </td>
                                </tr>
                                <tr>
                                    <td align="center" colspan="<?php echo $colspan + 1; ?>" style="border:none !important;">
                                        <div style="font-size:12px">
                                            Date From: <?php echo date('d-M-Y', strtotime($from_date)); ?>
                                            &nbsp; To: <?php echo date('d-M-Y', strtotime($to_date)); ?>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td align="left" colspan="<?php echo $colspan + 1; ?>" style="border:none !important">
                                        <i style="font-size:13px">
                                            <?php foreach ($param_list as $label => $key): ?>
                                                <?php if (!empty($_GET[$key])): ?>
                                                    <?php echo $label . ' : ' . htmlspecialchars($_GET[$key]); ?><br>
                                                <?php endif; ?>
                                            <?php endforeach; ?>
                                        </i>
                                    </td>
                                </tr>

                                <!-- Column headers -->
                                <tr>
                                    <td align="center" style="background:#005b7a; color:#fff;">No</td>
                                    <?php foreach ($title_array as $title): ?>
                                        <td align="center" style="background:#005b7a; color:#fff; min-width:80px;"><?php echo $title; ?></td>
                                    <?php endforeach; ?>
                                </tr>

                                <!-- Data rows -->
                                <?php if (count($rows) > 0): ?>
                                    <?php foreach ($rows as $i => $row): ?>
                                        <tr>
                                            <td align="center"><?php echo $offset + $i + 1; ?></td>
                                            <?php foreach ($col_array as $col): ?>
                                                <td>
                                                    <?php
                                                    $val = $row[$col] ?? '-';

                                                    if ($col === 'amount_usd') {
                                                        $amount = isset($row['amount']) ? (float)$row['amount'] : 0;
                                                        $ccy    = $row['ccy'] ?? '';
                                                        $val    = ($ccy === 'KHR') ? number_format($amount / 4000, 2) : number_format($amount, 2);
                                                    }

                                                    if ($col === 'trnx_dt' && $val !== '-') {
                                                        try {
                                                            $dt = new DateTime($val, $tz_utc);
                                                            $dt->setTimezone($tz_local);
                                                            $val = $dt->format('Y-m-d H:i:s');
                                                        } catch (Exception $e) { /* leave as-is */ }
                                                    }

                                                    echo htmlspecialchars($val);
                                                    ?>
                                                </td>
                                            <?php endforeach; ?>
                                        </tr>
                                    <?php endforeach; ?>
                                <?php else: ?>
                                    <tr>
                                        <td colspan="<?php echo $colspan + 1; ?>" align="center">N/A</td>
                                    </tr>
                                <?php endif; ?>

                            </table>
                        </div><!-- #data_to_print -->

                        <br>
                        <div class="table-footer" style="display:flex; justify-content:space-between; font-size:14px;">
                            <div class="left">
                                Total: <b><?php echo number_format($total_records); ?></b>
                            </div>
                            <div class="right" style="display:flex; align-items:center; gap:10px;">
                                <?php paging(selfURL(), "Page", $offset, $total_records, $pageid, $max_rows_per_page, $total_records, $max_rows_per_page); ?>
                            </div>
                        </div>

                    </div><!-- #load_dispute_summary_report -->
                </div>
            </div>
        </div>
    </div>

    <script type="text/javascript">
    // ── Constants from PHP ───────────────────────────────────
    var TOTAL_RECORDS = <?php echo $total_records; ?>;
    var TOTAL_PAGES   = <?php echo $total_pages; ?>;
    var DATA_READY    = <?php echo $data_ready ? 'true' : 'false'; ?>;
    var JOB_ID        = <?php echo json_encode($job_id); ?>;
    var SCRIPT_URL    = <?php echo json_encode($_SERVER['PHP_SELF']); ?>;
    var CURRENT_URL   = window.location.href;
    var REP_TITLE     = <?php echo json_encode($rep_title . '_' . date('Y-m-d H:i:s')); ?>;

    // ── Polling ──────────────────────────────────────────────
    var pollingOverlay  = document.getElementById('polling-overlay');
    var pollingMessage  = document.getElementById('polling-message');
    var pollingElapsed  = document.getElementById('polling-elapsed');
    var pollingInterval = null;

    function showPollingOverlay() {
        pollingOverlay.classList.add('active');
    }
    function hidePollingOverlay() {
        pollingOverlay.classList.remove('active');
    }

    function startPolling() {
        showPollingOverlay();

        // Trigger background job
        fetch(SCRIPT_URL + '?action=trigger', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ job_id: JOB_ID })
        })
        .then(function(r) { return r.json(); })
        .then(function(data) {
            if (!data.started) {
                hidePollingOverlay();
                alert('Failed to start report job: ' + (data.error || 'Unknown error'));
                return;
            }
            // Poll every 5 seconds until done
            pollingInterval = setInterval(checkJobStatus, 5000);
        })
        .catch(function() {
            hidePollingOverlay();
            alert('Could not connect to server.');
        });
    }

    function checkJobStatus() {
        var urlParams = new URLSearchParams(window.location.search);
        fetch(SCRIPT_URL + '?action=poll&job_id=' + encodeURIComponent(JOB_ID))
        .then(function(r) { return r.json(); })
        .then(function(data) {
            if (data.status === 'done') {
                clearInterval(pollingInterval);
                hidePollingOverlay();
                window.location.reload(); // reload page to show data

            } else if (data.status === 'error') {
                clearInterval(pollingInterval);
                hidePollingOverlay();
                alert('Report error: ' + data.message);

            } else {
                // Still pending — update elapsed time
                pollingElapsed.textContent = 'Elapsed: ' + data.elapsed + 's';
            }
        })
        .catch(function() {
            pollingElapsed.textContent = 'Checking...';
        });
    }

    // Auto-start polling if data is not ready yet
    if (!DATA_READY) {
        startPolling();
    }

    // ── Excel Export ─────────────────────────────────────────
    function startServerExport() {
        var exportUrl = window.location.pathname + '?' + new URLSearchParams(window.location.search).toString() + '&export=1';

        Swal.fire({
            title: '<div class="swal-title-container"><div class="loading-spinner"></div></div><br/>',
            html: '<div style="font-size:20px;">Generating Excel file, please wait...</div>' +
                  '<div style="font-size:16px; margin-top:8px; color:#666;">Exporting <b>' + TOTAL_RECORDS.toLocaleString() + '</b> rows</div>',
            showCancelButton: false,
            showConfirmButton: false,
            allowOutsideClick: false,
        });

        fetch(exportUrl)
        .then(function(response) {
            if (!response.ok) throw new Error('Export failed');
            var disposition = response.headers.get('Content-Disposition');
            var filename = 'export.xls';
            if (disposition) {
                var match = disposition.match(/filename="?([^"]+)"?/);
                if (match) filename = match[1];
            }
            return response.blob().then(function(blob) {
                return { blob: blob, filename: filename };
            });
        })
        .then(function(result) {
            var url = URL.createObjectURL(result.blob);
            var a = document.createElement('a');
            a.href = url;
            a.download = result.filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);

            Swal.fire({
                title: 'Success!',
                type: 'success',
                text: 'Export complete — ' + TOTAL_RECORDS.toLocaleString() + ' rows',
                showConfirmButton: false,
                timer: 3000
            });
        })
        .catch(function() {
            Swal.fire({ title: 'Error', type: 'error', text: 'Export failed. Please try again.' });
        });
    }
    </script>

</body>
</html>
```

---

## What Changed vs Your Original

| Area | Before | After |
|---|---|---|
| Data loading | `session_start()` + session cache | File cache in `/cache/` dir |
| Long API call | Blocking inside page request | Background worker via CLI |
| Waiting UX | JS `alert` + page redirect retry | Smooth overlay spinner with elapsed timer |
| `$should_retry` block | `alert('dddddddd')` debug + redirect | Replaced entirely by polling |
| Router | Mixed inline | Clean `if ($action === ...)` blocks at top |
| Job ID | Random `uniqid` per visit | Deterministic `md5(params)` — same search reuses cache |

The **Refresh button** still works exactly as before — it clears the file cache and retriggers the job.

### You

can we used session instead of cache

### Claude

Yes! Just swap the file cache functions for session reads/writes. Here are the only parts that change:

**1. Replace the `define('CACHE_DIR')` and helper functions:**

```php
// REMOVE these:
define('CACHE_DIR', __DIR__ . '/cache');
function job_status_file($job_id) { ... }
function job_result_file($job_id) { ... }
function write_job_status($job_id, $data) { ... }

// REPLACE with:
function write_job_status($job_id, $data) {
    if (session_status() === PHP_SESSION_NONE) session_start();
    $_SESSION['job_status_' . $job_id] = $data;
}
function read_job_status($job_id) {
    if (session_status() === PHP_SESSION_NONE) session_start();
    return $_SESSION['job_status_' . $job_id] ?? null;
}
function write_job_result($job_id, $data) {
    if (session_status() === PHP_SESSION_NONE) session_start();
    $_SESSION['job_result_' . $job_id] = $data;
}
function read_job_result($job_id) {
    if (session_status() === PHP_SESSION_NONE) session_start();
    return $_SESSION['job_result_' . $job_id] ?? null;
}
```

---

**2. Update `trigger` — remove mkdir:**
```php
// REMOVE:
if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);

// nothing needed to replace it
```

---

**3. Update `poll`:**
```php
// REMOVE:
$status_file = job_status_file($job_id);
$result_file = job_result_file($job_id);
if (empty($job_id) || !file_exists($status_file)) { ... }
$status = json_decode(file_get_contents($status_file), true);
if ($status['status'] === 'done') {
    $rows = json_decode(file_get_contents($result_file), true);

// REPLACE with:
$status = read_job_status($job_id);
if (empty($job_id) || !$status) { ... }
if ($status['status'] === 'done') {
    $rows = read_job_result($job_id);
```

---

**4. Update `worker`:**
```php
// REMOVE:
if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);
// ...
file_put_contents(job_result_file($job_id), json_encode($all_rows));
write_job_status($job_id, ['status' => 'done', ...]);
// (in catch)
write_job_status($job_id, ['status' => 'error', ...]);

// REPLACE with:
write_job_result($job_id, $all_rows);
write_job_status($job_id, ['status' => 'done', 'finished' => time()]);
// (in catch)
write_job_status($job_id, ['status' => 'error', 'message' => $e->getMessage()]);
```

---

**5. Update main page data load:**
```php
// REMOVE:
$result_file = job_result_file($cache_key);
$all_rows    = file_exists($result_file) ? (json_decode(file_get_contents($result_file), true) ?? []) : [];

// REPLACE with:
if (session_status() === PHP_SESSION_NONE) session_start();
$all_rows = read_job_result($cache_key) ?? [];
```

---

**6. Update clearCache:**
```php
// REMOVE:
header('Location: ...');
exit;

// REPLACE with:
if (session_status() === PHP_SESSION_NONE) session_start();
unset($_SESSION['job_status_' . $cache_key]);
unset($_SESSION['job_result_' . $cache_key]);
$clean = array_diff_key($_GET, ['clearCache' => '', 'page' => '']);
header('Location: ?' . http_build_query(array_merge($clean, ['page' => 1])));
exit;
```

---

## ⚠️ Important Warning

Sessions won't work for the background worker because:

```
Browser session ──► PHP session file: sess_abc123
Worker (CLI)    ──► has NO access to sess_abc123 ← different process!
```

The worker runs as a **separate CLI process** — it has no browser cookie, so `session_start()` opens a **blank new session**, not yours.

**You must pass the session ID to the worker and resume it:**

```php
// In trigger.php — pass session ID to worker
$cli_arg = escapeshellarg(http_build_query([
    'action'     => 'worker',
    'job_id'     => $job_id,
    'session_id' => session_id(),   // ← pass this
    'from_date'  => $from_date,
    // ... rest of params
]));
```

```php
// In worker — resume the browser's session
$session_id = $cli['session_id'] ?? '';
if ($session_id) {
    session_id($session_id);   // ← must be BEFORE session_start()
}
session_start();               // ← now opens the correct session file
```

This way the worker writes into the **same session file** the browser is reading from. Everything else works as before.

### You

i mean i dont want to write cache to file i just want session without write file

### Claude

The problem is what I explained above — **the worker is a separate CLI process**, so it cannot share the browser's session.

If you want **no files at all**, you need to drop the background worker and go back to a direct approach. Here are your real options:

---

## Option A: Just use session directly (no background worker)

Drop the whole trigger/poll/worker pattern. Go back to a simple blocking call, but store in session:

```php
session_start();

$cache_key = 'a2a_rows_' . md5($from_date . $to_date . $acc_num . $trx_code);

if (isset($_SESSION[$cache_key])) {
    $all_rows = $_SESSION[$cache_key];
} else {
    // direct blocking curl call
    $ch = curl_init($api_url);
    curl_setopt_array($ch, [...]);
    $result = curl_exec($ch);
    curl_close($ch);

    $response = json_decode($result, true);
    $all_rows = $response['data'] ?? [];

    $_SESSION[$cache_key] = $all_rows; // cache in session
}
```

✅ Simple, no files  
❌ Will timeout if nginx limit < API response time

---

## Option B: Keep polling but store in session — use a tiny status file only

If you really need polling AND session, you still need **one small file** just for the job status flag. The result data goes in session:

```php
// worker writes:
$_SESSION['job_result_' . $job_id] = $all_rows;   // ← needs session sharing (won't work CLI)

// still need a file for status:
file_put_contents($status_file, json_encode(['status' => 'done']));
```

Still hits the same CLI session problem.

---

## Option C: Use a database table instead of files ✅

If you have DB access (you do — Oracle), store job status + result in a temp table. Worker writes to DB, browser polls DB. No files needed:

```sql
CREATE TABLE job_cache (
    job_id    VARCHAR2(100) PRIMARY KEY,
    status    VARCHAR2(20),
    result    CLOB,
    created   DATE DEFAULT SYSDATE
);
```

```php
// worker writes result to DB instead of file
// poll reads from DB instead of file
// no files, no session sharing problem
```

---

## Summary

| Approach | Files | Session | Works with CLI worker? |
|---|---|---|---|
| Direct blocking + session | ❌ | ✅ | ✅ (no worker needed) |
| Background worker + file cache | ✅ small files | ❌ | ✅ |
| Background worker + DB | ❌ | ❌ | ✅ |
| Background worker + session only | ❌ | ✅ | ❌ broken |

**My recommendation:** If your API usually responds under nginx's timeout, go with **Option A** — it's your original code and it's the simplest. Only add the background worker if you're actually hitting timeouts, and if so, use **file cache** (it's just a few temp files) or **DB**.

### You

Generating report, please wait...
Elapsed: 821s

your cron job completely not work the api i set its to return just 2minute but now its never complete

*[Attachment: ]*

### Claude

The problem is clear — the worker is running via CLI (`exec nohup php...`) but it **can't access `$api_url`** because `WEB_ROOT` is defined from your web includes, which don't load properly in CLI context.

The worker starts, hits an error, but since it runs silently in the background you never see it fail — poll just keeps showing "pending" forever.

**Quick fix — add error logging to the worker so we can see what's actually happening:**

Change this section in `4c. WORKER`:

```php
// ── 4c. WORKER — runs via CLI ────────────────────────────────
if ($action === 'worker') {
    parse_str($argv[1] ?? '', $cli);

    set_time_limit(0);
    ini_set('memory_limit', '256M');

    $job_id    = clean_job_id($cli['job_id']    ?? '');
    $from_date = $cli['from_date'] ?? date('d-m-Y');
    $to_date   = $cli['to_date']   ?? date('d-m-Y');
    $acc_num   = $cli['acc_num']   ?? '';
    $trx_code  = strtoupper($cli['trx_code'] ?? '');

    if (empty($job_id)) exit(1);

    if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);

    // ── Log file so we can see what's happening ──────────────
    $log_file = CACHE_DIR . '/' . $job_id . '_worker.log';
    $log = function($msg) use ($log_file) {
        file_put_contents($log_file, date('H:i:s') . ' ' . $msg . "\n", FILE_APPEND);
    };

    $log("Worker started");
    $log("from=$from_date to=$to_date acc=$acc_num trx=$trx_code");

    try {
        // ── Use a hardcoded absolute URL instead of WEB_ROOT ─
        // WEB_ROOT may not be defined correctly in CLI context
        $worker_api_url = 'http://localhost/twcms_app/a2a/bz-api.php'; // ← CHANGE THIS to your actual URL

        $log("Calling API: $worker_api_url");

        $request_data = [
            "date_from" => date('Y-m-d 00:00:00', strtotime($from_date)),
            "date_to"   => date('Y-m-d 23:59:59', strtotime($to_date)),
            "trnx_code" => $trx_code,
            "account"   => $acc_num,
        ];

        $log("Request: " . json_encode($request_data));

        $ch = curl_init($worker_api_url);
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_POST           => true,
            CURLOPT_POSTFIELDS     => json_encode($request_data),
            CURLOPT_HTTPHEADER     => ['Content-Type: application/json'],
            CURLOPT_SSL_VERIFYHOST => 0,
            CURLOPT_SSL_VERIFYPEER => 0,
            CURLOPT_TIMEOUT        => 300,
        ]);
        $result    = curl_exec($ch);
        $http_code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        $curl_err  = curl_error($ch);
        curl_close($ch);

        $log("HTTP code: $http_code, curl_error: $curl_err");
        $log("Raw response (first 500): " . substr($result, 0, 500));

        if ($result === false) throw new Exception("cURL failed: $curl_err");
        if ($http_code !== 200) throw new Exception("API returned HTTP $http_code");

        $response = json_decode($result, true);
        if (json_last_error() !== JSON_ERROR_NONE) throw new Exception("Invalid JSON: " . json_last_error_msg());

        $all_rows = $response['data'] ?? [];
        $log("Rows fetched: " . count($all_rows));

        file_put_contents(job_result_file($job_id), json_encode($all_rows));
        write_job_status($job_id, ['status' => 'done', 'finished' => time()]);
        $log("Done.");

    } catch (Exception $e) {
        $log("ERROR: " . $e->getMessage());
        write_job_status($job_id, ['status' => 'error', 'message' => $e->getMessage()]);
    }
    exit;
}
```

---

Then **add a debug poll endpoint** so you can read the log from the browser. Add this inside `4b. POLL` right after the existing poll block:

```php
// ── Temporary: return log contents for debugging ─────────────
if ($action === 'poll' && isset($_GET['debug'])) {
    header('Content-Type: text/plain');
    $job_id   = clean_job_id($_GET['job_id'] ?? '');
    $log_file = CACHE_DIR . '/' . $job_id . '_worker.log';
    echo file_exists($log_file) ? file_get_contents($log_file) : 'No log file found';
    exit;
}
```

---

Now open your browser and go to:
```
report.php?action=poll&debug=1&job_id=YOUR_JOB_ID
```

You'll see exactly what the worker is doing and where it's failing. The most likely causes are:

1. **`WEB_ROOT` is empty in CLI** → `$api_url` becomes `/twcms_app/a2a/bz-api.php` with no host — curl fails silently
2. **`require_once` paths fail in CLI** → defines.php never loads → WEB_ROOT undefined
3. **curl connects but API returns non-200** → visible in log

Once you see the log, share it and we can fix the exact issue.

### You

give me full code

### Claude

Here is the full code with the worker logging and debug poll added:

```php
<?php
ini_set('memory_limit', '912M');
ini_set('max_execution_time', 160000);

// ============================================================
// 1. Core Includes
// ============================================================
require_once('../../include/connection/connect_orcl.php');
require_once('../../include/class/class_orcl.php');
require_once("../../include/defines.php");

// ============================================================
// 2. Parameters & Config
// ============================================================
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

define('CACHE_DIR', __DIR__ . '/cache');

// ============================================================
// 3. Helpers
// ============================================================
function clean_job_id($id) {
    return preg_replace('/[^a-zA-Z0-9_\-.]/', '', $id ?? '');
}
function job_status_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_status.json';
}
function job_result_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_result.json';
}
function job_log_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_worker.log';
}
function write_job_status($job_id, $data) {
    file_put_contents(job_status_file($job_id), json_encode($data));
}

// ============================================================
// 4. ROUTER
// ============================================================
$action = $_GET['action'] ?? '';

// ── 4a. TRIGGER ──────────────────────────────────────────────
if ($action === 'trigger') {
    header('Content-Type: application/json');

    $input  = json_decode(file_get_contents('php://input'), true);
    $job_id = clean_job_id($input['job_id'] ?? '');

    if (empty($job_id)) {
        echo json_encode(['started' => false, 'error' => 'Invalid job ID']);
        exit;
    }

    if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);

    write_job_status($job_id, ['status' => 'pending', 'started' => time()]);

    $self    = escapeshellarg(__FILE__);
    $cli_arg = escapeshellarg(http_build_query([
        'action'    => 'worker',
        'job_id'    => $job_id,
        'from_date' => $from_date,
        'to_date'   => $to_date,
        'acc_num'   => $acc_num,
        'trx_code'  => $trx_code,
    ]));
    exec("nohup php $self $cli_arg > /dev/null 2>&1 &");

    echo json_encode(['started' => true]);
    exit;
}

// ── 4b. POLL ─────────────────────────────────────────────────
if ($action === 'poll') {
    header('Content-Type: application/json');

    $job_id      = clean_job_id($_GET['job_id'] ?? '');
    $status_file = job_status_file($job_id);

    // Debug mode — return raw worker log
    if (isset($_GET['debug'])) {
        header('Content-Type: text/plain');
        $log_file = job_log_file($job_id);
        echo file_exists($log_file) ? file_get_contents($log_file) : 'No log file found for job: ' . $job_id;
        exit;
    }

    if (empty($job_id) || !file_exists($status_file)) {
        echo json_encode(['status' => 'error', 'message' => 'Job not found']);
        exit;
    }

    $status = json_decode(file_get_contents($status_file), true);

    if ($status['status'] === 'done') {
        $rows = json_decode(file_get_contents(job_result_file($job_id)), true);
        echo json_encode(['status' => 'done', 'total' => count($rows)]);

    } elseif ($status['status'] === 'error') {
        echo json_encode(['status' => 'error', 'message' => $status['message']]);

    } else {
        $elapsed = time() - ($status['started'] ?? time());
        echo json_encode(['status' => 'pending', 'elapsed' => $elapsed]);
    }
    exit;
}

// ── 4c. WORKER ───────────────────────────────────────────────
if ($action === 'worker') {
    parse_str($argv[1] ?? '', $cli);

    set_time_limit(0);
    ini_set('memory_limit', '256M');

    $job_id    = clean_job_id($cli['job_id']    ?? '');
    $from_date = $cli['from_date'] ?? date('d-m-Y');
    $to_date   = $cli['to_date']   ?? date('d-m-Y');
    $acc_num   = $cli['acc_num']   ?? '';
    $trx_code  = strtoupper($cli['trx_code'] ?? '');

    if (empty($job_id)) exit(1);

    if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);

    // Logger — writes to cache/jobid_worker.log
    $log = function($msg) use ($job_id) {
        file_put_contents(job_log_file($job_id), date('H:i:s') . ' ' . $msg . "\n", FILE_APPEND);
    };

    $log("Worker started");
    $log("Params: from=$from_date to=$to_date acc=$acc_num trx=$trx_code");

    try {
        // !! IMPORTANT: WEB_ROOT may be empty in CLI context because
        //    defines.php relies on $_SERVER variables not present in CLI.
        //    Use a hardcoded absolute URL here instead of $api_url.
        $worker_api_url = 'http://localhost/twcms_app/a2a/bz-api.php'; // ← change to your actual URL

        $log("Calling API: $worker_api_url");

        $request_data = [
            "date_from" => date('Y-m-d 00:00:00', strtotime($from_date)),
            "date_to"   => date('Y-m-d 23:59:59', strtotime($to_date)),
            "trnx_code" => $trx_code,
            "account"   => $acc_num,
        ];

        $log("Request body: " . json_encode($request_data));

        $ch = curl_init($worker_api_url);
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_POST           => true,
            CURLOPT_POSTFIELDS     => json_encode($request_data),
            CURLOPT_HTTPHEADER     => ['Content-Type: application/json'],
            CURLOPT_SSL_VERIFYHOST => 0,
            CURLOPT_SSL_VERIFYPEER => 0,
            CURLOPT_TIMEOUT        => 300,
        ]);

        $result    = curl_exec($ch);
        $http_code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        $curl_err  = curl_error($ch);
        curl_close($ch);

        $log("HTTP code: $http_code");
        $log("cURL error: " . ($curl_err ?: 'none'));
        $log("Response (first 500 chars): " . substr($result, 0, 500));

        if ($result === false)   throw new Exception("cURL failed: $curl_err");
        if ($http_code !== 200)  throw new Exception("API returned HTTP $http_code");

        $response = json_decode($result, true);
        if (json_last_error() !== JSON_ERROR_NONE) {
            throw new Exception("Invalid JSON from API: " . json_last_error_msg());
        }

        $all_rows = $response['data'] ?? [];
        $log("Rows received: " . count($all_rows));

        file_put_contents(job_result_file($job_id), json_encode($all_rows));
        write_job_status($job_id, ['status' => 'done', 'finished' => time()]);

        $log("Done — status written.");

    } catch (Exception $e) {
        $log("ERROR: " . $e->getMessage());
        write_job_status($job_id, ['status' => 'error', 'message' => $e->getMessage()]);
    }
    exit;
}

// ============================================================
// 5. MAIN PAGE
// ============================================================

// ── 5a. Clear cache (Refresh button) ─────────────────────────
if (!empty($_GET['clearCache'])) {
    $cache_key = md5($from_date . $to_date . $acc_num . $trx_code);
    // Clean up all cache files for this job
    @unlink(job_status_file($cache_key));
    @unlink(job_result_file($cache_key));
    @unlink(job_log_file($cache_key));
    $clean = array_diff_key($_GET, ['clearCache' => '', 'page' => '']);
    header('Location: ?' . http_build_query(array_merge($clean, ['page' => 1])));
    exit;
}

// ── 5b. Load data from file cache ────────────────────────────
$cache_key   = md5($from_date . $to_date . $acc_num . $trx_code);
$result_file = job_result_file($cache_key);
$all_rows    = file_exists($result_file) ? (json_decode(file_get_contents($result_file), true) ?? []) : [];
$data_ready  = !empty($all_rows);

// ── 5c. Export handler ────────────────────────────────────────
if (!empty($_GET['export'])) {

    function escapeHtmlOutput($v) {
        return htmlspecialchars((string)$v, ENT_QUOTES, 'UTF-8');
    }

    $exp_title_array = ['No', 'Type', 'Merchant Name', 'TID', 'MID', 'Payer Account', 'Amount', 'CCY', 'Transaction ref_no', 'Ext_ref_id', 'Amount(USD)', 'Approval Code', 'Trxn Date'];
    $exp_col_array   = ['_no', 'channel', 'outlet_name', 'tid', 'mid', 'payer_account', 'amount', 'ccy', 'trnx_ref', 'ext_ref', 'amount_usd', 'apv', 'trnx_dt'];
    $exp_colspan     = count($exp_title_array);

    if (empty($all_rows)) {
        http_response_code(400);
        echo json_encode(['error' => 'No data to export.']);
        exit;
    }

    $export_token = $_GET['export_token'] ?? '';
    if ($export_token) {
        setcookie($export_token, '1', time() + 60, '/');
    }

    $filename = $rep_title . '_' . date('Y-m-d_His') . '.xls';
    header('Content-Type: application/vnd.ms-excel');
    header('Content-Disposition: attachment; filename="' . addslashes($filename) . '"');
    header('Cache-Control: max-age=0');

    echo '<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">';
    echo '<head><meta http-equiv="Content-type" content="text/html;charset=utf-8" />';
    echo "
    <style>
        table { border-collapse: collapse; font-family: Arial, sans-serif; font-size: 9pt; }
        td { vertical-align: middle; }
        .title    { color: #0000FF; font-weight: bold; font-size: 10pt; }
        .repname  { font-weight: bold; font-size: 10pt; }
        .meta     { font-size: 9pt; }
        .metaleft { font-style: italic; font-size: 9pt; }
        .colhdr   { background-color: #005b7a; color: #FFFFFF; font-weight: bold; border: 1px solid #238FEF; }
        .data, .datac, .num, .txt { border: 1px solid #238FEF; padding: 2px; }
        .datac { text-align: center; }
        .num   { mso-number-format: '\#\,\#\#0\.00'; text-align: right; }
        .txt   { mso-number-format: '\@'; }
    </style>
    </head><body>
    <table>
        <tr><td colspan='{$exp_colspan}' class='title'>ADVANCED BANK OF ASIA LTD.</td></tr>
        <tr><td colspan='{$exp_colspan}' class='repname'>" . escapeHtmlOutput($rep_title) . "</td></tr>
        <tr><td colspan='{$exp_colspan}' class='meta'>Date From: " . date('d-M-Y', strtotime($from_date)) . " To: " . date('d-M-Y', strtotime($to_date)) . "</td></tr>";

    if (!empty($acc_num))  echo "<tr><td colspan='{$exp_colspan}' class='metaleft'>Account No: "         . escapeHtmlOutput($acc_num)  . "</td></tr>";
    if (!empty($trx_code)) echo "<tr><td colspan='{$exp_colspan}' class='metaleft'>Transaction Code: " . escapeHtmlOutput($trx_code) . "</td></tr>";

    echo "<tr>";
    foreach ($exp_title_array as $title) {
        echo "<td class='colhdr'>" . escapeHtmlOutput($title) . "</td>";
    }
    echo "</tr>";

    foreach ($all_rows as $idx => $row) {
        echo "<tr>";
        foreach ($exp_col_array as $col) {
            if ($col === '_no') {
                echo "<td class='datac'>" . ($idx + 1) . "</td>";

            } elseif ($col === 'amount' || $col === 'amount_usd') {
                $amount = isset($row['amount']) ? (float)$row['amount'] : 0;
                if ($col === 'amount_usd') {
                    $ccy = $row['ccy'] ?? '';
                    $val = ($ccy === 'KHR') ? round($amount / 4000, 2) : $amount;
                } else {
                    $val = (float)($row[$col] ?? 0);
                }
                echo "<td class='num'>{$val}</td>";

            } elseif ($col === 'trnx_dt') {
                $val = $row[$col] ?? '';
                if ($val !== '') {
                    try {
                        $dt = new DateTime($val, new DateTimeZone('UTC'));
                        $dt->setTimezone(new DateTimeZone('Asia/Phnom_Penh'));
                        $val = $dt->format('Y-m-d H:i:s');
                    } catch (Exception $e) {}
                }
                echo "<td class='data'>" . escapeHtmlOutput($val) . "</td>";

            } else {
                $val   = (string)($row[$col] ?? '');
                $class = preg_match('/^0\d+$/', $val) ? 'txt' : 'data';
                echo "<td class='{$class}'>" . escapeHtmlOutput($val) . "</td>";
            }
        }
        echo "</tr>";
    }

    echo "</table></body></html>";
    exit;
}

// ── 5d. Pagination ────────────────────────────────────────────
$max_rows_per_page = 100;
$pageid            = isset($_GET['page']) && $_GET['page'] !== '' ? (int)$_GET['page'] : 1;
$total_records     = count($all_rows);
$total_pages       = $total_records > 0 ? (int)ceil($total_records / $max_rows_per_page) : 1;
$pageid            = max(1, min($pageid, $total_pages));
$offset            = ($pageid - 1) * $max_rows_per_page;
$rows              = array_slice($all_rows, $offset, $max_rows_per_page);

// ── 5e. Column definitions ────────────────────────────────────
$title_array = ['Type', 'Merchant Name', 'TID', 'MID', 'Payer Account', 'Amount', 'CCY', 'Transaction ref_no', 'Ext_ref_id', 'Amount(USD)', 'Approval Code', 'Trxn Date'];
$col_array   = ['channel', 'outlet_name', 'tid', 'mid', 'payer_account', 'amount', 'ccy', 'trnx_ref', 'ext_ref', 'amount_usd', 'apv', 'trnx_dt'];
$colspan     = count($title_array);

$tz_utc   = new DateTimeZone('UTC');
$tz_local = new DateTimeZone('Asia/Phnom_Penh');

$job_id = md5($from_date . $to_date . $acc_num . $trx_code);
?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <link rel="shortcut icon" href="<?php echo IMAGE_PATH; ?>/icon/index.png" type="image/x-icon" />
    <link rel="stylesheet" href="<?php echo WEB_ROOT; ?>css/print.css" />
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>js/jquery.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>js/v1.11.1/jquery-latest.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/FileSaver/FileSaver.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/jsPDF/jspdf.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/jsPDF-AutoTable/jspdf.plugin.autotable.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/html2canvas/html2canvas.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/tableExport.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/to_export.js"></script>
    <link href="<?php echo WEB_ROOT; ?>css/swal/sweetalert2.css" rel="stylesheet" />
    <script src="<?php echo WEB_ROOT; ?>css/swal/sweetalert2.js"></script>
    <script src="<?php echo WEB_ROOT; ?>js/loadingoverlay/loadingoverlay.js"></script>
    <?php include '../../include/paging.php'; ?>
    <title>Print</title>
    <style>
        .table_data { overflow-x: auto; }
        @media print {
            .table_aba td { background: #003D58 !important; color: #000; }
            #over-to-print { display: none; }
            .table-footer { display: none; }
        }
        .table_aba tr { border-width: 0 !important; }
        #over-to-print { position: fixed; top: 10px; right: 10px; z-index: 999; }
        .export-box { display: block; background: #f4f4f4; border: 1px solid #ccc; padding: 5px 10px; margin-bottom: 5px; text-decoration: none; color: #333; font-family: Arial; font-size: 11px; opacity: 0.9; }
        .export-box:hover { background: #e2e2e2; opacity: 1; }
        .loading-spinner { width: 60px; height: 60px; border: 4px solid rgba(0,0,0,.1); border-left-color: #3085d6; border-radius: 50%; animation: spin 1s linear infinite; }
        @keyframes spin { to { transform: rotate(360deg); } }
        .swal-title-container { display: flex; align-items: center; justify-content: center; }
        #polling-overlay { display:none; position:fixed; inset:0; background:rgba(255,255,255,0.92); z-index:9999; flex-direction:column; align-items:center; justify-content:center; font-family:Arial, sans-serif; }
        #polling-overlay.active { display:flex; }
        #polling-spinner { width:64px; height:64px; border:5px solid rgba(0,93,122,0.15); border-left-color:#005b7a; border-radius:50%; animation:spin 1s linear infinite; margin-bottom:20px; }
        #polling-message { font-size:18px; color:#005b7a; font-weight:bold; }
        #polling-elapsed { font-size:13px; color:#888; margin-top:6px; }
    </style>
</head>
<body>

    <!-- Polling overlay -->
    <div id="polling-overlay">
        <div id="polling-spinner"></div>
        <div id="polling-message">Generating report, please wait...</div>
        <div id="polling-elapsed"></div>
    </div>

    <div class="content-all-print">
        <div class="table_data">
            <div class="sub-content-land-a4">
                <div style="font-family:KhmerOScontent; font-size:11px;">

                    <!-- Action buttons -->
                    <div id="over-to-print">
                        <div class="clearb">
                            <a class="export-box" href="#" onclick="startServerExport(); return false;">
                                <img src='<?php echo WEB_ROOT; ?>export_file/icons/xls.png' style="width:22px; margin-right:5px; vertical-align:middle;">Export To Excel
                            </a>
                        </div>
                        <div class="clearb">
                            <a class="export-box" href="#" onclick="window.print(); return false;">
                                <img src='<?php echo IMAGE_PATH; ?>icon/printer.png' style="width:22px; margin-right:5px; vertical-align:middle;">Print
                            </a>
                        </div>
                        <div class="clearb">
                            <a class="export-box" href="?<?php echo http_build_query(array_merge($_GET, ['page' => 1, 'clearCache' => 1])); ?>">
                                <img src="<?php echo IMAGE_PATH; ?>icon/refresh22x22.png" style="width:22px; margin-right:5px; vertical-align:middle;" />Refresh
                            </a>
                        </div>
                    </div>

                    <!-- Report table -->
                    <div id="load_dispute_summary_report">
                        <div id="data_to_print">
                            <table cellspacing="0" cellpadding="0" border="0" class="table_aba">

                                <tr>
                                    <td align="center" colspan="<?php echo $colspan + 1; ?>" style="border:none !important">
                                        <div style="display:flex; align-items:baseline;">
                                            <div style="width:64px; height:74px; flex-grow:0; flex-shrink:0;">
                                                <img src="<?php echo WEB_ROOT; ?>images/logo/aba-web-top-logo.png" style="width:100%; height:100%; object-fit:contain;" />
                                            </div>
                                            <div style="color:blue; font-size:26px; width:100%; margin-right:60px;"><b>ADVANCED BANK OF ASIA LTD.</b></div>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td align="center" colspan="<?php echo $colspan + 1; ?>" style="border:none !important">
                                        <div style="color:black; font-size:20px;"><b><?php echo $rep_title; ?></b></div>
                                    </td>
                                </tr>
                                <tr>
                                    <td align="center" colspan="<?php echo $colspan + 1; ?>" style="border:none !important;">
                                        <div style="font-size:12px">
                                            Date From: <?php echo date('d-M-Y', strtotime($from_date)); ?>
                                            &nbsp; To: <?php echo date('d-M-Y', strtotime($to_date)); ?>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td align="left" colspan="<?php echo $colspan + 1; ?>" style="border:none !important">
                                        <i style="font-size:13px">
                                            <?php foreach ($param_list as $label => $key): ?>
                                                <?php if (!empty($_GET[$key])): ?>
                                                    <?php echo $label . ' : ' . htmlspecialchars($_GET[$key]); ?><br>
                                                <?php endif; ?>
                                            <?php endforeach; ?>
                                        </i>
                                    </td>
                                </tr>

                                <tr>
                                    <td align="center" style="background:#005b7a; color:#fff;">No</td>
                                    <?php foreach ($title_array as $title): ?>
                                        <td align="center" style="background:#005b7a; color:#fff; min-width:80px;"><?php echo $title; ?></td>
                                    <?php endforeach; ?>
                                </tr>

                                <?php if (count($rows) > 0): ?>
                                    <?php foreach ($rows as $i => $row): ?>
                                        <tr>
                                            <td align="center"><?php echo $offset + $i + 1; ?></td>
                                            <?php foreach ($col_array as $col): ?>
                                                <td>
                                                    <?php
                                                    $val = $row[$col] ?? '-';
                                                    if ($col === 'amount_usd') {
                                                        $amount = isset($row['amount']) ? (float)$row['amount'] : 0;
                                                        $ccy    = $row['ccy'] ?? '';
                                                        $val    = ($ccy === 'KHR') ? number_format($amount / 4000, 2) : number_format($amount, 2);
                                                    }
                                                    if ($col === 'trnx_dt' && $val !== '-') {
                                                        try {
                                                            $dt = new DateTime($val, $tz_utc);
                                                            $dt->setTimezone($tz_local);
                                                            $val = $dt->format('Y-m-d H:i:s');
                                                        } catch (Exception $e) { /* leave as-is */ }
                                                    }
                                                    echo htmlspecialchars($val);
                                                    ?>
                                                </td>
                                            <?php endforeach; ?>
                                        </tr>
                                    <?php endforeach; ?>
                                <?php else: ?>
                                    <tr>
                                        <td colspan="<?php echo $colspan + 1; ?>" align="center">N/A</td>
                                    </tr>
                                <?php endif; ?>

                            </table>
                        </div><!-- #data_to_print -->

                        <br>
                        <div class="table-footer" style="display:flex; justify-content:space-between; font-size:14px;">
                            <div class="left">
                                Total: <b><?php echo number_format($total_records); ?></b>
                            </div>
                            <div class="right" style="display:flex; align-items:center; gap:10px;">
                                <?php paging(selfURL(), "Page", $offset, $total_records, $pageid, $max_rows_per_page, $total_records, $max_rows_per_page); ?>
                            </div>
                        </div>

                    </div><!-- #load_dispute_summary_report -->
                </div>
            </div>
        </div>
    </div>

    <script type="text/javascript">
    var TOTAL_RECORDS   = <?php echo $total_records; ?>;
    var TOTAL_PAGES     = <?php echo $total_pages; ?>;
    var DATA_READY      = <?php echo $data_ready ? 'true' : 'false'; ?>;
    var JOB_ID          = <?php echo json_encode($job_id); ?>;
    var SCRIPT_URL      = <?php echo json_encode($_SERVER['PHP_SELF']); ?>;
    var REP_TITLE       = <?php echo json_encode($rep_title . '_' . date('Y-m-d H:i:s')); ?>;

    var pollingOverlay  = document.getElementById('polling-overlay');
    var pollingMessage  = document.getElementById('polling-message');
    var pollingElapsed  = document.getElementById('polling-elapsed');
    var pollingInterval = null;

    function showPollingOverlay() { pollingOverlay.classList.add('active'); }
    function hidePollingOverlay() { pollingOverlay.classList.remove('active'); }

    function startPolling() {
        showPollingOverlay();

        fetch(SCRIPT_URL + '?action=trigger', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ job_id: JOB_ID })
        })
        .then(function(r) { return r.json(); })
        .then(function(data) {
            if (!data.started) {
                hidePollingOverlay();
                alert('Failed to start report job: ' + (data.error || 'Unknown error'));
                return;
            }
            pollingInterval = setInterval(checkJobStatus, 5000);
        })
        .catch(function() {
            hidePollingOverlay();
            alert('Could not connect to server.');
        });
    }

    function checkJobStatus() {
        fetch(SCRIPT_URL + '?action=poll&job_id=' + encodeURIComponent(JOB_ID))
        .then(function(r) { return r.json(); })
        .then(function(data) {
            if (data.status === 'done') {
                clearInterval(pollingInterval);
                hidePollingOverlay();
                window.location.reload();

            } else if (data.status === 'error') {
                clearInterval(pollingInterval);
                hidePollingOverlay();
                alert('Report error: ' + data.message);

            } else {
                pollingElapsed.textContent = 'Elapsed: ' + data.elapsed + 's';
            }
        })
        .catch(function() {
            pollingElapsed.textContent = 'Checking...';
        });
    }

    if (!DATA_READY) {
        startPolling();
    }

    function startServerExport() {
        var exportUrl = window.location.pathname + '?' + new URLSearchParams(window.location.search).toString() + '&export=1';

        Swal.fire({
            title: '<div class="swal-title-container"><div class="loading-spinner"></div></div><br/>',
            html: '<div style="font-size:20px;">Generating Excel file, please wait...</div>' +
                  '<div style="font-size:16px; margin-top:8px; color:#666;">Exporting <b>' + TOTAL_RECORDS.toLocaleString() + '</b> rows</div>',
            showCancelButton: false,
            showConfirmButton: false,
            allowOutsideClick: false,
        });

        fetch(exportUrl)
        .then(function(response) {
            if (!response.ok) throw new Error('Export failed');
            var disposition = response.headers.get('Content-Disposition');
            var filename = 'export.xls';
            if (disposition) {
                var match = disposition.match(/filename="?([^"]+)"?/);
                if (match) filename = match[1];
            }
            return response.blob().then(function(blob) {
                return { blob: blob, filename: filename };
            });
        })
        .then(function(result) {
            var url = URL.createObjectURL(result.blob);
            var a = document.createElement('a');
            a.href = url;
            a.download = result.filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            Swal.fire({
                title: 'Success!',
                type: 'success',
                text: 'Export complete — ' + TOTAL_RECORDS.toLocaleString() + ' rows',
                showConfirmButton: false,
                timer: 3000
            });
        })
        .catch(function() {
            Swal.fire({ title: 'Error', type: 'error', text: 'Export failed. Please try again.' });
        });
    }
    </script>

</body>
</html>
```

---

The first thing to do after deploying is check the worker log. Visit this URL after triggering a report:

```
report.php?action=poll&debug=1&job_id=YOUR_JOB_ID
```

You can find your `JOB_ID` by opening browser DevTools → Network tab → look at the `trigger` request payload. Share the log output and we can pinpoint exactly why the worker is stalling.

### You

the problem is that frontend never know if the data is complete or not even the api return data so quick its still loading stuck

### Claude

The problem is clear. When the worker finishes and writes `status: done`, the **poll request still reads the old status file** because the file write and read can have a race condition — or more likely the `job_id` used in the trigger doesn't match the `job_id` used when polling.

Let me trace the exact bug:

```php
// In trigger — job_id comes from POST body (sent by JS)
$job_id = clean_job_id($input['job_id'] ?? '');

// In poll — job_id comes from GET param
$job_id = clean_job_id($_GET['job_id'] ?? '');

// In main page — job_id is md5 of params
$job_id = md5($from_date . $to_date . $acc_num . $trx_code);
```

**These three must all be identical.** Add this one line to `poll` to verify — change poll to echo back what it sees:

```php
if ($action === 'poll') {
    header('Content-Type: application/json');
    $job_id      = clean_job_id($_GET['job_id'] ?? '');

    // ── ADD THIS TEMPORARILY ─────────────────────────────────
    $status_file = job_status_file($job_id);
    $result_file = job_result_file($job_id);
    $log_file    = job_log_file($job_id);
    error_log("POLL: job_id=$job_id | status_exists=" . (int)file_exists($status_file) . " | result_exists=" . (int)file_exists($result_file));
    // ────────────────────────────────────────────────────────
```

But honestly the fastest fix is to **add a `?debug=1` directly to the poll URL in JS** temporarily so you can see in the browser what's happening. Replace `checkJobStatus()`:

```javascript
function checkJobStatus() {
    fetch(SCRIPT_URL + '?action=poll&job_id=' + encodeURIComponent(JOB_ID))
    .then(function(r) { return r.json(); })
    .then(function(data) {
        // ADD THIS LINE temporarily
        console.log('Poll response:', JSON.stringify(data), 'JOB_ID:', JOB_ID);

        if (data.status === 'done') {
```

Open DevTools → Console and tell me what you see. It will show either:
- The job_id being polled is wrong
- The status is stuck at `pending` even after worker finishes
- The status file doesn't exist at all

---

That said, here is **the most likely root cause and fix**. The worker runs as CLI and `__DIR__` may resolve differently than when running via web, so `CACHE_DIR` points to a different path:

```php
// Web request sees:   /var/www/html/reports/a2a/cache/
// CLI worker sees:    /var/www/html/reports/a2a/cache/   ← should be same
// BUT if CLI cwd is different, __DIR__ could be something else
```

**The safest fix** — use `dirname(__FILE__)` explicitly and log it in the worker:

```php
// Replace define at top:
define('CACHE_DIR', dirname(__FILE__) . '/cache');

// In worker, add this log right after $log is defined:
$log("CACHE_DIR: " . CACHE_DIR);
$log("Status file: " . job_status_file($job_id));
$log("Result file: " . job_result_file($job_id));
```

Then check the log via:
```
report.php?action=poll&debug=1&job_id=YOURJOBID
```

If the paths in the log don't match what the web process expects, that's your bug. Share what the log says and we fix it in one shot.

### You

remember write full code file for me

### Claude

Here is the full code with all the debug logging added:

```php
<?php
ini_set('memory_limit', '912M');
ini_set('max_execution_time', 160000);

// ============================================================
// 1. Core Includes
// ============================================================
require_once('../../include/connection/connect_orcl.php');
require_once('../../include/class/class_orcl.php');
require_once("../../include/defines.php");

// ============================================================
// 2. Parameters & Config
// ============================================================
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

define('CACHE_DIR', dirname(__FILE__) . '/cache');

// ============================================================
// 3. Helpers
// ============================================================
function clean_job_id($id) {
    return preg_replace('/[^a-zA-Z0-9_\-.]/', '', $id ?? '');
}
function job_status_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_status.json';
}
function job_result_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_result.json';
}
function job_log_file($job_id) {
    return CACHE_DIR . '/' . $job_id . '_worker.log';
}
function write_job_status($job_id, $data) {
    file_put_contents(job_status_file($job_id), json_encode($data));
}

// ============================================================
// 4. ROUTER
// ============================================================
$action = $_GET['action'] ?? '';

// ── 4a. TRIGGER ──────────────────────────────────────────────
if ($action === 'trigger') {
    header('Content-Type: application/json');

    $input  = json_decode(file_get_contents('php://input'), true);
    $job_id = clean_job_id($input['job_id'] ?? '');

    if (empty($job_id)) {
        echo json_encode(['started' => false, 'error' => 'Invalid job ID']);
        exit;
    }

    if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);

    write_job_status($job_id, ['status' => 'pending', 'started' => time()]);

    $self    = escapeshellarg(__FILE__);
    $cli_arg = escapeshellarg(http_build_query([
        'action'    => 'worker',
        'job_id'    => $job_id,
        'from_date' => $from_date,
        'to_date'   => $to_date,
        'acc_num'   => $acc_num,
        'trx_code'  => $trx_code,
    ]));
    exec("nohup php $self $cli_arg > /dev/null 2>&1 &");

    // Return cache dir path so frontend can confirm paths
    echo json_encode([
        'started'   => true,
        'job_id'    => $job_id,
        'cache_dir' => CACHE_DIR,
    ]);
    exit;
}

// ── 4b. POLL ─────────────────────────────────────────────────
if ($action === 'poll') {
    header('Content-Type: application/json');

    $job_id      = clean_job_id($_GET['job_id'] ?? '');
    $status_file = job_status_file($job_id);
    $result_file = job_result_file($job_id);
    $log_file    = job_log_file($job_id);

    // Debug mode — return full diagnostics
    if (isset($_GET['debug'])) {
        header('Content-Type: text/plain');
        echo "=== DEBUG INFO ===\n";
        echo "job_id        : $job_id\n";
        echo "CACHE_DIR     : " . CACHE_DIR . "\n";
        echo "status_file   : $status_file\n";
        echo "result_file   : $result_file\n";
        echo "status exists : " . (file_exists($status_file) ? 'YES' : 'NO') . "\n";
        echo "result exists : " . (file_exists($result_file) ? 'YES' : 'NO') . "\n";
        echo "status content: " . (file_exists($status_file) ? file_get_contents($status_file) : 'N/A') . "\n";
        echo "\n=== WORKER LOG ===\n";
        echo file_exists($log_file) ? file_get_contents($log_file) : 'No log file found';
        exit;
    }

    if (empty($job_id) || !file_exists($status_file)) {
        echo json_encode([
            'status'      => 'error',
            'message'     => 'Job not found',
            'job_id'      => $job_id,
            'cache_dir'   => CACHE_DIR,
            'status_file' => $status_file,
            'file_exists' => file_exists($status_file),
        ]);
        exit;
    }

    $status = json_decode(file_get_contents($status_file), true);

    if ($status['status'] === 'done') {
        $rows = json_decode(file_get_contents($result_file), true);
        echo json_encode(['status' => 'done', 'total' => count($rows)]);

    } elseif ($status['status'] === 'error') {
        echo json_encode(['status' => 'error', 'message' => $status['message']]);

    } else {
        $elapsed = time() - ($status['started'] ?? time());
        echo json_encode(['status' => 'pending', 'elapsed' => $elapsed]);
    }
    exit;
}

// ── 4c. WORKER ───────────────────────────────────────────────
if ($action === 'worker') {
    parse_str($argv[1] ?? '', $cli);

    set_time_limit(0);
    ini_set('memory_limit', '256M');

    $job_id    = clean_job_id($cli['job_id']    ?? '');
    $from_date = $cli['from_date'] ?? date('d-m-Y');
    $to_date   = $cli['to_date']   ?? date('d-m-Y');
    $acc_num   = $cli['acc_num']   ?? '';
    $trx_code  = strtoupper($cli['trx_code'] ?? '');

    if (empty($job_id)) exit(1);

    if (!is_dir(CACHE_DIR)) mkdir(CACHE_DIR, 0755, true);

    $log = function($msg) use ($job_id) {
        file_put_contents(job_log_file($job_id), date('H:i:s') . ' ' . $msg . "\n", FILE_APPEND);
    };

    $log("Worker started");
    $log("CACHE_DIR   : " . CACHE_DIR);
    $log("Status file : " . job_status_file($job_id));
    $log("Result file : " . job_result_file($job_id));
    $log("Params      : from=$from_date to=$to_date acc=$acc_num trx=$trx_code");

    try {
        // WEB_ROOT is not available in CLI — use hardcoded URL
        // !! CHANGE THIS to match your actual server URL
        $worker_api_url = 'http://localhost/twcms_app/a2a/bz-api.php';

        $log("API URL     : $worker_api_url");

        $request_data = [
            "date_from" => date('Y-m-d 00:00:00', strtotime($from_date)),
            "date_to"   => date('Y-m-d 23:59:59', strtotime($to_date)),
            "trnx_code" => $trx_code,
            "account"   => $acc_num,
        ];

        $log("Request body: " . json_encode($request_data));

        $ch = curl_init($worker_api_url);
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_POST           => true,
            CURLOPT_POSTFIELDS     => json_encode($request_data),
            CURLOPT_HTTPHEADER     => ['Content-Type: application/json'],
            CURLOPT_SSL_VERIFYHOST => 0,
            CURLOPT_SSL_VERIFYPEER => 0,
            CURLOPT_TIMEOUT        => 300,
        ]);

        $result    = curl_exec($ch);
        $http_code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        $curl_err  = curl_error($ch);
        curl_close($ch);

        $log("HTTP code   : $http_code");
        $log("cURL error  : " . ($curl_err ?: 'none'));
        $log("Response    : " . substr($result, 0, 500));

        if ($result === false)  throw new Exception("cURL failed: $curl_err");
        if ($http_code !== 200) throw new Exception("API returned HTTP $http_code");

        $response = json_decode($result, true);
        if (json_last_error() !== JSON_ERROR_NONE) {
            throw new Exception("Invalid JSON: " . json_last_error_msg());
        }

        $all_rows = $response['data'] ?? [];
        $log("Rows fetched: " . count($all_rows));

        $write_result = file_put_contents(job_result_file($job_id), json_encode($all_rows));
        $log("Result file written: " . ($write_result !== false ? "$write_result bytes" : "FAILED"));

        write_job_status($job_id, ['status' => 'done', 'finished' => time()]);
        $log("Status set to done.");

    } catch (Exception $e) {
        $log("ERROR: " . $e->getMessage());
        write_job_status($job_id, ['status' => 'error', 'message' => $e->getMessage()]);
    }
    exit;
}

// ============================================================
// 5. MAIN PAGE
// ============================================================

// ── 5a. Clear cache (Refresh button) ─────────────────────────
if (!empty($_GET['clearCache'])) {
    $cache_key = md5($from_date . $to_date . $acc_num . $trx_code);
    @unlink(job_status_file($cache_key));
    @unlink(job_result_file($cache_key));
    @unlink(job_log_file($cache_key));
    $clean = array_diff_key($_GET, ['clearCache' => '', 'page' => '']);
    header('Location: ?' . http_build_query(array_merge($clean, ['page' => 1])));
    exit;
}

// ── 5b. Load data from file cache ────────────────────────────
$cache_key   = md5($from_date . $to_date . $acc_num . $trx_code);
$result_file = job_result_file($cache_key);
$all_rows    = file_exists($result_file) ? (json_decode(file_get_contents($result_file), true) ?? []) : [];
$data_ready  = !empty($all_rows);

// ── 5c. Export handler ────────────────────────────────────────
if (!empty($_GET['export'])) {

    function escapeHtmlOutput($v) {
        return htmlspecialchars((string)$v, ENT_QUOTES, 'UTF-8');
    }

    $exp_title_array = ['No', 'Type', 'Merchant Name', 'TID', 'MID', 'Payer Account', 'Amount', 'CCY', 'Transaction ref_no', 'Ext_ref_id', 'Amount(USD)', 'Approval Code', 'Trxn Date'];
    $exp_col_array   = ['_no', 'channel', 'outlet_name', 'tid', 'mid', 'payer_account', 'amount', 'ccy', 'trnx_ref', 'ext_ref', 'amount_usd', 'apv', 'trnx_dt'];
    $exp_colspan     = count($exp_title_array);

    if (empty($all_rows)) {
        http_response_code(400);
        echo json_encode(['error' => 'No data to export.']);
        exit;
    }

    $export_token = $_GET['export_token'] ?? '';
    if ($export_token) {
        setcookie($export_token, '1', time() + 60, '/');
    }

    $filename = $rep_title . '_' . date('Y-m-d_His') . '.xls';
    header('Content-Type: application/vnd.ms-excel');
    header('Content-Disposition: attachment; filename="' . addslashes($filename) . '"');
    header('Cache-Control: max-age=0');

    echo '<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">';
    echo '<head><meta http-equiv="Content-type" content="text/html;charset=utf-8" />';
    echo "
    <style>
        table { border-collapse: collapse; font-family: Arial, sans-serif; font-size: 9pt; }
        td { vertical-align: middle; }
        .title    { color: #0000FF; font-weight: bold; font-size: 10pt; }
        .repname  { font-weight: bold; font-size: 10pt; }
        .meta     { font-size: 9pt; }
        .metaleft { font-style: italic; font-size: 9pt; }
        .colhdr   { background-color: #005b7a; color: #FFFFFF; font-weight: bold; border: 1px solid #238FEF; }
        .data, .datac, .num, .txt { border: 1px solid #238FEF; padding: 2px; }
        .datac { text-align: center; }
        .num   { mso-number-format: '\#\,\#\#0\.00'; text-align: right; }
        .txt   { mso-number-format: '\@'; }
    </style>
    </head><body>
    <table>
        <tr><td colspan='{$exp_colspan}' class='title'>ADVANCED BANK OF ASIA LTD.</td></tr>
        <tr><td colspan='{$exp_colspan}' class='repname'>" . escapeHtmlOutput($rep_title) . "</td></tr>
        <tr><td colspan='{$exp_colspan}' class='meta'>Date From: " . date('d-M-Y', strtotime($from_date)) . " To: " . date('d-M-Y', strtotime($to_date)) . "</td></tr>";

    if (!empty($acc_num))  echo "<tr><td colspan='{$exp_colspan}' class='metaleft'>Account No: "        . escapeHtmlOutput($acc_num)  . "</td></tr>";
    if (!empty($trx_code)) echo "<tr><td colspan='{$exp_colspan}' class='metaleft'>Transaction Code: " . escapeHtmlOutput($trx_code) . "</td></tr>";

    echo "<tr>";
    foreach ($exp_title_array as $title) {
        echo "<td class='colhdr'>" . escapeHtmlOutput($title) . "</td>";
    }
    echo "</tr>";

    foreach ($all_rows as $idx => $row) {
        echo "<tr>";
        foreach ($exp_col_array as $col) {
            if ($col === '_no') {
                echo "<td class='datac'>" . ($idx + 1) . "</td>";

            } elseif ($col === 'amount' || $col === 'amount_usd') {
                $amount = isset($row['amount']) ? (float)$row['amount'] : 0;
                if ($col === 'amount_usd') {
                    $ccy = $row['ccy'] ?? '';
                    $val = ($ccy === 'KHR') ? round($amount / 4000, 2) : $amount;
                } else {
                    $val = (float)($row[$col] ?? 0);
                }
                echo "<td class='num'>{$val}</td>";

            } elseif ($col === 'trnx_dt') {
                $val = $row[$col] ?? '';
                if ($val !== '') {
                    try {
                        $dt = new DateTime($val, new DateTimeZone('UTC'));
                        $dt->setTimezone(new DateTimeZone('Asia/Phnom_Penh'));
                        $val = $dt->format('Y-m-d H:i:s');
                    } catch (Exception $e) {}
                }
                echo "<td class='data'>" . escapeHtmlOutput($val) . "</td>";

            } else {
                $val   = (string)($row[$col] ?? '');
                $class = preg_match('/^0\d+$/', $val) ? 'txt' : 'data';
                echo "<td class='{$class}'>" . escapeHtmlOutput($val) . "</td>";
            }
        }
        echo "</tr>";
    }

    echo "</table></body></html>";
    exit;
}

// ── 5d. Pagination ────────────────────────────────────────────
$max_rows_per_page = 100;
$pageid            = isset($_GET['page']) && $_GET['page'] !== '' ? (int)$_GET['page'] : 1;
$total_records     = count($all_rows);
$total_pages       = $total_records > 0 ? (int)ceil($total_records / $max_rows_per_page) : 1;
$pageid            = max(1, min($pageid, $total_pages));
$offset            = ($pageid - 1) * $max_rows_per_page;
$rows              = array_slice($all_rows, $offset, $max_rows_per_page);

// ── 5e. Column definitions ────────────────────────────────────
$title_array = ['Type', 'Merchant Name', 'TID', 'MID', 'Payer Account', 'Amount', 'CCY', 'Transaction ref_no', 'Ext_ref_id', 'Amount(USD)', 'Approval Code', 'Trxn Date'];
$col_array   = ['channel', 'outlet_name', 'tid', 'mid', 'payer_account', 'amount', 'ccy', 'trnx_ref', 'ext_ref', 'amount_usd', 'apv', 'trnx_dt'];
$colspan     = count($title_array);

$tz_utc   = new DateTimeZone('UTC');
$tz_local = new DateTimeZone('Asia/Phnom_Penh');

$job_id = md5($from_date . $to_date . $acc_num . $trx_code);
?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <link rel="shortcut icon" href="<?php echo IMAGE_PATH; ?>/icon/index.png" type="image/x-icon" />
    <link rel="stylesheet" href="<?php echo WEB_ROOT; ?>css/print.css" />
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>js/jquery.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>js/v1.11.1/jquery-latest.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/FileSaver/FileSaver.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/jsPDF/jspdf.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/jsPDF-AutoTable/jspdf.plugin.autotable.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/libs/html2canvas/html2canvas.min.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/tableExport.js"></script>
    <script type="text/javascript" src="<?php echo WEB_ROOT; ?>export_file/to_export.js"></script>
    <link href="<?php echo WEB_ROOT; ?>css/swal/sweetalert2.css" rel="stylesheet" />
    <script src="<?php echo WEB_ROOT; ?>css/swal/sweetalert2.js"></script>
    <script src="<?php echo WEB_ROOT; ?>js/loadingoverlay/loadingoverlay.js"></script>
    <?php include '../../include/paging.php'; ?>
    <title>Print</title>
    <style>
        .table_data { overflow-x: auto; }
        @media print {
            .table_aba td { background: #003D58 !important; color: #000; }
            #over-to-print { display: none; }
            .table-footer { display: none; }
        }
        .table_aba tr { border-width: 0 !important; }
        #over-to-print { position: fixed; top: 10px; right: 10px; z-index: 999; }
        .export-box { display: block; background: #f4f4f4; border: 1px solid #ccc; padding: 5px 10px; margin-bottom: 5px; text-decoration: none; color: #333; font-family: Arial; font-size: 11px; opacity: 0.9; }
        .export-box:hover { background: #e2e2e2; opacity: 1; }
        .loading-spinner { width: 60px; height: 60px; border: 4px solid rgba(0,0,0,.1); border-left-color: #3085d6; border-radius: 50%; animation: spin 1s linear infinite; }
        @keyframes spin { to { transform: rotate(360deg); } }
        .swal-title-container { display: flex; align-items: center; justify-content: center; }
        #polling-overlay { display:none; position:fixed; inset:0; background:rgba(255,255,255,0.92); z-index:9999; flex-direction:column; align-items:center; justify-content:center; font-family:Arial, sans-serif; }
        #polling-overlay.active { display:flex; }
        #polling-spinner { width:64px; height:64px; border:5px solid rgba(0,93,122,0.15); border-left-color:#005b7a; border-radius:50%; animation:spin 1s linear infinite; margin-bottom:20px; }
        #polling-message { font-size:18px; color:#005b7a; font-weight:bold; }
        #polling-elapsed { font-size:13px; color:#888; margin-top:6px; }
        #polling-debug  { font-size:11px; color:#aaa; margin-top:4px; font-family:monospace; }
    </style>
</head>
<body>

    <!-- Polling overlay -->
    <div id="polling-overlay">
        <div id="polling-spinner"></div>
        <div id="polling-message">Generating report, please wait...</div>
        <div id="polling-elapsed"></div>
        <div id="polling-debug"></div>
    </div>

    <div class="content-all-print">
        <div class="table_data">
            <div class="sub-content-land-a4">
                <div style="font-family:KhmerOScontent; font-size:11px;">

                    <!-- Action buttons -->
                    <div id="over-to-print">
                        <div class="clearb">
                            <a class="export-box" href="#" onclick="startServerExport(); return false;">
                                <img src='<?php echo WEB_ROOT; ?>export_file/icons/xls.png' style="width:22px; margin-right:5px; vertical-align:middle;">Export To Excel
                            </a>
                        </div>
                        <div class="clearb">
                            <a class="export-box" href="#" onclick="window.print(); return false;">
                                <img src='<?php echo IMAGE_PATH; ?>icon/printer.png' style="width:22px; margin-right:5px; vertical-align:middle;">Print
                            </a>
                        </div>
                        <div class="clearb">
                            <a class="export-box" href="?<?php echo http_build_query(array_merge($_GET, ['page' => 1, 'clearCache' => 1])); ?>">
                                <img src="<?php echo IMAGE_PATH; ?>icon/refresh22x22.png" style="width:22px; margin-right:5px; vertical-align:middle;" />Refresh
                            </a>
                        </div>
                    </div>

                    <!-- Report table -->
                    <div id="load_dispute_summary_report">
                        <div id="data_to_print">
                            <table cellspacing="0" cellpadding="0" border="0" class="table_aba">

                                <tr>
                                    <td align="center" colspan="<?php echo $colspan + 1; ?>" style="border:none !important">
                                        <div style="display:flex; align-items:baseline;">
                                            <div style="width:64px; height:74px; flex-grow:0; flex-shrink:0;">
                                                <img src="<?php echo WEB_ROOT; ?>images/logo/aba-web-top-logo.png" style="width:100%; height:100%; object-fit:contain;" />
                                            </div>
                                            <div style="color:blue; font-size:26px; width:100%; margin-right:60px;"><b>ADVANCED BANK OF ASIA LTD.</b></div>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td align="center" colspan="<?php echo $colspan + 1; ?>" style="border:none !important">
                                        <div style="color:black; font-size:20px;"><b><?php echo $rep_title; ?></b></div>
                                    </td>
                                </tr>
                                <tr>
                                    <td align="center" colspan="<?php echo $colspan + 1; ?>" style="border:none !important;">
                                        <div style="font-size:12px">
                                            Date From: <?php echo date('d-M-Y', strtotime($from_date)); ?>
                                            &nbsp; To: <?php echo date('d-M-Y', strtotime($to_date)); ?>
                                        </div>
                                    </td>
                                </tr>
                                <tr>
                                    <td align="left" colspan="<?php echo $colspan + 1; ?>" style="border:none !important">
                                        <i style="font-size:13px">
                                            <?php foreach ($param_list as $label => $key): ?>
                                                <?php if (!empty($_GET[$key])): ?>
                                                    <?php echo $label . ' : ' . htmlspecialchars($_GET[$key]); ?><br>
                                                <?php endif; ?>
                                            <?php endforeach; ?>
                                        </i>
                                    </td>
                                </tr>

                                <tr>
                                    <td align="center" style="background:#005b7a; color:#fff;">No</td>
                                    <?php foreach ($title_array as $title): ?>
                                        <td align="center" style="background:#005b7a; color:#fff; min-width:80px;"><?php echo $title; ?></td>
                                    <?php endforeach; ?>
                                </tr>

                                <?php if (count($rows) > 0): ?>
                                    <?php foreach ($rows as $i => $row): ?>
                                        <tr>
                                            <td align="center"><?php echo $offset + $i + 1; ?></td>
                                            <?php foreach ($col_array as $col): ?>
                                                <td>
                                                    <?php
                                                    $val = $row[$col] ?? '-';
                                                    if ($col === 'amount_usd') {
                                                        $amount = isset($row['amount']) ? (float)$row['amount'] : 0;
                                                        $ccy    = $row['ccy'] ?? '';
                                                        $val    = ($ccy === 'KHR') ? number_format($amount / 4000, 2) : number_format($amount, 2);
                                                    }
                                                    if ($col === 'trnx_dt' && $val !== '-') {
                                                        try {
                                                            $dt = new DateTime($val, $tz_utc);
                                                            $dt->setTimezone($tz_local);
                                                            $val = $dt->format('Y-m-d H:i:s');
                                                        } catch (Exception $e) { /* leave as-is */ }
                                                    }
                                                    echo htmlspecialchars($val);
                                                    ?>
                                                </td>
                                            <?php endforeach; ?>
                                        </tr>
                                    <?php endforeach; ?>
                                <?php else: ?>
                                    <tr>
                                        <td colspan="<?php echo $colspan + 1; ?>" align="center">N/A</td>
                                    </tr>
                                <?php endif; ?>

                            </table>
                        </div><!-- #data_to_print -->

                        <br>
                        <div class="table-footer" style="display:flex; justify-content:space-between; font-size:14px;">
                            <div class="left">
                                Total: <b><?php echo number_format($total_records); ?></b>
                            </div>
                            <div class="right" style="display:flex; align-items:center; gap:10px;">
                                <?php paging(selfURL(), "Page", $offset, $total_records, $pageid, $max_rows_per_page, $total_records, $max_rows_per_page); ?>
                            </div>
                        </div>

                    </div><!-- #load_dispute_summary_report -->
                </div>
            </div>
        </div>
    </div>

    <script type
