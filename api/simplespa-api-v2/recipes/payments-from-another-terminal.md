---
description: >-
  Record payments taken on Square, Clover, a bank terminal or in cash, so
  appointments show as paid and your reports add up.
---

# Payments from another terminal

If you take payments outside SimpleSpa (Square, Clover, a bank terminal, cash), this records them on the right appointments. SimpleSpa then shows the appointment as paid, adds the sale and the staff commission to your reports, and keeps your reference so you can match it later.

SimpleSpa never sees card numbers: only the amount and your terminal's payment id.

**Calls:** `GET /appointments`, `GET /appointments/{id}/payments`, `POST /appointments/{id}/payments`

**Key scopes:** `appointments:read`, `payments:write`

### How to use it

1. See what is still due today:

```bash
php record_payments.php --unpaid
php record_payments.php --unpaid 2026-12-21
```

```
apt_Q3nXc8LpV2sKd7Rt  10:00  Ann Alpha              Deep Tissue          due 120.00
Still due on 2026-12-21: 120.00
```

2. Put the payments in a CSV file, one per row. Export it from your terminal's reports, or type it in a spreadsheet. `tip`, `method` and `note` may be empty. `method` is `cash`, `card`, `check` or `other`.

```csv
appointment_id,amount,tip,method,reference,note
apt_Q3nXc8LpV2sKd7Rt,120.00,15.00,card,SQ-8841,Square terminal
```

3. Record them:

```bash
php record_payments.php payments.csv
```

```
Line 2: apt_Q3nXc8LpV2sKd7Rt 120.00 recorded, paid in full
Recorded 1, already there 0, problems 0
```

### Safe to run again

The `reference` (your terminal's payment id) is required. Before recording a row, the script checks the appointment's payments for the same reference and skips it if it is there. Each payment also carries an `Idempotency-Key`, so a retry after a network error never records twice. Running the same file twice records nothing new.

A row that would pay more than is still due is refused and the amount due is shown. Send a tip in the `tip` column, not in the amount.

{% hint style="info" %}
To record a deposit when you book through the API, send `deposit` with the booking instead. See [Booking appointments](../booking-appointments.md).
{% endhint %}

```php
<?php
// SimpleSpa API v2 recipe: record payments taken on another terminal (Square, Clover, a bank
// terminal, cash...) so SimpleSpa shows the appointment as paid and your reports add up.
//
//   php record_payments.php --unpaid [2026-12-21]   lists that day's appointments with what is still due
//   php record_payments.php payments.csv            records the payments in the file
//
// payments.csv has a header row and these columns (tip, method and note may be empty):
//   appointment_id,amount,tip,method,reference,note
//   apt_Q3nXc8LpV2sKd7Rt,120.00,15.00,card,SQ-8841,Square terminal
//
// "reference" is the payment id from your terminal. It is required: it is how the script knows a
// payment was already recorded, so running the same file twice never records anything twice.
// SimpleSpa never sees card numbers: only the amount and your reference.
//
// Key scopes: appointments:read, payments:write. Limit the key to the IP of the computer that runs this.

$apiKey     = 'YOUR_SIMPLESPA_API_V2_KEY';    // sspa_live_...
$locationId = '';                              // only if the key covers more than one location (loc_...)
date_default_timezone_set('America/New_York');   // your spa's time zone
$apiBase    = getenv('SSPA_API_BASE') ?: 'https://my.simplespa.com/api/v2';

// ---- SimpleSpa API v2 helper (same in every recipe) ----
// Calls the API and returns the decoded answer. Stops with a clear message on an error,
// unless $softFail is true, in which case it returns array('_error' => ..., '_status' => ...).
function simplespa($method, $path, $query = array(), $body = null, $idempotencyKey = null, $softFail = false) {
    global $apiKey, $apiBase;
    $url = $apiBase . $path . ($query ? '?' . http_build_query($query) : '');
    $headers = array('Authorization: Bearer ' . $apiKey, 'Accept: application/json');
    if ($body !== null) $headers[] = 'Content-Type: application/json';
    if ($idempotencyKey !== null) $headers[] = 'Idempotency-Key: ' . $idempotencyKey;
    $ch = curl_init($url);
    curl_setopt_array($ch, array(
        CURLOPT_CUSTOMREQUEST  => $method,
        CURLOPT_HTTPHEADER     => $headers,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_CONNECTTIMEOUT => 10,
        CURLOPT_TIMEOUT        => 30,
    ));
    if ($body !== null) curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($body));
    $raw    = curl_exec($ch);
    $status = (int)curl_getinfo($ch, CURLINFO_HTTP_CODE);
    $data   = json_decode((string)$raw, true);
    if ($raw === false || $status >= 400 || !is_array($data)) {
        $code = isset($data['error']['code']) ? $data['error']['code'] : ($raw === false ? 'network_error' : 'http_' . $status);
        $msg  = isset($data['error']['message']) ? $data['error']['message'] : ($raw === false ? curl_error($ch) : 'Unexpected answer');
        if ($softFail) return array('_error' => $code, '_message' => $msg, '_status' => $status, '_body' => $data);
        $rid = isset($data['request_id']) ? " (request_id {$data['request_id']})" : '';
        $line = "SimpleSpa API error $status $code: $msg$rid";
        if (defined('STDERR')) { fwrite(STDERR, $line . "\n"); } else { error_log($line); }
        exit(1);
    }
    return $data;
}

// Returns every item of a list, following next_cursor.
function simplespa_all($path, $query = array()) {
    $items = array();
    $query['limit'] = 200;
    do {
        $page  = simplespa('GET', $path, $query);
        $items = array_merge($items, $page['data']);
        $query['cursor'] = $page['next_cursor'];
    } while (!empty($page['has_more']));
    return $items;
}

$arg = isset($argv[1]) ? $argv[1] : '';

// ---- List the day's appointments with what is still due
if ($arg === '--unpaid') {
    $day = isset($argv[2]) ? $argv[2] : date('Y-m-d');
    if (!preg_match('/^\d{4}-\d{2}-\d{2}$/', $day)) exit("Use a date like 2026-12-21\n");
    $q = array('start_from' => $day . 'T00:00:00', 'start_to' => $day . 'T23:59:59');
    if ($locationId !== '') $q['location_id'] = $locationId;
    $total = 0;
    foreach (simplespa_all('/appointments', $q) as $a) {
        if ($a['status'] === 'canceled' || $a['status'] === 'no_show') continue;
        $s = simplespa('GET', '/appointments/' . $a['id'] . '/payments');
        if ($s['balance_due']['cents'] <= 0) continue;
        $total += $s['balance_due']['cents'];
        printf("%s  %s  %-22s %-20s due %s\n", $a['id'], substr($a['start'], 11, 5),
            $a['client'] ? trim($a['client']['first_name'] . ' ' . $a['client']['last_name']) : '-',
            $a['service'] ? $a['service']['name'] : '-', $s['balance_due']['amount']);
    }
    printf("Still due on %s: %.2f\n", $day, $total / 100);
    exit(0);
}

// ---- Record the payments in a CSV file
if ($arg === '' || !is_readable($arg)) exit("Usage: php record_payments.php --unpaid [date] | payments.csv\n");
$f = fopen($arg, 'r');
$header = fgetcsv($f, 0, ',', '"', '\\');
$header = array_map('trim', $header);
$need = array('appointment_id', 'amount', 'tip', 'method', 'reference', 'note');
if (array_diff(array('appointment_id', 'amount', 'reference'), $header)) exit("The first row must be: " . implode(',', $need) . "\n");

$line = 1; $done = 0; $skipped = 0; $failed = 0;
while (($row = fgetcsv($f, 0, ',', '"', '\\')) !== false) {
    $line++;
    if (count($row) === 1 && trim($row[0]) === '') continue;
    $r = array();
    foreach ($header as $i => $name) $r[$name] = isset($row[$i]) ? trim($row[$i]) : '';
    $apt = $r['appointment_id']; $ref = $r['reference'];
    if ($ref === '') { echo "Line $line: no reference, skipped\n"; $failed++; continue; }

    // Already recorded? (same reference on this appointment)
    $s = simplespa('GET', '/appointments/' . rawurlencode($apt) . '/payments', array(), null, null, true);
    if (isset($s['_error'])) { echo "Line $line: $apt: {$s['_message']}\n"; $failed++; continue; }
    $seen = false;
    foreach ($s['payments'] as $p) { if ($p['reference'] === $ref && !$p['refunded']) $seen = true; }
    if ($seen) { echo "Line $line: $apt $ref already recorded\n"; $skipped++; continue; }

    $body = array('amount' => $r['amount'], 'reference' => $ref);
    if (isset($r['tip']) && $r['tip'] !== '') $body['tip'] = $r['tip'];
    if (isset($r['method']) && $r['method'] !== '') $body['method'] = strtolower($r['method']);
    if (isset($r['note']) && $r['note'] !== '') $body['note'] = $r['note'];
    // Same payment = same Idempotency-Key, so a retry after a network error is safe too.
    $idem = 'pay-' . substr(sha1($apt . '|' . $ref . '|' . $r['amount']), 0, 40);
    $p = simplespa('POST', '/appointments/' . rawurlencode($apt) . '/payments', array(), $body, $idem, true);
    if (isset($p['_error'])) {
        $extra = isset($p['_body']['error']['balance_due']['amount']) ? ' (still due ' . $p['_body']['error']['balance_due']['amount'] . ')' : '';
        echo "Line $line: $apt NOT recorded: {$p['_message']}$extra\n"; $failed++; continue;
    }
    echo "Line $line: $apt {$p['amount']['amount']} recorded" . ($p['paid_in_full'] ? ', paid in full' : ', still due ' . $p['balance_due']['amount']) . "\n";
    $done++;
}
echo "Recorded $done, already there $skipped, problems $failed\n";
exit($failed ? 2 : 0);
```
