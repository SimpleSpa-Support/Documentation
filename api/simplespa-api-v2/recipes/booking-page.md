---
description: >-
  A small booking page for your own website: visitors pick a service and a day,
  see the open times, and book.
---

# Booking page for your website

This page lets visitors book from your own website, in your own design. The visitor picks a service and a day, sees the open times, enters their name and mobile, and books. SimpleSpa sends the usual confirmation.

The API key stays on your web server. The visitor's browser only talks to this page, never to SimpleSpa.

**Calls:** `GET /services`, `GET /availability`, `POST /appointments`

**Key scopes:** `services:read`, `availability:read`, `appointments:write`

### Set it up

1. Create the key in **Settings > Apps & API** with only the three scopes above, limited to your web server's IP address.
2. Save the code below as `book.php` on your website (any host with PHP 5.6 or newer and curl).
3. Set your key, spa name and time zone at the top. If the key covers more than one location, set `$locationId` (from `GET /locations`).
4. Open `https://yourspa.com/book.php` and make a test booking.

### What it takes care of

* **No double bookings.** Each form carries a random token that is sent as the `Idempotency-Key`, so pressing Book twice books once.
* **Taken times.** If someone else books the time first, the visitor is asked to pick another time.
* **Deposits.** Locations that need a card or deposit when booking online answer `409 payment_required`. The page asks the visitor to call. To take the deposit yourself, see [Booking appointments](../booking-appointments.md).
* **Robots.** A hidden field that only robots fill in stops most spam bookings.
* **Safe output.** Everything shown on the page is escaped.

{% hint style="info" %}
The times from `GET /availability` include the location's offset, for example `2026-12-28T10:00:00-05:00`. You can send them back to `POST /appointments` exactly as they are.
{% endhint %}

```php
<?php
// SimpleSpa API v2 recipe: book from your own website
// A small booking page for your own website. The visitor picks a service and a day, sees the
// open times, and books. The API key stays on your server: the visitor's browser only ever
// talks to this page, never to SimpleSpa (API v2 refuses calls from browsers anyway).
//
// Put this file on your website (any host with PHP 5.6 or newer and curl), for example as
// https://yourspa.com/book.php. Create the key in SimpleSpa: Settings > Apps & API > Create key, with
// only these scopes: services:read, availability:read, appointments:write. Limit it to your
// web server's IP address. Keep this file out of public code repositories.

$apiKey     = 'YOUR_SIMPLESPA_API_V2_KEY';    // sspa_live_...
$locationId = '';                              // only if the key covers more than one location (loc_...)
$spaName    = 'Your Spa';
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

function h($s) { return htmlspecialchars((string)$s, ENT_QUOTES, 'UTF-8'); }
function loc($params) { global $locationId; if ($locationId !== '') $params['location_id'] = $locationId; return $params; }
function show_time($iso) { $d = new DateTime($iso); return $d->format('g:i a'); }

$message = '';
$booked  = null;

// 3. The visitor sent the booking form
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $token = isset($_POST['token']) ? $_POST['token'] : '';
    if (!empty($_POST['website'])) exit;   // hidden field that only robots fill in
    if (!preg_match('/^[a-f0-9]{32}$/', $token)) { $message = 'Please start again.'; }
    else {
        $body = loc(array(
            'service_id' => (string)$_POST['service'],
            'start'      => (string)$_POST['start'],
            'client'     => array(
                'first_name' => trim((string)$_POST['first_name']),
                'last_name'  => trim((string)$_POST['last_name']),
                'mobile'     => trim((string)$_POST['mobile']),
                'email'      => trim((string)$_POST['email']),
            ),
        ));
        if (!empty($_POST['staff'])) $body['staff_id'] = (string)$_POST['staff'];
        if ($body['client']['email'] === '') unset($body['client']['email']);
        if ($body['client']['last_name'] === '') unset($body['client']['last_name']);
        // The token is the Idempotency-Key: pressing Book twice, or a retry, never books twice.
        $r = simplespa('POST', '/appointments', array(), $body, 'web-' . $token, true);
        if (!isset($r['_error'])) {
            $booked = $r;
        } elseif ($r['_error'] === 'slot_unavailable') {
            $message = 'Sorry, that time was just taken. Please pick another time.';
        } elseif ($r['_error'] === 'payment_required') {
            $message = 'This service needs a deposit. Please call us to book.';
        } elseif ($r['_status'] === 409) {
            $message = 'Sorry, this cannot be booked online. Please call us.';
        } elseif ($r['_status'] === 400) {
            $message = 'Please check your details: ' . $r['_message'];
        } else {
            $message = 'Sorry, we could not book right now. Please call us.';
            error_log('Booking failed: ' . $r['_error'] . ' ' . $r['_message']);
        }
        $_GET['service'] = $_POST['service'];
        $_GET['date']    = substr((string)$_POST['start'], 0, 10);
    }
}

$services = simplespa('GET', '/services', loc(array('limit' => 200)));
$services = $services['data'];
$service  = isset($_GET['service']) ? (string)$_GET['service'] : '';
$date     = isset($_GET['date']) && preg_match('/^\d{4}-\d{2}-\d{2}$/', $_GET['date']) ? $_GET['date'] : date('Y-m-d');
$slots    = null;
if ($service !== '' && !$booked) {
    $a = simplespa('GET', '/availability', loc(array('service_id' => $service, 'date' => $date)), null, null, true);
    if (isset($a['_error'])) { $message = $message ? $message : 'Please pick a service and a day.'; }
    else { $slots = $a['slots']; }
}
?><!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Book at <?= h($spaName) ?></title>
<style>
 body{font-family:system-ui,sans-serif;max-width:560px;margin:2em auto;padding:0 1em;color:#222}
 label{display:block;margin:.6em 0 .2em} input,select{width:100%;padding:.5em;font-size:1em;box-sizing:border-box}
 .slots{display:flex;flex-wrap:wrap;gap:.4em} .slots label{display:inline-block;margin:0;border:1px solid #bbb;border-radius:6px;padding:.4em .7em;cursor:pointer}
 .slots input{width:auto} button{margin-top:1em;padding:.7em 1.4em;font-size:1em} .msg{background:#fff3cd;padding:.7em;border-radius:6px}
 .hp{position:absolute;left:-9999px}
</style></head><body>
<h1>Book at <?= h($spaName) ?></h1>
<?php if ($message): ?><p class="msg"><?= h($message) ?></p><?php endif; ?>

<?php if ($booked): ?>
  <p><strong>You're booked!</strong> <?= h($booked['service']['name']) ?> on
  <?= h((new DateTime($booked['start']))->format('l j F')) ?> at <?= h(show_time($booked['start'])) ?><?= $booked['staff'] ? ' with ' . h($booked['staff']['name']) : '' ?>.</p>
  <p>We've sent you a confirmation. See you soon!</p>

<?php else: ?>
  <!-- 1. Pick a service and a day -->
  <form method="get">
    <label>Service</label>
    <select name="service" required>
      <option value="">Choose…</option>
      <?php foreach ($services as $s): ?>
        <option value="<?= h($s['id']) ?>"<?= $s['id'] === $service ? ' selected' : '' ?>><?= h($s['name']) ?> (<?= (int)$s['duration_minutes'] ?> min, <?= h($s['price']['amount']) ?>)</option>
      <?php endforeach; ?>
    </select>
    <label>Day</label>
    <input type="date" name="date" value="<?= h($date) ?>" min="<?= date('Y-m-d') ?>" required>
    <button>Show times</button>
  </form>

  <?php if (is_array($slots)): ?>
    <!-- 2. Pick a time and enter your details -->
    <?php if (!$slots): ?><p>No open times that day. Please try another day.</p>
    <?php else: ?>
    <form method="post">
      <h2>Open times</h2>
      <div class="slots">
        <?php foreach ($slots as $i => $slot): ?>
          <label><input type="radio" name="start" value="<?= h($slot['start']) ?>" required<?= $i ? '' : ' checked' ?>> <?= h(show_time($slot['start'])) ?></label>
        <?php endforeach; ?>
      </div>
      <label>First name</label><input name="first_name" maxlength="50" required>
      <label>Last name</label><input name="last_name" maxlength="50">
      <label>Mobile</label><input name="mobile" type="tel" maxlength="30" required>
      <label>Email</label><input name="email" type="email" maxlength="100">
      <input class="hp" name="website" tabindex="-1" autocomplete="off">
      <input type="hidden" name="service" value="<?= h($service) ?>">
      <input type="hidden" name="token" value="<?= bin2hex(openssl_random_pseudo_bytes(16)) ?>">
      <button>Book</button>
    </form>
    <?php endif; ?>
  <?php endif; ?>
<?php endif; ?>
</body></html>
```
