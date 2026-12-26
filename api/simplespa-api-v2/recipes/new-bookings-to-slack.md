---
description: >-
  Post new bookings, cancellations and no-shows to a Slack channel the moment
  they happen, using a webhook.
---

# New bookings to Slack

The moment an appointment is booked, cancelled or changes status, SimpleSpa calls this page (a webhook), and the page posts a short message to your Slack channel:

> :calendar: New booking: **Ann Alpha**, Deep Tissue with Jane, Mon 21 Dec, 10:00 am

The same pattern works for Microsoft Teams, Google Chat or a Google Sheet: change the `post_to_slack()` function.

**Calls:** `POST /webhooks` (once, to set up), then SimpleSpa calls your page

**Key scopes:** `webhooks:manage`, `appointments:read`

### Set it up

1. In Slack, create an **Incoming Webhook** for your channel and paste its URL into the file as `$slackUrl`.
2. Put the file on your website with HTTPS, for example `https://yourspa.com/simplespa-slack.php`.
3. Create a key in **Settings > Apps & API** with the two scopes above and paste it into the file. On your computer, run:

```bash
php webhook_slack.php --setup https://yourspa.com/simplespa-slack.php
```

4. It prints a signing secret **once**. Paste it into the file as `$secret` and upload the file again.
5. Book a test appointment in SimpleSpa. The message appears in Slack within about a minute. You can also send a test event with `POST /webhooks/{id}/test`.

### What it takes care of

* **Only SimpleSpa can post.** Every delivery is checked with the signing secret (`SimpleSpa-Signature`), and deliveries older than 5 minutes are refused, so nobody else can post to your channel through this page.
* **No repeats.** SimpleSpa retries when it does not get an answer in time. The page remembers event ids and posts each event once.
* **Slack down.** If Slack does not answer, the page answers `502`, and SimpleSpa tries again later (after 1 minute, 5 minutes, 30 minutes and so on).
* **Which events.** Change `$notify` to choose. The choices are in [Webhooks](../webhooks.md).

```php
<?php
// SimpleSpa API v2 recipe: post new bookings and cancellations to Slack
// SimpleSpa calls this page (a webhook) the moment an appointment is booked, cancelled or changes
// status, and the page posts a short message to a Slack channel. The same pattern works for
// Microsoft Teams, Google Chat or a Google Sheet (Apps Script web app): change post_to_slack().
//
// Setup, once:
//  1. In Slack, create an Incoming Webhook for your channel and paste its URL below.
//  2. Put this file on your website with HTTPS, e.g. https://yourspa.com/simplespa-slack.php
//  3. Create a SimpleSpa key with scopes webhooks:manage and appointments:read, paste it below,
//     then run on your computer:  php webhook_slack.php --setup https://yourspa.com/simplespa-slack.php
//     It prints a signing secret once. Paste it below as $secret and upload the file again.
//  4. In SimpleSpa, book a test appointment: the message appears in Slack within a minute.
//
// Every request is checked with the signing secret, so nobody else can post to your channel
// through this page. Repeated deliveries of the same event are posted only once.

$apiKey   = 'YOUR_SIMPLESPA_API_V2_KEY';       // only needed for --setup
$secret   = 'whsec_PASTE_THE_SECRET_FROM_SETUP';
$slackUrl = 'https://hooks.slack.com/services/XXX/YYY/ZZZ';
$notify   = array('appointment.created', 'appointment.canceled', 'appointment.status_changed');
date_default_timezone_set('America/New_York');   // your spa's time zone, for the times in messages
$seenDir  = sys_get_temp_dir() . '/simplespa-events';   // remembers events already posted
$apiBase  = getenv('SSPA_API_BASE') ?: 'https://my.simplespa.com/api/v2';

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

// ---- One-time setup from the command line: create the webhook in SimpleSpa
if (PHP_SAPI === 'cli') {
    if (!isset($argv[1], $argv[2]) || $argv[1] !== '--setup') exit("Usage: php webhook_slack.php --setup https://yourspa.com/simplespa-slack.php\n");
    $w = simplespa('POST', '/webhooks', array(), array('url' => $argv[2], 'events' => $notify));
    echo "Webhook created ({$w['id']}). Signing secret, shown only once:\n\n  {$w['secret']}\n\nPaste it into this file as \$secret.\n";
    exit(0);
}

// ---- A delivery from SimpleSpa
$body = file_get_contents('php://input');
$sig  = isset($_SERVER['HTTP_SIMPLESPA_SIGNATURE']) ? $_SERVER['HTTP_SIMPLESPA_SIGNATURE'] : '';
if (!preg_match('/^t=(\d+),v1=([a-f0-9]{64})$/', $sig, $m)
    || abs(time() - (int)$m[1]) > 300                                       // older than 5 minutes: maybe replayed
    || !hash_equals(hash_hmac('sha256', $m[1] . '.' . $body, $secret), $m[2])) {
    http_response_code(401);
    exit('bad signature');
}
$event = json_decode($body, true);
if (!is_array($event) || !isset($event['id'], $event['type']) || !preg_match('/^evt_[A-Za-z0-9]+$/', $event['id'])) {
    http_response_code(400);
    exit('bad event');
}

// Already posted? (SimpleSpa retries if it does not get an answer in time)
if (!is_dir($seenDir)) @mkdir($seenDir, 0700, true);
$seenFile = $seenDir . '/' . $event['id'];
if (file_exists($seenFile)) exit('already done');

$text = slack_text($event, $notify);
if ($text !== null && !post_to_slack($slackUrl, $text)) {
    http_response_code(502);        // SimpleSpa will try again later
    exit('slack failed');
}
@touch($seenFile);
if (mt_rand(1, 50) === 1) {         // forget events older than 3 days
    foreach (glob($seenDir . '/evt_*') as $f) { if (filemtime($f) < time() - 3 * 86400) @unlink($f); }
}
echo 'ok';

function slack_text($event, $notify) {
    if ($event['type'] === 'ping') return 'SimpleSpa is connected to this channel.';
    if (!in_array($event['type'], $notify, true)) return null;
    $a = $event['data']['object'];
    $who  = $a['client'] ? trim($a['client']['first_name'] . ' ' . $a['client']['last_name']) : 'A client';
    $what = $a['service'] ? $a['service']['name'] : 'an appointment';
    $with = $a['staff'] ? ' with ' . $a['staff']['name'] : '';
    $when = date_create($a['start']);
    $when = $when ? $when->format('D j M, g:i a') : $a['start'];
    switch ($event['type']) {
        case 'appointment.created':  return ":calendar: New booking: *$who*, $what$with, $when";
        case 'appointment.canceled': return ":x: Cancelled: *$who*, $what$with, $when";
        default:                     return ":arrows_counterclockwise: $who, $what $when is now *" . str_replace('_', ' ', $a['status']) . '*';
    }
}

function post_to_slack($url, $text) {
    // Slack shows < > & specially, so escape them in names
    $text = str_replace(array('&', '<', '>'), array('&amp;', '&lt;', '&gt;'), $text);
    $ch = curl_init($url);
    curl_setopt_array($ch, array(
        CURLOPT_POST           => true,
        CURLOPT_POSTFIELDS     => json_encode(array('text' => $text)),
        CURLOPT_HTTPHEADER     => array('Content-Type: application/json'),
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT        => 5,
    ));
    curl_exec($ch);
    return curl_getinfo($ch, CURLINFO_HTTP_CODE) === 200;
}
```
