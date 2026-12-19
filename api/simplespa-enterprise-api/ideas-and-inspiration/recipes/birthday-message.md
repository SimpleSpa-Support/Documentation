---
description: >-
  Every morning, find clients whose birthday is today and send them a short
  message with an offer.
---

# Birthday message

Every morning, this finds clients whose birthday is today and sends each of them a birthday email. A client only matches on their birthday, so running it once a day never sends twice.

**Endpoint:** `clients.php`

```json
{
  "birthday_month": 12,
  "birthday_day": 19,
  "per_page": 1000
}
```

{% hint style="warning" %}
The names must be exactly `birthday_month` and `birthday_day`. A misspelled filter is ignored, and the request returns all your clients.
{% endhint %}

{% tabs %}
{% tab title="Zapier" %}
1. **Schedule by Zapier**: Every Day, at 9 am.
2. **Formatter by Zapier**: Date / Time > Format. Input `{{zap_meta_human_now}}`, to format `M` (the month number). Add a second Formatter step with to format `D` (the day).
3. **Webhooks by Zapier**: Custom Request.
   * Method `POST`, URL `https://my.simplespa.com/api/v1/clients.php`
   * Data: `{"birthday_month": <month from step 2>, "birthday_day": <day from step 2>, "per_page": 1000}`
   * Headers: `Authorization` = `Bearer YOUR_SIMPLESPA_API_KEY`, `Content-Type` = `application/json`
4. **Looping by Zapier**: Create Loop From Line Items, using the `clients` fields.
5. **Filter by Zapier**: continue only if `email` exists.
6. **Gmail** (or **Email by Zapier**, Mailchimp, Twilio for SMS): send the message, using `firstname` in the greeting.

Check your Zapier time zone under Settings so the date is your spa's date.
{% endtab %}

{% tab title="Make.com" %}
1. **Schedule** the scenario every day at 9:00.
2. **HTTP > Make a request**
   * URL `https://my.simplespa.com/api/v1/clients.php`, method `POST`
   * Headers: `Authorization` = `Bearer YOUR_SIMPLESPA_API_KEY`
   * Body type `Raw`, content type `JSON (application/json)`, request content:

```
{"birthday_month": {{formatDate(now; "M")}}, "birthday_day": {{formatDate(now; "D")}}, "per_page": 1000}
```

* Parse response: **Yes**

3. **Iterator** over `data.clients`.
4. A **filter**: `email` exists.
5. **Gmail > Send an email** (or Mailchimp, Twilio, WhatsApp), using `firstname` in the greeting.
{% endtab %}

{% tab title="PHP" %}
Save this as `birthday.php`, set your API key, spa name, offer and time zone, and run it every morning with cron, for example `0 9 * * * php /path/to/birthday.php`. Clients born on 29 February get their message on 28 February in other years. The `send_message()` function only prints, so you can test safely; replace it with your email provider (Postmark, SendGrid, Mailgun, SMTP). Works on PHP 5.6 to 8.x.

```php
<?php
// SimpleSpa recipe: birthday message
$apiKey  = 'YOUR_SIMPLESPA_API_KEY';      // Admin > Locations > API (read access)
$spaName = 'Your Spa';
$offer   = 'Enjoy 15% off any treatment this month, just mention this message when you book.';
$apiBase = 'https://my.simplespa.com/api/v1';
date_default_timezone_set('America/New_York');   // your spa's time zone

// 1. Today's birthdays. Leap-day birthdays are included on 28 February in non-leap years.
$month = (int)date('n');
$days  = array((int)date('j'));
if ($month === 2 && $days[0] === 28 && !date('L')) $days[] = 29;

$clients = array();
foreach ($days as $day) {
    $data = simplespa($apiBase . '/clients.php', $apiKey, array(
        'birthday_month' => $month,
        'birthday_day'   => $day,
        'per_page'       => 1000,
    ));
    $clients = array_merge($clients, $data['clients']);
}

// 2. Send one message per client
foreach ($clients as $c) {
    if (empty($c['email'])) continue;
    $name    = $c['firstname'] !== '' ? $c['firstname'] : 'there';
    $subject = "Happy birthday from $spaName!";
    $text    = "Hi $name,\n\nHappy birthday from all of us at $spaName! $offer\n\nSee you soon,\n$spaName";
    send_message($c['email'], $subject, $text);
}
echo count($clients) . " birthday client(s) today\n";

// Replace this with your email provider. It only prints for now.
function send_message($to, $subject, $text) {
    echo "To: $to\nSubject: $subject\n$text\n\n";
}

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
