---
description: >-
  Customizable email notifications for your clients and staff, and the email
  tags you can use.
---

# Email Notifications

This page explains the email notifications SimpleSpa sends to your clients and staff, and how to customize them. Email notifications are free.

## Accessing Email Notifications

Go to **Settings → Locations**, press the pencil next to your location and open the **Email Notifications** tab. Each email has a subject line and a rich text editor. Press **Reset to default** under a template to go back to the original wording, and press **Save** when you are done.

<figure><img src="https://my.simplespa.com/img/docs/settings-locations.webp" alt="Settings → Locations: press the pencil next to your location"><figcaption><p>Settings → Locations: press the pencil next to your location</p></figcaption></figure>

<figure><img src="https://my.simplespa.com/img/docs/email-notifications-tab.webp" alt="The Email Notifications tab, with the reminder timing and the tags you can use"><figcaption><p>The Email Notifications tab, with the reminder timing and the tags you can use</p></figcaption></figure>

On the **Email Notifications** tab, you can set when reminders are sent: 24 hours, 48 hours, 72 hours or 1 week before the appointment, or **Off** to turn reminders off. The default is 24 hours.

{% hint style="warning" %}
If an appointment is scheduled less than 24h in advance, an automated email reminder will not go out to the client.
{% endhint %}

## Customer Email Reminder

This reminder is sent to your client if they have an email address on their account. You can change your client's preferences at any time to enable or disable these reminders. You can choose to send the reminder 24 hours, 48 hours, 72 hours or 1 week before the scheduled appointment.

<figure><img src="https://my.simplespa.com/img/docs/email-reminder-template.webp" alt="The Email Reminder template"><figcaption><p>The Email Reminder template</p></figcaption></figure>

The Customer Email Reminder also supports the `[CONFIRM]` tag, which automatically adds a confirm button to the email so your clients can confirm or cancel their scheduled appointment.

### Sending an email manually

To let a client know about their scheduled appointment, you can send an email manually:

1. Open the client's appointment.
2. Click the envelope (**Send Email**) button next to the client's details. This sends the [#online-booking-email](email-notifications.md#online-booking-email "mention") to the client.

<figure><img src="https://my.simplespa.com/img/docs/appt-summary.webp" alt="The appointment window; the envelope button next to the client sends the appointment email"><figcaption><p>The appointment window; the envelope button next to the client sends the appointment email</p></figcaption></figure>

{% hint style="info" %}
**Replies:** SimpleSpa actively supports replies to these messages. Some other platforms may disregard such replies, which can mean correspondence is lost completely.
{% endhint %}

## Staff Email Notification

When an appointment is booked, your staff receive an email notification about the new booking.

<figure><img src="https://my.simplespa.com/img/docs/email-staff-template.webp" alt="The Staff Email template"><figcaption><p>The Staff Email template</p></figcaption></figure>

## Online Booking Email

When a client books an appointment online, they receive an email about their booking. They can also add the appointment to their Google, Outlook or Yahoo calendar.

<figure><img src="https://my.simplespa.com/img/docs/email-online-booking.webp" alt="The Online Booking template"><figcaption><p>The Online Booking template</p></figcaption></figure>

## Staff Login

When you first set a staff member to log in, SimpleSpa sends them an email so they can create their own password and access their own appointments.

<figure><img src="https://my.simplespa.com/img/docs/email-staff-login.webp" alt="The Staff Login Email template"><figcaption><p>The Staff Login Email template</p></figcaption></figure>

## Post Appointment Thank You Email

When an appointment has been completed or paid for, the appointment popup shows a **Send Post Email** option. The email is pre-written as a thank you, but you can write anything you like to your client using the rich text editor. The email is sent to your client's email address.

This feature is available only if your client has an email address in their profile.

## Rebooking Links

Appointment confirmation and reminder emails end with a small **Book again · See open times** line, in your location's language, so clients (or their AI assistant) can book the same service again in one tap. The links are added only when the location takes bookings on the new online booking page. To place them inside your own message instead, use the `[BOOK_AGAIN]` tag. See [Rebooking Links in Emails](rebooking-links-in-emails.md).

## Supported Email Tags

| Tag                | What it shows                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------------------------- |
| `[CLIENT_NAME]`    | The client's name                                                                                           |
| `[STAFF_NAME]`     | The assigned staff member's name                                                                            |
| `[SERVICE_NAME]`   | The appointment's service name                                                                              |
| `[SERVICE_COST]`   | The service cost                                                                                            |
| `[BUSINESS]`       | The business name (found in **Settings**)                                                                   |
| `[LOCATION]`       | The business location name (found in **Settings → Locations → (your location)**)                            |
| `[LOCATION_PHONE]` | The location phone (found in **Settings → Locations → (your location)**)                                    |
| `[LOCATION_EMAIL]` | The location email (found in **Settings → Locations → (your location)**)                                    |
| `[PRETTY_DATE]`    | The date                                                                                                    |
| `[DATE2]`          | The date in a different format                                                                              |
| `[DATETIME]`       | The date/time                                                                                               |
| `[TIME]`           | The time of the appointment                                                                                 |
| `[CONFIRM]`        | A confirm button (only supported in the Email Reminder template)                                            |
| `[DURATION]`       | The duration of the scheduled appointment, in minutes                                                       |
| `[FORMS]`          | All forms associated with the service for the scheduled appointment                                         |
| `[BOOK_AGAIN]`     | Rebooking links for the service, placed here instead of the email footer (confirmation and reminder emails) |

{% hint style="info" %}
Each email type can show your business logo, as long as it is set in **Settings**. You can customize each message with the text and formatting you prefer.
{% endhint %}

## Related

* [SMS/Text Notifications](sms-text-notifications.md)
* [SMS Replies and Confirmations](sms-replies-and-confirmations.md)
* [Rebooking Links in Emails](rebooking-links-in-emails.md)
