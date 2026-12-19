---
description: >-
  Every morning, add yesterday's sales lines to Google Sheets or a CSV for your
  bookkeeper.
---

# Daily sales export

Every morning, this adds yesterday's sales lines (services, products, gift cards and so on) to a Google Sheet or a CSV file, so your bookkeeper or your own reports always have the latest numbers.

**Endpoint:** `transactions.php`

```json
{
  "start": "2026-12-18",
  "end": "2026-12-18",
  "per_page": 1000,
  "page": 1
}
```

Each line in the `transactions` list has `timestamp`, `receipt_id`, `client`, `description`, `type`, `qty`, `amount`, `discount`, `tax` and `user`.

Start with a sheet whose first row has these headings: `date`, `time`, `receipt`, `client`, `item`, `type`, `qty`, `amount`, `discount`, `tax`, `user`.

{% tabs %}
{% tab title="Zapier" %}
1. **Schedule by Zapier**: Every Day, at 6 am.
2. **Formatter by Zapier**: Date / Time > Add/Subtract Time. Input `{{zap_meta_human_now}}`, expression `-1 day`, to format `YYYY-MM-DD`.
3. **Webhooks by Zapier**: Custom Request.
   * Method `POST`, URL `https://my.simplespa.com/api/v1/transactions.php`
   * Data: `{"start": "<date from step 2>", "end": "<date from step 2>", "per_page": 1000}`
   * Headers: `Authorization` = `Bearer YOUR_SIMPLESPA_API_KEY`, `Content-Type` = `application/json`
4. **Looping by Zapier**: Create Loop From Line Items, using the `transactions` fields.
5. **Google Sheets**: Create Spreadsheet Row, mapping each field to its column.
{% endtab %}

{% tab title="Make.com" %}
1. **Schedule** the scenario every day at 6:00.
2. **HTTP > Make a request**
   * URL `https://my.simplespa.com/api/v1/transactions.php`, method `POST`
   * Headers: `Authorization` = `Bearer YOUR_SIMPLESPA_API_KEY`
   * Body type `Raw`, content type `JSON (application/json)`, request content:

```
{"start": "{{formatDate(addDays(now; -1); "YYYY-MM-DD")}}", "end": "{{formatDate(addDays(now; -1); "YYYY-MM-DD")}}", "per_page": 1000}
```

* Parse response: **Yes**

3. **Iterator** over `data.transactions`.
4. **Google Sheets > Add a Row**, mapping each field to its column.

You can add a **Text aggregator** and an email module after the iterator to send yourself a daily summary as well.
{% endtab %}

{% tab title="PHP" %}
Save this as `daily_sales.php`, set your API key and time zone, and run it every morning with cron, for example `0 6 * * * php /path/to/daily_sales.php`. It appends to `sales.csv` (open it in Excel or Google Sheets) and prints totals by type. Running it twice on the same day adds nothing. Works on PHP 5.6 to 8.x.

```php
<?php
// SimpleSpa recipe: daily sales export
$apiKey    = 'YOUR_SIMPLESPA_API_KEY';    // Admin > Locations > API (read access)
$csvFile   = __DIR__ . '/sales.csv';
$stateFile = __DIR__ . '/sales_last_day.txt';
$apiBase   = 'https://my.simplespa.com/api/v1';
date_default_timezone_set('America/New_York');   // your spa's time zone

$day = date('Y-m-d', strtotime('yesterday'));
if (file_exists($stateFile) && trim(file_get_contents($stateFile)) >= $day) {
    exit("$day is already in $csvFile\n");
}

// 1. Yesterday's sales lines, page by page
$lines = array();
$page  = 1;
do {
    $data = simplespa($apiBase . '/transactions.php', $apiKey, array(
        'start' => $day, 'end' => $day, 'page' => $page, 'per_page' => 1000,
    ));
    $lines = array_merge($lines, $data['transactions']);
    $page++;
} while (count($lines) < $data['total_results'] && !empty($data['transactions']));

// 2. Append them to the CSV
$new = !file_exists($csvFile);
$fh  = fopen($csvFile, 'a');
if ($new) fputcsv($fh, array('date', 'time', 'receipt', 'client', 'item', 'type', 'qty', 'amount', 'discount', 'tax', 'user'), ',', '"', '\\');
$totals = array();
foreach ($lines as $t) {
    fputcsv($fh, array(substr($t['timestamp'], 0, 10), substr($t['timestamp'], 11, 5), $t['receipt_id'], $t['client'],
        $t['description'], $t['type'], $t['qty'], $t['amount'], $t['discount'], $t['tax'], $t['user']), ',', '"', '\\');
    if (!isset($totals[$t['type']])) $totals[$t['type']] = 0;
    $totals[$t['type']] += $t['amount'];
}
fclose($fh);
file_put_contents($stateFile, $day);

// 3. Summary
echo "$day: " . count($lines) . " sales lines added to $csvFile\n";
foreach ($totals as $type => $sum) printf("  %-18s %10.2f\n", $type, $sum);

function simplespa($url, $apiKey, $params) {
    $ch = curl_init($url);
    curl_setopt_array($ch, array(
        CURLOPT_POST           => true,
        CURLOPT_POSTFIELDS     => json_encode($params),
        CURLOPT_HTTPHEADER     => array('Authorization: Bearer ' . $apiKey, 'Content-Type: application/json'),
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT        => 60,
    ));
    $body = curl_exec($ch);
    $code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    $data = json_decode($body, true);
    if ($body === false || $code !== 200 || empty($data['success'])) {
        $msg = isset($data['error']) ? $data['error'] : ($body === false ? curl_error($ch) : 'HTTP ' . $code);
        exit("SimpleSpa API error: $msg\n");
    }
    return $data;
}
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
If more than 1,000 lines can come in on one day, the PHP version pages through them for you. In Zapier or Make.com, raise `per_page` or add a second request with `"page": 2`.
{% endhint %}
