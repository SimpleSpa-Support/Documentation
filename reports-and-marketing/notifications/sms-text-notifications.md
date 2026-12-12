---
description: >-
  Customizable SMS/text notifications for clients and staff, supported tags,
  replies, Sender ID and dedicated numbers.
icon: comment-sms
---

# SMS/Text Notifications

This page explains the SMS/text notifications SimpleSpa sends to your clients and staff, and how to customize them.

SimpleSpa offers the most comprehensive SMS notifications in the industry, and you can customize each text message to meet your needs. By default, automated SMS/text reminders are sent 24h before a scheduled appointment.

## Accessing SMS/Text Notifications

Go to **Settings → SMS & Notifications**. The top of the page shows your available SMS credits and how many messages were sent today and this month. Credits reset on the 1st of every month.

<figure><img src="https://my.simplespa.com/img/docs/sms-credits.webp" alt="Your SMS credits and usage"><figcaption><p>Your SMS credits and usage</p></figcaption></figure>

Below that, each message has an **Enable** checkbox and its own template. As you type, the counters show the message length and how many characters remain; each notification is sent as one SMS segment (160 GSM or 70 Unicode characters), and tags can expand to use more characters. Press **Preview message** to see it with sample details, or **Reset** to go back to the original wording. Tick **apply above templates to all locations** to copy your templates to every location, then press **Save**.

If an appointment is scheduled less than 24h in advance, you can either:

1. Change the appointment status to confirmed (from the appointment prompt), so the confirmation goes out to the client.
2. If the client has an email on file, click the envelope (**Send Email**) button in the appointment to send an email with the appointment details.

## Client SMS/Text Appointment Reminder

Your clients receive an automated SMS reminder a day before their appointment.

* To let clients confirm or cancel their appointment, use the `[CONFIRM]` tag.
* To accept confirmations only, use the `[CNFRM]` tag.

<figure><img src="https://my.simplespa.com/img/docs/sms-reminder.webp" alt="The Client SMS Reminder template, sent 24h before the appointment"><figcaption><p>The Client SMS Reminder template, sent 24h before the appointment</p></figcaption></figure>

## Client SMS/Text Appointment Confirmation

When you set your client's appointment as confirmed, your client receives an appointment notification. You can set this manually:

* by changing the appointment status when a client has confirmed, or
* when booking within SimpleSpa, by toggling the appointment as confirmed at the end of the booking process in the appointment wizard.

<figure><img src="https://my.simplespa.com/img/docs/sms-confirmation.webp" alt="The Client SMS Confirmation template, sent when the appointment is set to confirmed"><figcaption><p>The Client SMS Confirmation template, sent when the appointment is set to confirmed</p></figcaption></figure>

## Client Thank You SMS/Text

After an appointment is paid in the POS, your clients receive an automated SMS with a thank you message. Sales that contain only gift cards don't send a thank-you text. The client needs a valid mobile number on their profile. You can also include the receipt using the `[RECEIPT]` tag.

<figure><img src="https://my.simplespa.com/img/docs/sms-thankyou.webp" alt="The Client SMS Thank You template, sent after the appointment is paid"><figcaption><p>The Client SMS Thank You template, sent after the appointment is paid</p></figcaption></figure>

## Staff SMS/Text Appointment Notification

When an appointment is created, your staff are notified so they know they have been scheduled.

<figure><img src="https://my.simplespa.com/img/docs/sms-staff-notification.webp" alt="The Staff SMS Notification template"><figcaption><p>The Staff SMS Notification template</p></figcaption></figure>

## Staff SMS/Text Appointment Cancellation Notification

When an appointment is canceled, your staff are notified of the cancellation.

<figure><img src="https://my.simplespa.com/img/docs/sms-staff-cancel.webp" alt="The Staff SMS Cancelation template"><figcaption><p>The Staff SMS Cancelation template</p></figcaption></figure>

## Daily Staff Digest

When **Daily Agenda** is turned on, each staff member receives one SMS a day with the number of appointments they have that day. It is sent only on their working days, and only when they have at least one appointment.

<figure><img src="https://my.simplespa.com/img/docs/sms-daily-agenda.webp" alt="The Daily Agenda option"><figcaption><p>The Daily Agenda option</p></figcaption></figure>

## Supported SMS Tags

| Tag              | What it shows                                                             |
| ---------------- | ------------------------------------------------------------------------- |
| `[CLIENT_NAME]`  | The client name                                                           |
| `[STAFF_NAME]`   | The assigned staff name                                                   |
| `[SERVICE_NAME]` | The appointment's service name                                            |
| `[BUSINESS]`     | The business name                                                         |
| `[LOCATION]`     | The location name                                                         |
| `[DATE]`         | Date only                                                                 |
| `[TIME]`         | Time only                                                                 |
| `[DATETIME]`     | Date and time                                                             |
| `[CONFIRM]`      | A link that lets the client confirm or cancel their scheduled appointment |
| `[CNFRM]`        | A link that lets the client confirm only                                  |
| `[RECEIPT]`      | A receipt link, if the client was checked out using the POS               |

## Support for Client Replies

If your clients reply to a SimpleSpa notification text/SMS, the reply shows up in your SimpleSpa account when you view all the sent messages for the day. A dedicated button on each message lets you quickly view the related appointment. On the SimpleSpa dashboard, replies show up as "growl"-style notification alerts.

{% hint style="info" %}
This functionality may be limited in some locales or if you have a custom Sender ID.
{% endhint %}

SimpleSpa does not provide two-way communication with your clients. It sends only transactional messages about appointments to your clients, and receives your clients' replies to those notifications.

You can reply to a client manually if you are on a mobile device, or a device connected to a messaging app. Click the client's mobile number link in the appointment popup to open a supported messaging app and send a message to that number.

## Support for Client Return Calls

Calls to the number that sent the text notification are answered by an automated IVR. Clients with existing appointments hear a greeting with their next scheduled appointment date, time, service and staff member. They can then confirm their appointment directly over the phone.

{% hint style="info" %}
This functionality may be limited in some locales or if you have a custom Sender ID.
{% endhint %}

SimpleSpa sends SMS notifications with a 5 minute delay to avoid accidental appointment changes. To subscribe to our SMS/Text Message Plans, please [click here](https://www.simplespa.com/sms).

## Sender ID

In some countries, SimpleSpa supports a custom Sender ID. A Sender ID is a name, typically your business name, shown in place of the phone number the text message is sent from. It may be limited to 9-11 characters.

Some countries require a Sender ID to be registered with local regulators before any SMS can be sent. To register a custom Sender ID, contact our support team. We'll check availability and quote you the monthly maintenance fee for the service.

## Dedicated Number

In certain regions, SimpleSpa supports a dedicated number for sending your messages. If you're interested, contact our support team. They'll check availability and quote you the monthly maintenance fee.

## Related

* [SMS Replies and Confirmations](sms-replies-and-confirmations.md)
* [Email Notifications](email-notifications.md)
* [Appointment Status](../../daily-operations/appointments/appointment-status.md)
