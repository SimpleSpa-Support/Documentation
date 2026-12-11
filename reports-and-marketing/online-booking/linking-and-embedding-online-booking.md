---
description: >-
  Add online booking to your website with a link, button code or embed code, and
  share your booking link on Instagram, Facebook, Google and in messages.
---

# Linking & Embedding Online Booking

Online booking is available to subscribed accounts. You can use it as a link, embed it directly in your website, or share it anywhere your clients find you.

## Link

You'll find the link to your online booking page in **Settings → Locations → (your location) → Website Tools**.

<figure><img src="https://695085455-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fa9tSKQ7Cexg8YEba5Evb%2Fuploads%2FcqMD53yHQBPjENuE15ug%2FScreenshot%202024-10-25%20at%209.37.03%E2%80%AFAM.png?alt=media&#x26;token=bcdc4073-64ea-4bb1-997b-6c977f2adb48" alt=""><figcaption></figcaption></figure>

## Button Code

SimpleSpa provides easy-to-use button code that you add directly to your website HTML to link to your online booking. You can customize the button to match your styling by editing the CSS in the HTML code.

<figure><img src="https://695085455-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fa9tSKQ7Cexg8YEba5Evb%2Fuploads%2FInZTdC9szmb3n2dQgxum%2FScreenshot%202024-10-25%20at%209.37.47%E2%80%AFAM.png?alt=media&#x26;token=7091d897-fe29-4985-8a51-e7d01b51b21e" alt=""><figcaption></figcaption></figure>

## Embedding / iFrame Booking

You can embed the booking experience directly in a dedicated page on your website with a single line of code. The page where you add the embed code shows only the booking process to your visitors.

<figure><img src="https://695085455-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fa9tSKQ7Cexg8YEba5Evb%2Fuploads%2Fa1DVmAcpuuUWTpYTxDiV%2FScreenshot%202024-10-25%20at%209.39.11%E2%80%AFAM.png?alt=media&#x26;token=d862b9c9-f1ea-49a4-85c6-a05f1ac652bc" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
For ads and social media, link to your booking page directly rather than to a page where it's embedded. Clients get the full page, and booking sources and conversion tracking are more reliable. See [Conversion Tracking](conversion-tracking.md).
{% endhint %}

## Sharing your booking link online

Most clients find you on social media, Google or in a message from a friend. Put your booking link everywhere they look.

{% hint style="success" %}
Open **Settings → Locations → (your location) → Website Tools** and click **Share / QR** to copy your booking link or download a QR code. See [Your Website](../website.md).
{% endhint %}

### Instagram

* **Bio:** add your booking link, or your website at `https://yourname.simplespa.com/site`, as the link in your profile.
* **Stories:** add a **Link** sticker with your booking link. For a story about one service, use a link that opens that service directly (see [Link to a specific service](linking-and-embedding-online-booking.md#link-to-a-specific-service)).
* **Posts and reels:** links in captions aren't clickable on Instagram, so point to your bio ("Book via the link in our bio") or add the link to a story.
* **Direct messages:** paste your booking link, or a service link, when clients ask how to book.

Clients who tap your link inside Instagram get a booking page made for it: their progress is kept if the app reloads the page, and on Android they can switch to Chrome in one tap to pay with Google Pay. See [Booking from Instagram and Facebook](the-online-booking-page.md#booking-from-instagram-and-facebook).

### Facebook

* Add your booking link to your Page's **action button** and to the **Website** field in your Page details.
* Add it to posts about offers, new services or open times this week.

### Google

* Add your booking link to your **Google Business Profile** as your appointment link, so clients can book straight from Google Search and Maps.
* Add it to Bing Places and other directories you're listed in. AI assistants use these to find you. See [AI Assistants & Direct Booking Links](ai-assistants-and-direct-booking-links.md).

### Messages, email and print

* Save your booking link as a quick reply in WhatsApp Business, Messenger or your phone's text replacements.
* Add it to your email signature.
* Print the QR code from **Share / QR** for your front desk, business cards and flyers. It never expires.

Confirmation and reminder emails already include **Book again** links. See [Rebooking Links in Emails](../notifications/rebooking-links-in-emails.md).

### Link to a specific service

When you promote one service, link to it directly so the client lands with that service already in their booking:

```
https://yourname.simplespa.com/?svc=123
```

You can also choose a staff member, date or time. See [Direct booking links](ai-assistants-and-direct-booking-links.md#direct-booking-links). Contact support if you need the ID of a service or staff member.

### See which posts bring bookings

Add a source tag to links you share, so you can tell your channels apart:

| Where you share it      | Add to your link                          |
| ----------------------- | ----------------------------------------- |
| Instagram bio           | `?utm_source=instagram&utm_medium=bio`    |
| Instagram story         | `?utm_source=instagram&utm_medium=story`  |
| Facebook Page           | `?utm_source=facebook&utm_medium=social`  |
| Google Business Profile | `?utm_source=google&utm_medium=gbp`       |
| Newsletter              | `?utm_source=newsletter&utm_medium=email` |

If your link already has a `?` (for example a service link), join the tag with `&` instead: `?svc=123&utm_source=instagram`.

Bookings made on the new online booking page record their source. Bookings made inside the Instagram or Facebook app are recorded as coming from Instagram or Facebook even without a tag.

## Related

* [Your Custom Booking URL](your-custom-booking-url.md)
* [Your Website](../website.md)
* [AI Assistants & Direct Booking Links](ai-assistants-and-direct-booking-links.md)
* [Conversion Tracking](conversion-tracking.md)
