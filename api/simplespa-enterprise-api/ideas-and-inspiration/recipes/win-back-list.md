---
description: >-
  Every week, find clients who haven't visited in 90 days and have nothing
  booked, and send them to your email tool.
---

# Win-back list

Every week, this finds clients whose last visit was more than 90 days ago and who have no future appointment, then adds them to Mailchimp or Klaviyo (or a CSV) so a "We miss you" campaign can go out.

**Endpoint:** `clients.php`

```json
{
  "last_visit_before": "2026-09-20",
  "no_future_visits": true,
  "per_page": 500,
  "page": 1
}
```

Each client in the `clients` list has `client_id`, `firstname`, `lastname`, `email`, `mobile` and `last_visit`. `total_results` tells you how many there are in all.

{% tabs %}
{% tab title="Zapier" %}
1. **Schedule by Zapier**: Every Week, on the day you want.
2. **Formatter by Zapier**: Date / Time > Add/Subtract Time. Input `{{zap_meta_human_now}}`, expression `-90 days`, to format `YYYY-MM-DD`.
3. **Webhooks by Zapier**: Custom Request.
   * Method `POST`, URL `https://my.simplespa.com/api/v1/clients.php`
   * Data: `{"last_visit_before": "<date from step 2>", "no_future_visits": true, "per_page": 500}`
   * Headers: `Authorization` = `Bearer YOUR_SIMPLESPA_API_KEY`, `Content-Type` = `application/json`
4. **Looping by Zapier**: Create Loop From Line Items, using the `clients` fields from step 3.
5. **Filter by Zapier**: continue only if `email` exists.
6. **Mailchimp**: Add/Update Subscriber, with the tag `win-back` (or **Klaviyo**: Add Profile to List).

In Mailchimp or Klaviyo, start your "We miss you" email when the `win-back` tag is added. Both tools skip people who are already on the list, so a client is not emailed twice.
{% endtab %}

{% tab title="Make.com" %}
1. **Schedule** the scenario to run every week.
2. **HTTP > Make a request**
   * URL `https://my.simplespa.com/api/v1/clients.php`, method `POST`
   * Headers: `Authorization` = `Bearer YOUR_SIMPLESPA_API_KEY`
   * Body type `Raw`, content type `JSON (application/json)`, request content:

```
{"last_visit_before": "{{formatDate(addDays(now; -90); "YYYY-MM-DD")}}", "no_future_visits": true, "per_page": 500}
```

* Parse response: **Yes**

3. **Iterator** over `data.clients`.
4. A **filter** after the iterator: `email` exists.
5. **Mailchimp > Add/Update a Subscriber** with the tag `win-back` (or **Klaviyo > Add Profile to List**).

Set your time zone in your Make.com profile so `now` is your spa's date.
{% endtab %}

{% tab title="PHP" %}
Save this as `winback.php` on your server, set your API key and time zone, and run it once a week with cron, for example `0 7 * * 1 php /path/to/winback.php`. It writes `winback_YYYY-MM-DD.csv` you can import into any email or SMS tool, and remembers who was on a list so nobody is added again for 90 days. Works on PHP 5.6 to 8.x.

```php
<?php
// SimpleSpa recipe: win-back list
$apiKey   = 'YOUR_SIMPLESPA_API_KEY';     // Admin > Locations > API (read access)
$days     = 90;                            // "haven't visited in N days"
$skipDays = 90;                            // don't put the same client on a list again within N days
date_default_timezone_set('America/New_York');   // your spa's time zone
$stateFile = __DIR__ . '/winback_sent.json';
$csvFile   = __DIR__ . '/winback_' . date('Y-m-d') . '.csv';
$apiBase   = 'https://my.simplespa.com/api/v1';

// 1. Ask SimpleSpa for lapsed clients, page by page
$cutoff  = date('Y-m-d', strtotime("-{$days} days"));
$clients = array();
$page    = 1;
do {
    $data = simplespa($apiBase . '/clients.php', $apiKey, array(
        'last_visit_before' => $cutoff,
        'no_future_visits'  => true,
        'page'              => $page,
        'per_page'          => 500,
    ));
    $clients = array_merge($clients, $data['clients']);
    $page++;
} while (count($clients) < $data['total_results'] && !empty($data['clients']));

// 2. Skip clients without an email, and clients already contacted recently
$sent  = file_exists($stateFile) ? json_decode(file_get_contents($stateFile), true) : array();
$since = date('Y-m-d', strtotime("-{$skipDays} days"));
$rows  = array();
foreach ($clients as $c) {
    $id = $c['client_id'];
    if (empty($c['email'])) continue;
    if (isset($sent[$id]) && $sent[$id] >= $since) continue;
    $rows[] = array($c['firstname'], $c['lastname'], $c['email'], $c['mobile'], substr($c['last_visit'], 0, 10));
    $sent[$id] = date('Y-m-d');
}

// 3. Add them to today's CSV and remember who is on it
$new = !file_exists($csvFile);
$fh  = fopen($csvFile, 'a');
if ($new) fputcsv($fh, array('first_name', 'last_name', 'email', 'mobile', 'last_visit'), ',', '"', '\\');
foreach ($rows as $r) fputcsv($fh, $r, ',', '"', '\\');
fclose($fh);
file_put_contents($stateFile, json_encode($sent));

echo count($clients) . " lapsed clients found, " . count($rows) . " new on this list: $csvFile\n";

// Calls the SimpleSpa API and stops with a clear message on any error.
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
Only email clients who agreed to hear from you. Your email tool's unsubscribe settings still apply.
{% endhint %}
