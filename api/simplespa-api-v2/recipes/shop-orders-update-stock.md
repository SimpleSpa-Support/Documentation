---
description: >-
  When your online shop sells a product, take the same quantity out of SimpleSpa
  stock, matched by SKU.
---

# Shop orders update stock

If you also sell retail products in an online shop (Shopify, WooCommerce, Square Online), this keeps SimpleSpa's stock right. For each shop order, it takes the sold quantities out of SimpleSpa stock, matched by SKU. It can also export SimpleSpa's stock as a CSV to import into the shop.

**Calls:** `GET /products`, `POST /products/{id}/stock`

**Key scopes:** `products:read`, `products:write`

### Set it up

1. Give each retail product in SimpleSpa the same SKU as in your shop.
2. Save the code below as `shop_stock.php` on your server and set your key.
3. Have your shop's order webhook (or a nightly order export) write each order as a small JSON file in this shape, then run the script on it:

```json
{"id": "1001", "lines": [{"sku": "FC-1", "quantity": 2}, {"sku": "SR-9", "quantity": 1}]}
```

```bash
php shop_stock.php order-1001.json
```

```
FC-1: -2, SimpleSpa stock now 3
SR-9: -1, SimpleSpa stock now 4
Order 1001 applied
```

4. To show SimpleSpa's stock in the shop, export it and import the CSV there:

```bash
php shop_stock.php --export > stock.csv
```

### What it takes care of

* **Each order once.** Applied orders are listed in `shop_orders_done.txt`, and each change carries an `Idempotency-Key`, so running the same order twice never removes stock twice.
* **Never below zero.** If SimpleSpa has less than the order sold, that line is not changed and the script shows how many SimpleSpa has. Fix it by hand in SimpleSpa inventory.
* **History.** Each change appears in the product's inventory history as "Online shop order 1001".
* **Unknown SKUs** and products whose stock is not counted are reported and skipped.

```php
<?php
// SimpleSpa API v2 recipe: keep retail stock right when you also sell online
// When your online shop (Shopify, WooCommerce, Square Online...) sells a product, this takes the
// same quantity out of SimpleSpa's stock, matched by SKU. It can also export SimpleSpa's stock
// as a CSV to import into the shop, so both show the same numbers.
//
//   php shop_stock.php order.json      takes the order's items out of SimpleSpa stock
//   php shop_stock.php --export        prints sku,name,stock for every counted product
//
// order.json is one order, in this shape (map your shop's order webhook or export to it):
//   {"id": "1001", "lines": [{"sku": "FC-1", "quantity": 2}, {"sku": "SR-9", "quantity": 1}]}
//
// Each order is applied once: done orders are listed in $doneFile, and each change carries an
// Idempotency-Key, so a retry after a network error never removes stock twice.
// Give every retail product in SimpleSpa the same SKU as in your shop.
//
// Key scopes: products:read, products:write. Limit the key to the IP of the server that runs this.

$apiKey     = 'YOUR_SIMPLESPA_API_V2_KEY';    // sspa_live_...
$locationId = '';                              // only if the key covers more than one location (loc_...)
$doneFile   = __DIR__ . '/shop_orders_done.txt';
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

$q = $locationId !== '' ? array('location_id' => $locationId) : array();
$bySku = array();
foreach (simplespa_all('/products', $q) as $p) {
    if ($p['sku'] !== null && $p['sku'] !== '') $bySku[strtoupper(trim($p['sku']))] = $p;
}
$arg = isset($argv[1]) ? $argv[1] : '';

// ---- Export stock for the shop
if ($arg === '--export') {
    $out = fopen('php://stdout', 'w');
    fputcsv($out, array('sku', 'name', 'stock'), ',', '"', '\\');
    foreach ($bySku as $sku => $p) {
        if (!$p['unlimited']) fputcsv($out, array($p['sku'], $p['name'], $p['stock']), ',', '"', '\\');
    }
    exit(0);
}

// ---- Apply one shop order
if ($arg === '' || !is_readable($arg)) exit("Usage: php shop_stock.php order.json | --export\n");
$order = json_decode(file_get_contents($arg), true);
if (!is_array($order) || !isset($order['id'], $order['lines']) || !is_array($order['lines'])) exit("order.json needs \"id\" and \"lines\"\n");
$orderId = preg_replace('/[^A-Za-z0-9_.:-]/', '', (string)$order['id']);
if ($orderId === '') exit("The order id is empty\n");
$done = is_readable($doneFile) ? file($doneFile, FILE_IGNORE_NEW_LINES) : array();
if (in_array($orderId, $done, true)) { echo "Order $orderId was already applied\n"; exit(0); }

$problems = 0;
foreach ($order['lines'] as $line) {
    $sku = strtoupper(trim(isset($line['sku']) ? (string)$line['sku'] : ''));
    $qty = isset($line['quantity']) ? (int)$line['quantity'] : 0;
    if ($qty <= 0) continue;
    if (!isset($bySku[$sku])) { echo "$sku: no SimpleSpa product with this SKU\n"; $problems++; continue; }
    $p = $bySku[$sku];
    if ($p['unlimited']) { echo "$sku: stock not counted in SimpleSpa, nothing to do\n"; continue; }
    $body = array('quantity' => -$qty, 'vendor_name' => 'Online shop order ' . $orderId);
    if ($locationId !== '') $body['location_id'] = $locationId;
    $idem = 'shop-' . substr(sha1($orderId . '|' . $sku), 0, 40);
    $r = simplespa('POST', '/products/' . $p['id'] . '/stock', array(), $body, $idem, true);
    if (isset($r['_error'])) {
        $left = isset($r['_body']['error']['stock']) ? ' (SimpleSpa has ' . $r['_body']['error']['stock'] . ')' : '';
        echo "$sku: NOT changed: {$r['_message']}$left\n"; $problems++; continue;
    }
    echo "$sku: -$qty, SimpleSpa stock now {$r['stock']}\n";
}
// Mark the order done even with problems, so a rerun never removes stock twice; fix the
// problem lines by hand in SimpleSpa (Inventory).
file_put_contents($doneFile, $orderId . "\n", FILE_APPEND | LOCK_EX);
if ($problems) { echo "Order $orderId: $problems line(s) need a look\n"; exit(2); }
echo "Order $orderId applied\n";
```
