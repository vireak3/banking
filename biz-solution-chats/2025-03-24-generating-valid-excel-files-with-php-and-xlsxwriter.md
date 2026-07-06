# Generating Valid Excel Files with PHP and XLSXWriter

- **Created:** 2025-03-24 10:28:04 UTC
- **Updated:** 2025-03-24 10:32:09 UTC
- **Messages:** 8

---

### You

set_include_path(get_include_path() . PATH_SEPARATOR . "..");
        include_once("xlsxwriter.class.php");
        $header = array(
            'c1-text' => 'string', //text
            'c2-text' => '@', //text
            'c3-integer' => 'integer',
            'c4-integer' => '0',
            'c5-price' => 'price',
            'c6-price' => '#,##0.00', //custom
            'c7-date' => 'date',
            'c8-date' => 'YYYY-MM-DD',
        );
        $rows = array(
            array('x101', 102, 103, 104, 105, 106, '2018-01-07', '2018-01-08'),
            array('x201', 202, 203, 204, 205, 206, '2018-02-07', '2018-02-08'),
            array('x301', 302, 303, 304, 305, 306, '2018-03-07', '2018-03-08'),
            array('x401', 402, 403, 404, 405, 406, '2018-04-07', '2018-04-08'),
            array('x501', 502, 503, 504, 505, 506, '2018-05-07', '2018-05-08'),
            array('x601', 602, 603, 604, 605, 606, '2018-06-07', '2018-06-08'),
            array('x701', 702, 703, 704, 705, 706, '2018-07-07', '2018-07-08'),
        );
        $writer = new XLSXWriter();
        $writer->writeSheetHeader('Sheet1', $header);
        foreach ($rows as $row)
            $writer->writeSheetRow('Sheet1', $row);
        //$writer->writeSheet($rows,'Sheet1', $header);//or write the whole sheet in 1 call
        $file = 'example-simple.xlsx';
        $writer->writeToFile($file);
        if (file_exists($file)) {
            header('Content-Description: File Transfer');
            header('Content-Type: application/octet-stream');
            header('Content-Disposition: attachment; filename="' . basename($file) . '"');
            header('Expires: 0');
            header('Cache-Control: must-revalidate');
            header('Pragma: public');
            header('Content-Length: ' . filesize($file));
            readfile($file);
            unlink($file);
            exit;
        }
when i check file in the system its valid but when download its not valid excel file

### Claude

It looks like you're generating an Excel file with PHP using the XLSXWriter library, but the downloaded file appears corrupted. The issue is likely related to your output handling. Let me explain what's happening and how to fix it:

## The Problem

When you're generating and immediately serving the Excel file for download, some output (like PHP warnings, notices, or whitespace) might be getting included in the file before the actual Excel data begins, corrupting the file structure.

## Solution

Here are a few things to check and fix:

1. **Ensure no output before headers**: Make sure there's absolutely no output (including whitespace, HTML, or PHP notices) before the `header()` calls. Even a single space or newline before `<?php` can cause issues.

2. **Try using output buffering**: Add this at the very beginning of your script:

```php
<?php
ob_start();
// rest of your code
```

3. **Check for BOM (Byte Order Mark)**: Make sure your PHP file is saved without a BOM character.

4. **Exit immediately after download**: You already have an exit statement, which is good.

5. **Modify the download section** like this:

```php
if (file_exists($file)) {
    // Clear any previous output that might corrupt the file
    ob_clean();
    flush();
    
    header('Content-Description: File Transfer');
    header('Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'); // More specific MIME type
    header('Content-Disposition: attachment; filename="' . basename($file) . '"');
    header('Expires: 0');
    header('Cache-Control: must-revalidate');
    header('Pragma: public');
    header('Content-Length: ' . filesize($file));
    
    readfile($file);
    unlink($file);
    exit;
}
```

The key improvements are:
- Using `ob_clean()` and `flush()` to clear any output buffers
- Using the correct MIME type for Excel files
- Making sure no other output interferes with the file download

If this doesn't solve the issue, let me know, and we can try some more advanced debugging approaches.

### You

can u write full code

### Claude

Here's the full code with all the fixes implemented to ensure a properly downloaded Excel file:

```php
<?php
// Start output buffering to prevent any accidental output
ob_start();

// Set include path and include the library
set_include_path(get_include_path() . PATH_SEPARATOR . "..");
include_once("xlsxwriter.class.php");

// Define header with column formats
$header = array(
    'c1-text' => 'string', // text
    'c2-text' => '@',      // text
    'c3-integer' => 'integer',
    'c4-integer' => '0',
    'c5-price' => 'price',
    'c6-price' => '#,##0.00', // custom
    'c7-date' => 'date',
    'c8-date' => 'YYYY-MM-DD',
);

// Define data rows
$rows = array(
    array('x101', 102, 103, 104, 105, 106, '2018-01-07', '2018-01-08'),
    array('x201', 202, 203, 204, 205, 206, '2018-02-07', '2018-02-08'),
    array('x301', 302, 303, 304, 305, 306, '2018-03-07', '2018-03-08'),
    array('x401', 402, 403, 404, 405, 406, '2018-04-07', '2018-04-08'),
    array('x501', 502, 503, 504, 505, 506, '2018-05-07', '2018-05-08'),
    array('x601', 602, 603, 604, 605, 606, '2018-06-07', '2018-06-08'),
    array('x701', 702, 703, 704, 705, 706, '2018-07-07', '2018-07-08'),
);

// Create Excel file
$file = 'example-simple.xlsx';
try {
    // Initialize writer
    $writer = new XLSXWriter();
    
    // Write header and rows
    $writer->writeSheetHeader('Sheet1', $header);
    foreach ($rows as $row) {
        $writer->writeSheetRow('Sheet1', $row);
    }
    
    // Write to file
    $writer->writeToFile($file);
    
    // Check if file exists and serve it for download
    if (file_exists($file)) {
        // Clear any previous output that might corrupt the file
        ob_clean();
        flush();
        
        // Set download headers
        header('Content-Description: File Transfer');
        header('Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');
        header('Content-Disposition: attachment; filename="' . basename($file) . '"');
        header('Expires: 0');
        header('Cache-Control: must-revalidate');
        header('Pragma: public');
        header('Content-Length: ' . filesize($file));
        
        // Output file contents
        readfile($file);
        
        // Delete temporary file
        unlink($file);
        
        // Stop script execution
        exit;
    } else {
        throw new Exception("File could not be created.");
    }
} catch (Exception $e) {
    // If something goes wrong, show error
    echo "Error: " . $e->getMessage();
}
?>
```

Key improvements in this version:

1. Added `ob_start()` at the beginning to capture any accidental output
2. Used `ob_clean()` and `flush()` before sending headers to ensure no output corrupts the file
3. Used the correct MIME type for Excel files (`application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`)
4. Added error handling with try/catch to handle any issues
5. Made sure there's no whitespace or other content outside the PHP tags

This should generate a valid Excel file that downloads correctly. Make sure this file is saved with UTF-8 encoding without BOM to avoid any hidden characters at the beginning.

### You

now with your code its no longer trigger download

### Claude

I see the issue. Let's fix this by ensuring the download is properly triggered. The problem might be in how we're handling the output buffering.

```php
<?php
// Disable any error reporting to prevent PHP notices/warnings in output
error_reporting(0);

// Set include path and include the library
set_include_path(get_include_path() . PATH_SEPARATOR . "..");
include_once("xlsxwriter.class.php");

// Define header with column formats
$header = array(
    'c1-text' => 'string', // text
    'c2-text' => '@',      // text
    'c3-integer' => 'integer',
    'c4-integer' => '0',
    'c5-price' => 'price',
    'c6-price' => '#,##0.00', // custom
    'c7-date' => 'date',
    'c8-date' => 'YYYY-MM-DD',
);

// Define data rows
$rows = array(
    array('x101', 102, 103, 104, 105, 106, '2018-01-07', '2018-01-08'),
    array('x201', 202, 203, 204, 205, 206, '2018-02-07', '2018-02-08'),
    array('x301', 302, 303, 304, 305, 306, '2018-03-07', '2018-03-08'),
    array('x401', 402, 403, 404, 405, 406, '2018-04-07', '2018-04-08'),
    array('x501', 502, 503, 504, 505, 506, '2018-05-07', '2018-05-08'),
    array('x601', 602, 603, 604, 605, 606, '2018-06-07', '2018-06-08'),
    array('x701', 702, 703, 704, 705, 706, '2018-07-07', '2018-07-08'),
);

// Create Excel file
$file = 'example-simple.xlsx';

// Initialize writer
$writer = new XLSXWriter();

// Write header and rows
$writer->writeSheetHeader('Sheet1', $header);
foreach ($rows as $row) {
    $writer->writeSheetRow('Sheet1', $row);
}

// Write to file
$writer->writeToFile($file);

// Check if file exists and serve it for download
if (file_exists($file)) {
    // Set download headers
    header('Content-Description: File Transfer');
    header('Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');
    header('Content-Disposition: attachment; filename="'.basename($file).'"');
    header('Content-Transfer-Encoding: binary');
    header('Expires: 0');
    header('Cache-Control: must-revalidate');
    header('Pragma: public');
    header('Content-Length: ' . filesize($file));
    
    // Output file contents
    readfile($file);
    
    // Delete temporary file
    unlink($file);
    
    // Stop script execution
    exit;
} else {
    echo "Error: File could not be created.";
}
?>
```

Key changes:
1. Removed the output buffering completely as it might be interfering with the download
2. Added `Content-Transfer-Encoding: binary` header
3. Simplified the error handling to avoid any complexity that could cause issues
4. Removed the try/catch block which might have been preventing the headers from being sent

If the download still doesn't trigger, try placing this file in isolation (not as part of a larger application) to ensure nothing else interferes with the output.

### You

its still the same the file is corrupt when download

### Claude

Let's try a different approach. The issue might be related to how the file is being generated or served. Let's simplify further and use a more direct method that has been proven to work reliably:

```php
<?php
// Disable error reporting
error_reporting(0);
ini_set('display_errors', 0);

// Set include path and include the library
set_include_path(get_include_path() . PATH_SEPARATOR . "..");
require_once("xlsxwriter.class.php");

// Define header with column formats
$header = array(
    'c1-text' => 'string', // text
    'c2-text' => '@',      // text
    'c3-integer' => 'integer',
    'c4-integer' => '0',
    'c5-price' => 'price',
    'c6-price' => '#,##0.00', // custom
    'c7-date' => 'date',
    'c8-date' => 'YYYY-MM-DD',
);

// Define data rows
$rows = array(
    array('x101', 102, 103, 104, 105, 106, '2018-01-07', '2018-01-08'),
    array('x201', 202, 203, 204, 205, 206, '2018-02-07', '2018-02-08'),
    array('x301', 302, 303, 304, 305, 306, '2018-03-07', '2018-03-08'),
    array('x401', 402, 403, 404, 405, 406, '2018-04-07', '2018-04-08'),
    array('x501', 502, 503, 504, 505, 506, '2018-05-07', '2018-05-08'),
    array('x601', 602, 603, 604, 605, 606, '2018-06-07', '2018-06-08'),
    array('x701', 702, 703, 704, 705, 706, '2018-07-07', '2018-07-08'),
);

// Filename for download
$filename = 'example-simple.xlsx';

// Create writer with temporary file
$writer = new XLSXWriter();

// Set some basic document properties
$writer->setAuthor('XLSXWriter');
$writer->setTempDir(sys_get_temp_dir()); // Use system temp directory

// Write header and rows
$writer->writeSheetHeader('Sheet1', $header);
foreach ($rows as $row) {
    $writer->writeSheetRow('Sheet1', $row);
}

// Send headers before any output
header('Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');
header('Content-Disposition: attachment; filename="' . $filename . '"');
header('Cache-Control: max-age=0');

// Write directly to output
$writer->writeToStdOut();
exit;
?>
```

The key difference here is using `writeToStdOut()` instead of writing to a file and then reading it back. This method writes the Excel data directly to the output stream, which should avoid any file corruption issues.

This approach:
1. Bypasses temporary file creation on disk
2. Sends appropriate headers first
3. Directly streams the Excel data to the browser
4. Doesn't rely on readfile() which can sometimes cause issues

If your version of XLSXWriter doesn't have the `writeToStdOut()` method, let me know, and I'll provide an alternative approach.
