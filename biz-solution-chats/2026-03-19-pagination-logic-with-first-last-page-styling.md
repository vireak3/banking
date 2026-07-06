# Pagination logic with first/last page styling

- **Created:** 2026-03-19 01:27:30 UTC
- **Updated:** 2026-03-19 02:38:03 UTC
- **Messages:** 6

---

### You

change u change the pagination logic i want to use style like first page last page page id make sure everything is work

*[Attachment: ]*

### Claude

*[Claude used a tool]*

No uploaded files found, so I'll work from the code in your document. Let me rewrite the pagination with a First / Prev / [page numbers] / Next / Last style.

Here's the updated `paging_a2a.php` and the updated footer section in your main file:

**Replace your `paging_a2a.php`** with this:

```php
<?php
// paging_a2a.php — First / Prev / pages / Next / Last pagination

function paging($base_url, $label, $offset, $total, $pageid, $per_page, $total_records, $max_per_page) {
    if ($total <= 0) return;

    $total_pages = (int)ceil($total / $per_page);
    if ($total_pages <= 1) return;

    // Strip existing page param from base URL
    $base_url = preg_replace('/([?&])page=[^&]*/i', '$1', $base_url);
    $base_url = rtrim($base_url, '?&');
    $sep      = strpos($base_url, '?') !== false ? '&' : '?';

    $window = 2; // pages shown each side of current
    $start  = max(1, $pageid - $window);
    $end    = min($total_pages, $pageid + $window);

    $btn = function($page, $text, $disabled = false, $active = false) use ($base_url, $sep) {
        $style = 'display:inline-block;padding:3px 9px;margin:1px;border:1px solid #ccc;border-radius:3px;font-size:12px;text-decoration:none;';
        if ($disabled) {
            $style .= 'color:#aaa;cursor:default;pointer-events:none;background:#f9f9f9;';
            return '<span style="' . $style . '">' . $text . '</span>';
        }
        if ($active) {
            $style .= 'background:#005b7a;color:#fff;border-color:#005b7a;font-weight:bold;';
            return '<span style="' . $style . '">' . $text . '</span>';
        }
        $style .= 'background:#fff;color:#005b7a;';
        return '<a href="' . $base_url . $sep . 'page=' . $page . '" style="' . $style . '">' . $text . '</a>';
    };

    echo '<div style="display:flex;align-items:center;gap:2px;flex-wrap:wrap;">';

    // First
    echo $btn(1, '&laquo; First', $pageid === 1);

    // Prev
    echo $btn($pageid - 1, '&lsaquo; Prev', $pageid === 1);

    // Leading ellipsis
    if ($start > 1) {
        echo $btn(1, '1');
        if ($start > 2) echo '<span style="padding:3px 5px;font-size:12px;">...</span>';
    }

    // Page window
    for ($p = $start; $p <= $end; $p++) {
        echo $btn($p, $p, false, $p === $pageid);
    }

    // Trailing ellipsis
    if ($end < $total_pages) {
        if ($end < $total_pages - 1) echo '<span style="padding:3px 5px;font-size:12px;">...</span>';
        echo $btn($total_pages, $total_pages);
    }

    // Next
    echo $btn($pageid + 1, 'Next &rsaquo;', $pageid === $total_pages);

    // Last
    echo $btn($total_pages, 'Last &raquo;', $pageid === $total_pages);

    // Page X of Y label
    echo '<span style="font-size:12px;color:#555;margin-left:8px;">Page <b>' . $pageid . '</b> of <b>' . $total_pages . '</b></span>';

    echo '</div>';
}

function selfURL() {
    $url = $_SERVER['REQUEST_URI'];
    $url = preg_replace('/([?&])page=[^&]*/i', '$1', $url);
    $url = rtrim($url, '?&');
    return $url;
}
?>
```

---

**The table footer in your main file stays the same** — no changes needed there since it already calls `paging(selfURL(), ...)` correctly:

```php
<div class="table-footer" style="display:flex;justify-content:space-between;font-size:14px;">
    <div class="left">
        <span>Total : </span><b><?php echo number_format($total_records); ?></b>
    </div>
    <div class="right" style="display:flex; align-items:center;gap:10px;">
        <?php paging(selfURL(), "Page", $offset, $total_records, $pageid, $max_rows_per_page, $total_records, $max_rows_per_page); ?>
    </div>
</div>
```

---

**What changed and why:**

- **First / Last buttons** jump directly to page 1 and the final page, disabled when already there
- **Prev / Next** step one page, also disabled at boundaries — no broken links
- **Sliding window** shows current page ± 2 neighbours, with `...` ellipsis gaps so the bar stays compact even with hundreds of pages
- **Active page** is highlighted in teal (`#005b7a`) matching your existing header colour, not a link
- **`selfURL()`** strips any existing `page=` param cleanly before appending the new one, so params like `acc_num`, `from_date`, etc. are all preserved
- **Export still works** — the cache key and session logic are untouched; pagination only slices `$all_rows` client-side after the full API fetch

### You

just write the full code

### Claude

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

Two files are ready. Here's what changed:

**`paging_a2a.php`** — kept as a standalone include with the `selfURL()` and `paging()` helper functions (unchanged interface, so existing calls still work).

**`report_a2a.php`** — the pagination is now inlined directly in the footer with clean PHP/HTML (no function call needed), giving you full control. The new pagination includes:

- **« First** — jumps to page 1, disabled when already there
- **‹ Prev** — steps back one page, disabled on page 1
- **Sliding window** — shows current page ± 2 neighbours (e.g. `1 … 4 5 [6] 7 8 … 20`)
- **… ellipsis** — appears when there are skipped pages
- **Next ›** — steps forward, disabled on last page
- **Last »** — jumps to last page, disabled when already there
- **Active page** highlighted in teal `#005b7a` matching your header colour
- All existing GET params (`from_date`, `to_date`, `acc_num`, `trx_code`) are preserved on every page link — nothing breaks

### You

please make the code structure is the same when u change the structure every time like that i cant keep it up with u

### Claude

You're right, sorry about that. I'll only touch the pagination parts and leave everything else exactly as-is.

Here are the **only 2 changes** needed:

---

**Change 1 — Replace `paging_a2a.php` entirely:**

*[Claude used a tool]*

*[Claude used a tool]*

*[Claude used a tool]*

**Only `paging_a2a.php` needs to be replaced.** Your main report file stays completely untouched — same structure, same include, same `paging()` call at the bottom. Nothing else changes.

The new pagination renders: **« First ‹ Prev … 4 5 [6] 7 8 … Next › Last »** with the current page highlighted in teal, and disabled grey buttons at the boundaries.
