# Background PHP API loop with file logging

- **Created:** 2026-04-09 02:49:38 UTC
- **Updated:** 2026-04-09 02:50:06 UTC
- **Messages:** 2

---

### You

how to request php api loop like 30 day we request 30 times but out page might have only 1 minute before its died i want it to run in backgrond to write response to file

### Claude

You're dealing with a familiar problem — your PHP page has a ~1 minute timeout (nginx/PHP-FPM), but you need to make 30 API calls (one per day for 30 days) which could take much longer.

Here's the pattern, building on what you've already used for the A2A report:

## Option 1: `fastcgi_finish_request()` + file-based status (recommended)

This is the same approach you used for the Bakong gateway calls. The browser gets an immediate response, PHP keeps running in the background.

```php
<?php
// kick_off.php — browser hits this once

session_start();
$jobId = uniqid('job_');
$statusFile = "/tmp/{$jobId}_status.json";
$resultFile = "/tmp/{$jobId}_result.json";

// Write initial status
file_put_contents($statusFile, json_encode([
    'status' => 'running',
    'progress' => 0,
    'total' => 30,
    'current_day' => 0
]));

// Send job ID back to browser immediately
header('Content-Type: application/json');
echo json_encode(['job_id' => $jobId]);

// Detach from nginx/FPM — browser gets response NOW
session_write_close();
fastcgi_finish_request();

// ---- Everything below runs in background ----
set_time_limit(0);
ignore_user_abort(true);

$results = [];

for ($day = 1; $day <= 30; $day++) {
    $date = date('Y-m-d', strtotime("-{$day} days"));
    
    // Your API call
    $ch = curl_init("https://api.example.com/data?date={$date}");
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => 30,
    ]);
    $response = curl_exec($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);

    $results[] = [
        'date' => $date,
        'http_code' => $httpCode,
        'data' => json_decode($response, true)
    ];

    // Update progress file so JS can poll it
    file_put_contents($statusFile, json_encode([
        'status' => 'running',
        'progress' => $day,
        'total' => 30,
        'current_day' => $day
    ]));
}

// Write final result
file_put_contents($resultFile, json_encode($results));
file_put_contents($statusFile, json_encode([
    'status' => 'done',
    'progress' => 30,
    'total' => 30
]));
```

```php
<?php
// poll_status.php — JS polls this every 2-3 seconds

$jobId = $_GET['job_id'] ?? '';
// sanitize — only allow alphanumeric + underscore
if (!preg_match('/^[a-zA-Z0-9_]+$/', $jobId)) {
    die(json_encode(['error' => 'invalid job_id']));
}

$statusFile = "/tmp/{$jobId}_status.json";
$resultFile = "/tmp/{$jobId}_result.json";

if (!file_exists($statusFile)) {
    echo json_encode(['error' => 'job not found']);
    exit;
}

$status = json_decode(file_get_contents($statusFile), true);

if ($status['status'] === 'done' && file_exists($resultFile)) {
    $status['result'] = json_decode(file_get_contents($resultFile), true);
    // cleanup
    @unlink($statusFile);
    @unlink($resultFile);
}

header('Content-Type: application/json');
echo json_encode($status);
```

```javascript
// Frontend — kick off then poll
async function runBatchJob() {
    const resp = await fetch('kick_off.php');
    const { job_id } = await resp.json();
    
    const poll = setInterval(async () => {
        const s = await fetch(`poll_status.php?job_id=${job_id}`);
        const status = await s.json();
        
        // Update progress bar
        document.getElementById('progress').textContent = 
            `${status.progress} / ${status.total}`;
        
        if (status.status === 'done') {
            clearInterval(poll);
            console.log('All done:', status.result);
            // render result or trigger export
        }
    }, 3000); // poll every 3s
}
```

## Option 2: CLI worker via `exec()` (if `fastcgi_finish_request` isn't available)

```php
// kick_off.php
$jobId = uniqid('job_');
$cmd = "php /path/to/worker.php {$jobId} > /dev/null 2>&1 &";
exec($cmd);
echo json_encode(['job_id' => $jobId]);
```

Remember the gotcha you hit before — in CLI context `WEB_ROOT` and session paths differ, so use the `/tmp` file approach for communication, not sessions.

## Key points

- **`fastcgi_finish_request()`** is the cleanest option since you're on nginx + PHP-FPM already. The FPM worker stays alive but the HTTP connection closes.
- **`set_time_limit(0)`** removes PHP's own execution limit so it won't die at 30 seconds.
- **`ignore_user_abort(true)`** prevents PHP from stopping if the browser navigates away.
- **`session_write_close()`** before the loop — otherwise you'll block other requests from the same user (the session lock issue you solved before).
- Write progress to a flat file, not session — avoids the lock contention problem entirely.

This is essentially the same architecture as your A2A Bakong solution, just with a loop of 30 calls instead of one slow call.
