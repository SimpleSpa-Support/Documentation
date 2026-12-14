---
description: >-
  Add rich-text notes to an appointment, use suggestions or an AI draft, and see
  notes carry over to the client's future appointments for the same service.
icon: note-sticky
---

# Appointment Notes

This page explains how to add notes to an appointment, how suggestions and Draft with AI help you write them, and how notes carry over to the client's future appointments.

## Adding notes

* **When you book:** the **Client** step of the booking wizard has an **Appointment notes** box. These notes are internal; the client doesn't see them.
* **On an existing appointment:** click the appointment, open the **Notes** tab (**Notes & records** in the new appointment editor), write your note and click **Save**.

Notes are rich text: use the toolbar for bold, lists, colors and tables. **NOTE & SOAP Templates** inserts one of your note templates. In the new appointment editor, it first offers the matching visit record.

<figure><img src="https://my.simplespa.com/img/docs/appt-notes.webp" alt="The Notes tab of an appointment"><figcaption><p>The Notes tab, with NOTE &#x26; SOAP Templates</p></figcaption></figure>

## Note suggestions

In the new appointment editor, suggestions appear under the appointment note. Tap one to add it to the end of the note; nothing is saved until you press **Save**.

* **From the last visit:** each line of the client's last note (for the same service when there is one). **Copy whole note** adds all of it, so you can update it for today.
* **Often written for this service:** lines your team has written for this service for at least three different clients in the last year. Lines with a phone number or an email address are never suggested.

A line already in the note shows a check. Press **×** to hide the suggestions for that appointment.

## Draft with AI

**Draft note with AI** writes a first draft of the appointment note from the service, today's visit record, what you have written so far and the client's earlier notes. Parts only you know, such as **\[units used]**, are highlighted in yellow for you to fill in. Always read and correct the draft before you save it.

It is **off** until a manager or admin turns it on for the location: press **Turn on** next to _Draft with AI is off for this location_ under any appointment note, and **Turn off** to stop it.

{% hint style="info" %}
Draft with AI is not available for **HIPAA accounts** or at locations where [medical approvals](../forms/medical-approvals "relative-link") are set up. Note suggestions still work there.
{% endhint %}

To write a draft, SimpleSpa sends the service, today's record, the note so far and the client's earlier notes to OpenAI. Client names, email addresses and phone numbers are removed first.

Each location can make up to 300 drafts a day. The draft is written in your business language.

## Visit records

For clinical and treatment work, use a visit record instead of a note. A record is made from a template, saved with the appointment, and signed and locked, with any corrections added as an addendum. Records appear above the appointment note on the **Notes & records** tab of the new appointment editor. See [Visit Records](../forms/visit-records "relative-link").

## How notes carry over

Notes saved on an appointment show up again the next time the client books the same service, together with earlier notes for that service. This is useful for anything you need to remember from visit to visit, such as a color formula.

The **Summary** tab also shows the client's own notes from their profile, so you see both at a glance.

<figure><img src="https://my.simplespa.com/img/docs/appt-summary.webp" alt="An appointment&#x27;s Summary tab with Client notes"><figcaption><p>Client notes on the Summary tab</p></figcaption></figure>

## Related

* Appointment Editor
* Appointment Photos and Markup
* [Client Notes](../clients/notes "relative-link")
* [Visit Records](../forms/visit-records "relative-link")
