---
description: Example integration flow for using OpenAI with the SimpleSpa API
icon: code
---

# OpenAI

Here is an easy integration flow to start using OpenAI with the SimpleSpa API: write a personal birthday message for every client whose birthday is today.

> ⚠️ Run this on your server (for example as a daily cron job), never in a web page or browser app. Your SimpleSpa API key and your OpenAI key must stay secret.

## Flow

```
SimpleSpa API (/clients.php, birthday_month + birthday_day = today)
        ↓
For Each Client:
    → Create custom prompt (first name)
    → Send to OpenAI
    → Receive Birthday Message
    → (Optional) Send email via Mailchimp/Gmail
```

## PHP

Save this as a PHP file on your web server and run it once a day:

```php
<?php
// Configuration
$simpleSpaApiUrl = 'https://my.simplespa.com/api/v1/clients.php';
$simpleSpaApiKey = 'YOUR_SIMPLESPA_API_KEY_HERE';

$openaiApiKey = 'YOUR_OPENAI_API_KEY_HERE';
$openaiModel  = 'YOUR_OPENAI_MODEL';   // any current chat model from platform.openai.com/docs/models
$todayMonth = date('n'); // 1-12
$todayDay   = date('j'); // 1-31

// 1. Fetch clients with birthday today
$clients = fetchClientsWithBirthdayToday($simpleSpaApiUrl, $simpleSpaApiKey, $todayMonth, $todayDay);

if (empty($clients)) {
    echo "No clients found with birthday today.\n";
    exit;
}

foreach ($clients as $client) {
    $firstname = $client['firstname'];
    $email = $client['email'];

    // 2. Generate a birthday message with OpenAI
    $message = generateBirthdayMessage($firstname, $openaiApiKey, $openaiModel);

    // Output
    echo "Birthday message for {$firstname} ({$email}):\n";
    echo $message . "\n\n";
}

// Functions

function fetchClientsWithBirthdayToday($apiUrl, $apiKey, $month, $day) {
    // The filter names are birthday_month and birthday_day.
    // A misspelled filter is ignored and would return ALL clients.
    $postData = json_encode([
        'birthday_month' => (int)$month,
        'birthday_day'   => (int)$day,
        'page'           => 1,
        'per_page'       => 100
    ]);

    $ch = curl_init($apiUrl);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_HTTPHEADER, [
        'Authorization: Bearer ' . $apiKey,
        'Content-Type: application/json'
    ]);
    curl_setopt($ch, CURLOPT_POSTFIELDS, $postData);
    curl_setopt($ch, CURLOPT_POST, true);

    $response = curl_exec($ch);
    if ($response === false) {
        echo 'SimpleSpa API error: ' . curl_error($ch) . "\n";
        return [];
    }

    $data = json_decode($response, true);
    if (isset($data['clients']) && is_array($data['clients'])) {
        return $data['clients'];
    }
    return [];
}

function generateBirthdayMessage($clientName, $openaiKey, $model) {
    $prompt = "Write a short, warm, friendly birthday message for a client named {$clientName}.";

    $payload = json_encode([
        'model' => $model,
        'messages' => [
            ['role' => 'system', 'content' => 'You are a creative assistant for a beauty spa.'],
            ['role' => 'user', 'content' => $prompt]
        ]
    ]);

    $ch = curl_init('https://api.openai.com/v1/chat/completions');
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_HTTPHEADER, [
        'Authorization: Bearer ' . $openaiKey,
        'Content-Type: application/json'
    ]);
    curl_setopt($ch, CURLOPT_POSTFIELDS, $payload);
    curl_setopt($ch, CURLOPT_POST, true);

    $response = curl_exec($ch);
    if ($response === false) {
        echo 'OpenAI API error: ' . curl_error($ch) . "\n";
        return 'Happy Birthday!';
    }

    $data = json_decode($response, true);
    if (isset($data['choices'][0]['message']['content'])) {
        return trim($data['choices'][0]['message']['content']);
    }
    return 'Happy Birthday!';
}
```

## What This Script Does

| Step | Action                                                       |
| ---- | ------------------------------------------------------------ |
| 1    | Calls the SimpleSpa API to get today’s birthday clients      |
| 2    | For each client, calls OpenAI and generates a unique message |
| 3    | Prints the messages (connect your email tool to send them)   |

## Building a web app?

If you want a dashboard (React, Vue, etc.), have the browser call **your own server**, and let your server call SimpleSpa and OpenAI with the keys. Never put either key in browser code.
