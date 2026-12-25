---
description: >-
  The latest features added to SimpleSpa, newest first, with links to the guide
  for each one.
icon: sparkles
---

# What's New

SimpleSpa updates automatically, so there is nothing to download. Each entry below lists what changed and links to the guide that shows you how to use it.

{% hint style="info" %}
The new dashboard, calendar look, booking wizard and appointment editor are now the standard screens for every business. Some long-standing accounts can still switch back. See [The New Look](new-ui.md).
{% endhint %}

{% updates format="full" %}
{% update date="2026-12-25" %}
## Booking on one screen, open receipts, gift certificates and a new Settings page

* **New appointment, on one screen.** The client, the services, and the staff member and time are next to each other, with one **Book Appointment** button. If the staff member is off, on a break or already booked, you're told why and can still book it.
* **Open receipts, new look.** See what is still to collect, what is older than 90 days and what is already paid. Search by client, filter by age, sort by the largest amount due, and take the payment or copy the invoice link from the same window.
* **Gift certificates, new look.** When you add or edit one, you see how it will look in your online store while you type, and **See the designs** shows the certificate your client receives.
* **Gift certificates sold.** The newest sales come first, with the buyer, what is left and whether it has expired. Press one to see who used it, what they bought and with whom. The search also finds certificates by the buyer's name, and you can extend the expiry date by 1 month up to 1 year.
* **Packages, new look.** Open a package to see the services in it. A service that has been deleted shows in red, there, in the list of packages and in the POS.
* **Settings on one page.** A menu on the left, a **Find a setting** box, and a location picker if you have more than one location.
* **Features.** In **Settings → Features**, admins can switch off what the business doesn't use. Nothing is deleted, and you can switch it back on any time.
* **Experience levels.** Set levels such as Junior, Senior and Master for a service category, with their prices and team, in one window.
* **QuickBooks Payroll.** For businesses in the US, **Reports → Staff → Staff Sales** downloads commissions, tips and hours as a file for QuickBooks Online Payroll.
* **Tidier windows** for products, services, categories, staff and clients, and a cleaner calendar with light shading for closed hours and days off.
* **Gift certificates bought online** are emailed even if the buyer closes the page right after paying.
* **Online payments:** if a client closes the payment window, SimpleSpa first checks whether the payment went through, so they aren't asked to pay twice.
* **Medical approvals:** only active users who can open the location can be chosen as approvers.

[New Appointment Window](../daily-operations/appointments/new-appointment-wizard.md) · [Open receipts](../daily-operations/dashboard/viewing-transactions.md#open-receipts) · [Gift Cards & Gift Certificates](../daily-operations/gift-cards/gift-cards-and-gift-certificates.md) · [Gift certificate history](../daily-operations/gift-cards/viewing-gift-card-certificate-history.md) · [Managing Packages](../daily-operations/packages/managing-packages.md) · [Settings & Features](settings-and-features.md) · [Experience levels](../daily-operations/services/managing-services.md#experience-levels) · [QuickBooks Payroll](../reports-and-marketing/reports/quickbooks-payroll.md) · [Medical Approvals](../daily-operations/forms/medical-approvals.md)
{% endupdate %}

{% update date="2026-12-24" %}
## Push notifications for everyone, a new setup wizard and Stripe tools

* **Push notifications for every business.** Press the bell and turn them on to get an alert on your phone or computer when a client books online, cancels, checks in or replies. Staff get them for their own appointments. They are written in your location's language, and they are not text messages, so there is no charge.
* **Add to Home Screen.** On a phone or tablet, your account menu has the steps to put SimpleSpa on your Home Screen. On iPhone and iPad, push notifications only work from there.
* **New setup wizard.** New businesses answer three questions: what they offer, when they're open and who takes appointments. It covers many more types of business and 13 languages, and a **Finish setting up** card on the dashboard shows what's left.
* **The new look is now standard** for the dashboard, calendar, booking wizard and POS. Some long-standing accounts can still switch back to the classic screens.
* **Welcome screens** on the dashboard introduce a feature you haven't set up yet. See them again under **What's new → Take another look**.
* **Moving an appointment is easier.** The **Edit** tab shows the staff member's day next to the form. Click a free time to move the visit there. Notes and photos on the **Summary** tab each have their own card.
* **Classes:** adding a class and booking a client into one now work step by step, like the booking wizard. The **Everything / Appointments / Classes** switch also shows on phones.
* **Refunds** sit right under the sale they belong to in **View Receipts**, with the time, who made it and the day's total after refunds.
* **Online deposits without an appointment:** if you already credited or refunded the client, choose **Already handled** to take the deposit off the list.
* **Stripe:** Settings tells you when Stripe needs documents or has paused your payouts, admins can replace the secret key themselves, and you can put your logo on a Stripe card reader's screen.
* **Gift certificates** show your address, phone and email in small print under the printed certificate and the PDF.
* **Hours notice.** The Appointments page tells you when a custom roster lets clients book outside a staff member's normal hours.
* **Fixes:** emails show your own currency, the dashboard's list for today shows only that day's online bookings, the receipt window opens after every sale, and the top bar fits on phones.

[Push Notifications](../reports-and-marketing/notifications/push-notifications.md) · [iOS (iPhone & iPad)](mobile-device-support/ios-iphone-and-ipad.md) · [Android](mobile-device-support/android.md) · [The setup wizard](general.md) · [The New Look](new-ui.md) · [Appointment Editor](../daily-operations/appointments/appointment-editor.md) · [Classes](../daily-operations/appointments/classes.md) · [Viewing Transactions](../daily-operations/dashboard/viewing-transactions.md) · [Accepting Deposits for Bookings](../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md) · [Processing Credit Cards](../daily-operations/pos/processing-credit-cards.md) · [POS Terminal](../daily-operations/hardware/pos-terminal.md)
{% endupdate %}

{% update date="2026-12-20" %}
## Fill my slots, API v2, new gift certificate designs and choice questions on forms

* **Fill my slots (early access).** Your dashboard spots the quiet days ahead and writes a short, personal email to clients who are due for a visit, with your logo, colours and a **Book now** button. You check the emails and send them, or let Autopilot send them after a review window. Results show who opened, clicked and booked. We are switching it on for a small group of businesses first.
* **API v2 (Enterprise add-on).** A new, secure API for your website, app or tools: read and update clients, see open times and book or cancel appointments, read sales, products and gift cards, and get webhooks the moment something changes. Each key gets only the access it needs. API v1 keeps working, but its old addresses such as `/api/clients.php` are retired; use `/api/v1/`.
* **Five new gift certificate designs:** Satin bow, Wrapped box, Noir & Gold, Gift tag and Wax seal, in your business colour. The receipt-printer version is unchanged.
* **Multiple choice and Checkboxes questions** on forms. The forms box in the appointment window is simpler and has a QR code, so a client can open the form on their own phone.
* **Forms and privacy.** Staff users only see the forms and answers of clients they have appointments with.
* **Appointment window:** a day bar shows the staff member's working hours and bookings for that day.
* **Cards on file.** When a client's card is saved again, the extra copy is removed automatically, **Merge duplicates** tidies up older copies, and **History** shows the client's card payments.
* **Card requests.** When a client adds a card from the appointment email, you see it in Messages and get a notification.
* **Phone notifications.** Tapping a notification opens that appointment. Managers and admins can also turn on **Online orders** and **Gift certificates sold**.
* **Campaigns:** the **Haven't rebooked** audience finds clients who are overdue and have nothing booked.
* **Online booking:** a clearer card to add your booking page to a phone's home screen, and choosing your booking page address in Settings tells you if it's taken.
* **Staff access.** Choose where each user can sign in: any device, approved devices only, or your branch network.
* **Users and 2-step:** adding a user is one window; admins and managers manage 2-step mobile numbers; password resets by our team show as **SimpleSpa Support**.
* **Billing:** a Stripe Link payment method counts as your card on file, and Settings › Billing lists every saved payment method.
* **Security:** online payments are checked with Stripe or PayPal before a sale is recorded, 2-step codes are better protected, and several old pages were closed.

[Fill my slots](../reports-and-marketing/marketing/fill-my-slots.md) · [SimpleSpa API v2](../api/simplespa-api-v2/) · [Gift Cards & Gift Certificates](../daily-operations/gift-cards/gift-cards-and-gift-certificates.md) · [Additional Questions (Form Editor)](../daily-operations/forms/additional-questions-form-editor.md) · [Cards on File](../daily-operations/pos/cards-on-file.md) · [Creating a New Campaign](../reports-and-marketing/marketing/creating-a-new-campaign.md) · [Managing Users](../daily-operations/users/managing-users.md) · [SimpleSpa API v1](../api/simplespa-enterprise-api/)
{% endupdate %}

{% update date="2026-12-17" %}
## A larger appointment window and contact options with the country code

* **Appointment window, new look.** On a computer the window is larger: the client and appointment on the left, forms, images and notes on the right, and the date, time, staff, service and cost in one card.
* **Deposits and payments:** the cost shows **Total**, **Paid** and **Balance due** on separate lines, and a fully paid appointment shows a green **Paid** tag.
* **Call, text and WhatsApp with the country code.** Contact options add your location's country code when a number was saved without it.
* **Dashboard:** **Online Appointments** stays open or closed the way you left it on each computer.
* **Account security:** see which Google or Apple sign-ins are linked to your account, and turn off text-message 2-step verification for your own numbers.

[Appointment Editor](../daily-operations/appointments/appointment-editor.md) · [Account Security](../daily-operations/users/account-security.md)
{% endupdate %}

{% update date="2026-12-14" %}
## Visit records, medical approvals and a clearer Forms page

* **Visit records.** Staff fill in a record during the visit, such as a SOAP note, an injectables chart with face and body points, or a grooming note, right on the appointment's **Notes & records** tab. Records save as you type, can copy from the last visit, and are signed and locked; corrections are added as an addendum.
* **Start a record in one tap.** The records card shows one button for the template picked for the service, such as **Start Facial and skin treatment record**, with **Use another template** for the others and **Add another record** for a second one.
* **The right template for each service.** The records card opens the template linked to the booked service, the one your staff use most, or the one whose name fits, and suggests one of ours when nothing fits. It's named for the work (Clinical, Treatment, Session, Grooming or Coaching record) and shrinks to one line for services that don't need a record.
* **New templates:** session notes (DAP, BIRP, PIE, APIE, PAIP, GIRP, IER and FIRP), lash and brow, grooming, diet and nutrition, workout plans and a medical clearance; and client forms for weight loss intake, GLP-1 consent, dog and cat profiles, and hormone intake and symptoms.
* **From NOTE & SOAP Templates to records.** Choosing an old template offers the matching record, and a note written with an old template can be turned into a record in one tap. Older appointment notes show under **Earlier visits**.
* **Note suggestions.** Under the appointment note, tap a line from the client's last visit, or a line your team often writes for this service, to add it. **Copy whole note** brings over the last visit's note.
* **Forms page:** **Client forms** and **Record templates** tabs, **New** asks which one you're making, and record templates show their linked services and how often they're used. Private forms the client signs stay under Client forms.
* **Medical approvals.** Choose your medical director as an approver, record medical clearances (Good Faith Exams) with what they cover and until when, and have staff records co-signed from the appointment or the **To review** list. Approvers get a reminder on the dashboard and, where notifications are available, on their phone.
* **Users:** add a name to each user, shown instead of the email on records and history. New users get a temporary password, shown to you once, and can be emailed a welcome message; they choose their own password when they first sign in.
* **Gift certificates online:** the custom amount is listed first, with an **Any amount** label and a **Choose amount** button.

[Visit Records](../daily-operations/forms/visit-records.md) · [Appointment Notes](../daily-operations/appointments/appointment-notes.md) · [Medical Approvals](../daily-operations/forms/medical-approvals.md) · [Managing Forms](../daily-operations/forms/managing-forms.md) · [Managing Users](../daily-operations/users/managing-users.md)
{% endupdate %}

{% update date="2026-12-13" %}
## Kiosk offers on standby, and the kiosk in your language

* **Your offers between sales.** The checkout kiosk's standby screen now shows cards for what you've set up: **Book your next visit** when online booking is on, your packages and gift certificates, each with a QR code clients scan with their phone, and how your loyalty points work. Turn them off in the kiosk setup window under **Promos on the standby screen**.
* **Donation card.** When donations are turned on for your location, standby also shows a **Give back** card.
* **Kiosk languages.** The kiosk follows your business language: Italian, French, Spanish and Greek, with euro prices shown the local way (for example 12,50 €). Other languages show in English.

[Checkout Kiosk](../daily-operations/appointments/checkout-kiosk.md)
{% endupdate %}

{% update date="2026-12-12" %}
## Text campaigns paid per campaign, new location settings and QuickBooks export

* **Text messages paid per campaign.** Tick **Text message (paid)** in a new campaign and the price shows as you choose who to reach: $20 per 500 recipients in the US, CA$20 per 500 in Canada and €5 per 100 everywhere else. You agree to a hold before you submit, and you're charged only for the texts sent.
* **Faster campaign audience counts.** Email-only campaigns count only clients who can receive emails.
* **New Edit location window.** Location settings are organised into sections with switches, email templates open in a full-window editor with a live preview, and a map shows next to your address.
* **Booking page map** uses the Plus Code or coordinates from your location settings.
* **Export to QuickBooks** in **Reports › Revenue** downloads your daily journal entries for QuickBooks Online.
* **Classes:** pay a booked, unpaid class with a class pack credit. Clients who hold a pack aren't offered **Charge**.
* **Waitlist:** add a preferred time when you park a request, and see a **fits** label when a request fits an open time.
* **Online order emails** for products, gift certificates and packages have a cleaner look.
* **Clover terminals:** the tip prompt shows the sale amount, and the tip is worked out on services only.
* **Fixes:** Stripe **Balance/Payouts** works again, paying by Stripe QR code on the checkout kiosk works again, and the kiosk returns to standby when a sale is cancelled.

[Text Message Campaigns](../reports-and-marketing/marketing/text-message-campaigns.md) · [Location Settings](location-settings.md) · [QuickBooks Export](../reports-and-marketing/reports/quickbooks-export.md) · [Classes](../daily-operations/appointments/classes.md) · [Park Appointment](../daily-operations/appointments/park-appointment.md)
{% endupdate %}

{% update date="2026-12-11" %}
## Dejavoo Online and CardPointe for payments without the card present

* **More certified payment integrations.** SimpleSpa now works with Dejavoo, CardPointe, Stripe and PayPal for card terminals, card-not-present payments, online booking and your online store. Our team sets each integration up with you: email [support@simplespa.com](mailto:support@simplespa.com).
* **Dejavoo Online pay link.** Take a card payment when the client isn't at the counter. The card is typed on Dejavoo's secure page, never in SimpleSpa. Void or refund it from the receipt like any card payment.
* **Cards on file with Dejavoo and CardPointe.** Save a client's card and charge it later from the POS with one tap. The card details stay with the processor.
* **CardPointe refunds.** Refund a card-not-present CardPointe payment from the receipt. Before the batch settles it's voided; after, it's refunded.
* **Online booking and the online store.** Deposits, "card required to book", and product, gift certificate and package purchases now work with Dejavoo Online or CardPointe when Stripe isn't connected. If Stripe is connected, Stripe is used.
* **Simpler Terminals window.** Adding a terminal or payment link in **Settings › Terminals** asks what you're connecting and only shows the fields that integration needs.
* **Faster appointments.** Opening an appointment and the **New** booking window are quicker, and walk-in sales reuse the same walk-in client on each tab and location.

[Processing Credit Cards](../daily-operations/pos/processing-credit-cards.md) · [Cards on File](../daily-operations/pos/cards-on-file.md) · [Accepting Deposits for Bookings](../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md)
{% endupdate %}

{% update date="2026-12-10" %}
## Classes, class packs and kiosk checkout for Pro plans

* **Classes on the calendar.** Classes show as cards with how many spots are booked. Tap one to see who's coming, add a client or check people in. Use **Everything / Appointments / Classes** to choose what the calendar shows.
* **Today view** with a one-tap **Check in everyone**, quicker class setup, and no double-booking: times a teacher is teaching are no longer offered for appointments.
* **Class emails.** Clients get a confirmation when you add them to a class and a reminder 24 hours before.
* **Class packs.** Packages can include classes. A credit is used automatically when a client with a pack books, and returned if they cancel 12 or more hours before.
* **Classes and packages online.** Choose which classes clients can book online. Your booking page has **Classes** and **Packages** in its top menu, and signed-in clients can book with a credit. Clients can see and cancel their classes in their account.
* **Kiosk checkout** is now included in the Pro and Enterprise plans, with a light or dark design, donations and loyalty points on the thank-you screen.
* **New form builder.** Edit questions right in the form with a live preview. **Duplicate** makes a full copy.
* **Purchase orders.** Create an order for a vendor, receive it in full or in part, and add a reason when you adjust stock.
* **Offline schedule.** If the internet goes down, SimpleSpa shows today's and tomorrow's schedule for your location instead of an error.
* **Also:** 20-minute time slots, a clear signed-out screen, and names with curly apostrophes such as O'Brien are accepted.

[Classes](../daily-operations/appointments/classes.md) · [Packages](../daily-operations/packages/) · [Checkout Kiosk](../daily-operations/appointments/checkout-kiosk.md) · [Forms](../daily-operations/forms/) · [Products](../daily-operations/products/)
{% endupdate %}

{% update date="2026-12-09" %}
## Booking wizard: several services, same-time bookings and tip rules

* **Add another service at any step** of the booking wizard, change the order with the ↑ arrow, or tick **Booking several services** so picking a service doesn't jump ahead.
* **Same time, different staff.** Book a manicure and pedicure together: tap **Same time** on the second service and choose another staff member.
* **Choose which services can be tipped.** Untick **Clients can tip on this service** for services like sauna sessions. Tips at checkout and on card terminals only count tippable services.
* **New card capture page.** **Capture Card** emails clients a phone-friendly page where they can add a card with Apple Pay, Google Pay or any card, in their language. Nothing is charged.

[New Appointment Wizard](../daily-operations/appointments/new-appointment-wizard.md) · [Services](../daily-operations/services/) · [Cards on File](../daily-operations/pos/cards-on-file.md)
{% endupdate %}

{% update date="2026-12-08" %}
## Clearer booking confirmation, staff pages and a new setup wizard

* **A clearer Confirm step** in the booking wizard, with the weekday next to the date and the day, time and price on the **Book appointment** button. Suggested extras appear as **Often booked with**.
* **Suggest next appointment** shows whether the time is free with the client's usual staff member, or the nearest free times.
* **Staff pages:** Clock In/Out with missed clock-out fixes and overnight shifts, a cleaner Commissions tab with per-category rates, and **What does this person do?** for choosing the services each person can be booked for.
* **New businesses** get a simpler setup wizard with an **It's just me** option and a **Get set up** checklist.

[New Appointment Wizard](../daily-operations/appointments/new-appointment-wizard.md) · [Staff](../daily-operations/staff/)
{% endupdate %}

{% update date="2026-12-07" %}
## New-look POS and one switch for the new look

* **One switch** turns the new look on or off for the dashboard, Appointments, the booking wizard and the POS.
* **A cleaner POS** with service and product tiles, a client card with their credit or balance, compact Gift Card, Tip, Deposit and Discount buttons, and a friendlier tip screen for clients.
* **Upsell ideas and client history** in the POS, with a short reason and a ready-to-say line for each suggestion.
* **Camera barcode scanning** in the POS and when adding products.
* **Stripe card readers.** Add a Stripe Reader S700 or S710, BBPOS WisePOS E or Verifone reader under **Settings › Locations**.
* **Clock In/Out** shows who's working now, not in yet or finished today.

[The New Look](new-ui.md) · [Recording a Sale](../daily-operations/pos/recording-a-sale.md) · [POS Terminal](../daily-operations/hardware/pos-terminal.md)
{% endupdate %}

{% update date="2026-12-06" %}
## Park and Waitlist on the Appointments page

* **Park** and **Waitlist** buttons are now on the Appointments page as well as the dashboard, with a count of who is waiting.
* Paid online bookings that were interrupted are picked up within a few minutes.

[Park Appointment](../daily-operations/appointments/park-appointment.md) · [Waitlist](../reports-and-marketing/online-booking/waitlist.md)
{% endupdate %}

{% update date="2026-12-05" %}
## Cleaner online booking page and a new booking website

* **One tidy services list** with prices and **Add** buttons lined up, and categories as tabs in a single scrolling row.
* **Simpler header** with today's opening hours as a badge, and each service in the cart as its own card.
* **Better on phones** and more of the page translated in every supported language.
* **New booking website** (your /site page) with a welcome section, your most-booked services and your team as photo cards with **Book with** buttons.

[The Online Booking Page](../reports-and-marketing/online-booking/the-online-booking-page.md) · [Your Website](../reports-and-marketing/website.md)
{% endupdate %}

{% update date="2026-12-04" %}
## Family booking and a view-only staff role

* **Book for the whole family.** Each service in the online cart has **Add another person**, so a parent can book for themselves and their children together. Each person gets their own client record.
* **Staff (view only) role.** Therapists can see their schedule, client details and forms, while booking, editing and checkout stay with reception and managers.
* **Resource warnings** in the New Appointment form when a room or piece of equipment is already in use.
* The online "too many bookings" limit now only counts appointments made online.

[Multiple Bookings](../reports-and-marketing/online-booking/multiple-bookings.md) · [Users](../daily-operations/users/)
{% endupdate %}

{% update date="2026-12-03" %}
## Donations at checkout

* For businesses that collect for a charity or foundation: a **Donation** option next to Tip, with any amount or **Round up**, $1, $5 or $10. Donations are never taxed, discounted, tipped or commissioned.
* Donations are tracked separately in the Revenue, Staff Sales and Transactions reports and on the Daily Report.
* Turned on by our team: email [support@simplespa.com](mailto:support@simplespa.com).

[Reports](../reports-and-marketing/reports/)
{% endupdate %}

{% update date="2026-11-28" %}
## Paid online bookings are always completed

* If a client's page is interrupted after paying, for example while approving in their banking app, SimpleSpa creates the full booking within a few minutes, including multi-service bookings.
* Clients who come back within 24 hours see their booking completed, or can finish the same payment without paying twice.
* Bookings that can't be placed automatically appear under **Online deposits without an appointment** on the Appointments page, ready to book in one click.

[Accepting Deposits for Bookings](../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md)
{% endupdate %}

{% update date="2026-11-26" %}
## New gift certificate designs and Apple Wallet

* **Five designs with a live preview**, including a 58 mm receipt layout, in your color and with your logo. The printout, PDF and email match the preview.
* **Occasion themes** such as Birthday, Mother's Day and Holidays, suggested automatically before each holiday.
* **Apple Wallet.** Recipients can add a gift certificate to Apple Wallet from the email or the share link.
* Clearer **Print**, **Email** and **Share** buttons on the receipt.

[Gift Cards](../daily-operations/gift-cards/) · [Apple Wallet](../daily-operations/gift-cards/apple-wallet.md)
{% endupdate %}

{% update date="2026-11-25" %}
## See more days at once when booking online

* The date and time step lists the next days one under another with their open times, so clients scroll instead of pressing next day.
* A cleaner week picker that fits on one row on phones, with a dot on days that have open times.

[The Online Booking Page](../reports-and-marketing/online-booking/the-online-booking-page.md)
{% endupdate %}

{% update date="2026-11-23" %}
## One-tap Apple Pay and Google Pay, and a clearer payment step

* **Apple Pay, Google Pay and Link** appear as one-tap buttons at the top of the payment window for online booking and the online store.
* **What's paid today** and what's due at the appointment show right above the button, which names the amount, for example **Pay $8.00 deposit**.
* **Payment cancelled** offers **Try again** without losing the client's details.
* **Better from Instagram and Facebook.** Clients can continue their booking after the app reloads the page, and these bookings are recorded with Instagram or Facebook as their source.

[Accepting Deposits for Bookings](../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md)
{% endupdate %}

{% update date="2026-11-23" %}
## Add-ons that take no time

* **0-minute add-ons.** Set an add-on's duration to 0 for an extra that needs no staff time, such as lounge access or aromatherapy oils. Clients add it to their treatment while booking, and the booking stays the same length.
* **Shown inside the treatment on your calendar.** A 0-minute add-on appears as a line in the treatment's block, for example **+ Stillness Lounge: $15**, instead of taking its own space. Click the line to open it.
* **Charged at checkout** with the treatment, as its own line.
* **Add-ons on phones.** The **Enhance your treatment** buttons now display correctly on small screens.

[Service Add-Ons](../reports-and-marketing/online-booking/service-add-ons.md)
{% endupdate %}

{% update date="2026-11-20" %}
## Service add-ons for online booking

* **Add-ons while booking.** After a client picks a service, an **Enhance your treatment** row suggests optional extras for it, such as hot stones with a massage or a French tip with a manicure, with the extra time and price (price only if you show prices online). One tap adds it to the booking.
* **Offered where they fit.** Add-ons are offered with services in the same category. Add-ons in a category that contains only add-ons are offered with every service.
* **Booked right after the service.** Each add-on is booked straight after its service with the same staff member, so the full time is blocked on your calendar, and it shows in your reports as its own service.
* **Prices and deposits.** Add-on prices are included in the total, tax and any online deposit.
* **Add-On option on the Services page.** Tick **Add-On** when adding or editing a service to turn it into an add-on.

Add-ons need the new online booking page.

[Service Add-Ons](../reports-and-marketing/online-booking/service-add-ons.md) · [Fields and Service Settings](../daily-operations/services/fields-and-service-settings.md)
{% endupdate %}

{% update date="2026-11-17" %}
## Online booking for AI assistants, and rebooking links in emails

* **Readable by AI assistants.** ChatGPT, Claude and other assistants can now read your services, durations, prices (when shown), staff and opening hours from your booking page, and send clients there with the service already chosen.
* **Direct booking links.** Open your booking page with a service, staff member, date or time already selected, for example `?svc=123&date=2026-12-05`.
* **Open times page.** A simple page that lists a service's open times for up to 7 days, for assistants and for quick sharing.
* **Rebooking links in emails.** Confirmation and reminder emails end with a small **Book again · See open times** line, in the location's language, so clients (or their AI assistant) can rebook in one tap. Use the new `[BOOK_AGAIN]` tag to place the links inside your own message instead.
* **Booking sources.** Bookings made on the new booking page record where they came from, such as ChatGPT, Claude or an email link.

These features need a custom booking URL and the new online booking page.

[AI Assistants & Direct Booking Links](../reports-and-marketing/online-booking/ai-assistants-and-direct-booking-links.md) · [Rebooking Links in Emails](../reports-and-marketing/notifications/rebooking-links-in-emails.md) · [Email Notifications](../reports-and-marketing/notifications/email-notifications.md)
{% endupdate %}

{% update date="2026-11-14" %}
## Google Ads conversion tracking for online booking

* **Track bookings in Google Ads.** Add your Google Ads conversion ID and label, and every completed online booking is reported as a conversion with its value and a transaction ID.
* **One field, everything together.** The URL Redirection field in Website Tools now holds a thank-you page URL, a GA4 Measurement ID and a Google Ads conversion at the same time, separated by spaces. Existing settings keep working.
* **GA4 booking events.** Each completed booking is also recorded in Google Analytics as `sspa_booking_complete`, with value and services.
* **Cross-domain ready.** Your thank-you page's domain is linked automatically, and the thank-you page receives a transaction ID (`sspa_tid`) so you can avoid counting a booking twice.

[Conversion Tracking](../reports-and-marketing/online-booking/conversion-tracking.md) · [Google Analytics](../extras/faq/google-analytics.md)
{% endupdate %}

{% update date="2026-11-10" %}
## Smarter availability for multi-service bookings

* When a client books services from different categories with **Any staff**, only times where a qualified staff member is free for **each** service (at the time that service takes place) are shown.
* Before a deposit is taken, SimpleSpa checks that every service can be assigned a staff member. If not, no payment is taken and the client picks another time.
* If someone else takes the time while the client is filling in their details, the client is taken back to choose a new time with a clear message.

[Multiple Bookings](../reports-and-marketing/online-booking/multiple-bookings.md) · [Accepting Deposits for Bookings](../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md)
{% endupdate %}

{% update date="2026-10-29" %}
## Book two services at the same time (beta)

* When turned on for a location, a client who books two services (for example a manicure and a pedicure) is booked into both at the same start time with **two different staff members**.
* Any further services follow one after the other, starting when the longer of the two ends.
* The cart and confirmation step show whether services run at the same time or one after another, with the exact time range.
* Off by default. Contact support to turn it on.

[Multiple Bookings](../reports-and-marketing/online-booking/multiple-bookings.md) · [Does SimpleSpa support parallel bookings?](../extras/faq/does-simplespa-support-parallel-bookings.md)
{% endupdate %}

{% update date="2026-10-26" %}
## Redeem loyalty points at checkout

* **Point redemption** is here. Set how many points equal how much off a sale in **Marketing → Loyalty**, for example 500 points = $10.00.
* **In the POS**, a points button next to the client's balance lets you redeem points in whole blocks. It works like a discount, so tax goes down too.
* **Client profile** has a new Loyalty points card with the balance, its value, progress to the next reward and recent activity.
* **Client list** has a sortable **Points** column, with a gift icon for clients who can redeem.
* **Client Loyalty report** shows points earned and redeemed, the value redeemed, your top clients and what clients still hold.
* A full refund now returns redeemed points to the client.

[Loyalty Points](../reports-and-marketing/marketing/loyalty-points.md) · [Redeeming Loyalty Points During Checkout](../daily-operations/pos/common-checkouts-and-tutorial-walkthroughs/redeeming-loyalty-points-during-checkout.md) · [Client Loyalty](../reports-and-marketing/reports/client-loyalty.md)
{% endupdate %}

{% update date="2026-10-20" %}
## Clearer package card in the appointment editor

* Appointments covered by a package show the package name, credits remaining (and how many will be left after the visit) and the expiry date.
* The card follows the package's **auto-deduct** setting: it shows when the package will be charged automatically, or asks you to charge it at checkout.
* New warnings for no credits left, a package that expires before the appointment, and an auto-deduct appointment that is past its time but still unpaid.
* **Charge package** and **Tip** buttons sit right on the card.

[Appointment Editor](../daily-operations/appointments/appointment-editor.md) · [Managing Packages](../daily-operations/packages/managing-packages.md)
{% endupdate %}

{% update date="2026-10-16" %}
## New online booking page design

* A step bar (Services, Date & time, Your info, Confirm) shows clients where they are, and they can tap back to change services or time.
* Your business name, address and today's hours sit in a compact header with call and directions buttons. Full hours, map and extra info open from the info button.
* Service categories appear as buttons in your category order, then by how often they were booked in the last 90 days.
* Returning clients can tick **Remember my details on this device** and use **Use saved** next time. **Not you? Forget** clears them on shared devices.
* Larger buttons and a compact bottom bar on phones.

[The Online Booking Page](../reports-and-marketing/online-booking/the-online-booking-page.md) · [Custom Theme & Fonts](../reports-and-marketing/online-booking/custom-theme-and-fonts.md)
{% endupdate %}

{% update date="2026-10-14" %}
## Choose a different staff member for each service

* Clients can pick a different staff member for each service in the same online booking, using the **With** picker on each selected service.
* Only times that work for every chosen staff member, back to back, are offered.
* Changing the staff member at the top of the page no longer clears the services already selected.
* Days with no availability move the client to the next available day, or show a **Next available** button.

[The Online Booking Page](../reports-and-marketing/online-booking/the-online-booking-page.md) · [Multiple Bookings](../reports-and-marketing/online-booking/multiple-bookings.md)
{% endupdate %}

{% update date="2026-10-10" %}
## Online deposits are never lost

* A deposit is recorded even if the client's page is interrupted after paying (for example, while approving in their banking app). If the appointment could not be created, you get an email with the booking details.
* Clients are never charged twice if their time is taken or their connection drops.

[Accepting Deposits for Bookings](../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md) · [Balances & Deposits](../daily-operations/pos/balances-and-deposits.md)
{% endupdate %}

{% update date="2026-10-09" %}
## Account security and two-factor sign-in

* A new **Account security** page, in the menu under your name, to change your password and set up two-factor sign-in.
* Use an **authenticator app** (Google Authenticator, Microsoft Authenticator, 1Password, Authy) or a text message code, with 10 recovery codes.
* Admins and managers can reset a user's password or authenticator, and see when each user last changed their password.

[Account Security](../daily-operations/users/account-security.md)
{% endupdate %}

{% update date="2026-10-07" %}
## Export clients to Mailchimp or any email tool

* **Export to Mailchimp** from inside a new campaign. Your API key is never stored on our servers, existing contacts are updated instead of duplicated, and only clients who allow marketing email are sent.
* **Download a file for another email tool** such as Constant Contact, Klaviyo or Brevo, with step-by-step import instructions.

[Exporting Clients to Email Tools](../reports-and-marketing/marketing/exporting-clients-to-email-tools.md)
{% endupdate %}

{% update date="2026-10-05" %}
## New campaign designer, templates and a send checklist

* **Campaigns list** with headline numbers, status filters and a one-click **Duplicate**.
* **New Campaign checklist**: To, Subject, Email, Text message and Send for review, each with a clear status. Email and text are both optional.
* **Audience cards**: Haven't visited lately, Birthdays this month, Top spenders, Most frequent and Everyone, each with a live count.
* **Block email designer** with layouts, brand color, images and a phone preview.
* **15 ready-made templates** and a **Before you send** check that catches leftover sample text and wrong links.
* **Revenue report** now uses live numbers that match the dashboard Daily Report.

[Creating a New Campaign](../reports-and-marketing/marketing/creating-a-new-campaign.md) · [Email Designer](../reports-and-marketing/marketing/email-designer.md) · [Campaign Templates](../reports-and-marketing/marketing/campaign-templates.md) · [Revenue & Sales Reports](../reports-and-marketing/reports/revenue-and-sales-reports.md)
{% endupdate %}

{% update date="2026-10-01" %}
## All reports redesigned, plus Client At-Risk

* Every report now shares one date range control, headline tiles, a chart, **Download CSV** and **Print**.
* **Client At-Risk** lists regular clients who are overdue for their next visit, ranked by how much they are worth to you.

[Reports](../reports-and-marketing/reports/) · [Client At-Risk](../reports-and-marketing/reports/client-at-risk.md)
{% endupdate %}

{% update date="2026-09-30" %}
## Forecast

A new **Forecast** tab in Reports projects next month's (or the rest of this month's) revenue and appointments, with a likely range and a confidence rating.

[Forecast](../reports-and-marketing/reports/forecast.md)
{% endupdate %}

{% update date="2026-09-27" %}
## Safer payment window for online bookings

* The secure payment window stays open with a **Please wait, confirming your payment…** message during bank verification (3D Secure) or a Link sign-in, so a payment can no longer go through without the booking being saved.
* Better compatibility with bank verification screens and Link one-time codes.
* The same protections apply to online gift card and product purchases.

[Accepting Deposits for Bookings](../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md)
{% endupdate %}

{% update date="2026-09-19" %}
## Custom payment options

* Add your own payment options per location, such as Venmo, bank transfer, room charge or QR payment, with an icon. Up to 6 per location, in the location's accepted payment methods.
* Each option gets its own button in the POS payment row. Sales are recorded under **Other** and tagged with the option used.
* The daily summary, receipts and the printed daily report break down **Other** by option.

[Custom Payment Options](../daily-operations/pos/custom-payment-options.md)
{% endupdate %}

{% update date="2026-09-17" %}
## Deposits and cards on file

* Checking out an appointment with a deposit now always uses the appointment as it is today: the current service, price, staff and remaining balance.
* Bookings with several deposits now show every service at checkout.
* The saved-card safety check ignores formatting differences, so it only warns when a card really looks like it belongs to someone else.

[Balances & Deposits](../daily-operations/pos/balances-and-deposits.md) · [Cards on File](../daily-operations/pos/cards-on-file.md)
{% endupdate %}

{% update date="2026-09-05" %}
## Maximum advance booking window

Limit how far ahead clients can book online, for example no more than 90 days out.

[Limiting How Far Ahead Clients Can Book](../reports-and-marketing/online-booking/limiting-how-far-ahead-clients-can-book.md)
{% endupdate %}

{% update date="2026-08-10" %}
## Appointment editor: change client, Staff Requested and packages

* Move an appointment to a different client from the **Edit** tab.
* Mark a booking as **Staff Requested** so the request is visible on the calendar.
* A package card shows remaining credits, with **Charge Package Now** and **Add / Adjust Tip**.

[Appointment Editor](../daily-operations/appointments/appointment-editor.md) · [New Appointment Wizard](../daily-operations/appointments/new-appointment-wizard.md)
{% endupdate %}

{% update date="2026-08-06" %}
## Receipts show card surcharges

Receipts now itemise the sale amount, the non-cash adjustment (with its percentage) and the total charged. Printed terminal receipts match.
{% endupdate %}

{% update date="2026-07-27" %}
## Upcoming Birthdays rebuilt, and better file uploads

* **Upcoming Birthdays** on the dashboard suggests a next step for every client (win back, welcome or wishes) and shows their visit history.
* Client file and photo uploads are more reliable on iPhone and iPad, and iPhone photos (HEIC) are converted to JPG automatically.

[Birthdays](../daily-operations/dashboard/birthdays.md) · [Appointment Photos & Markup](../daily-operations/appointments/appointment-photos-and-markup.md)
{% endupdate %}

{% update date="2026-07-14" %}
## Deposit staff alert and Classes updates

* The POS warns you when a deposit was taken under a different staff member than the appointment now has, and lets you fix it in one tap.
* **Classes (beta):** charge from the roster, a Classes tab in the POS, Add to Calendar for clients, an Activity log and a week view that starts today.

[Balances & Deposits](../daily-operations/pos/balances-and-deposits.md) · [Classes](../daily-operations/appointments/classes.md)
{% endupdate %}

{% update date="2026-07-06" %}
## New dashboard and calendar look

A new dashboard and a cleaner calendar are available under the **New UI** toggle. The classic look is still available.

[The New Look](new-ui.md)
{% endupdate %}

{% update date="2026-07-02" %}
## Live calendar sync and a refreshed booking site

* Calendars open on other computers and tablets pick up changes within about 20 seconds, with no refresh needed.
* Each location's online booking site has a refreshed design.

[Calendar](../daily-operations/appointments/calendar.md)
{% endupdate %}

{% update date="2026-07-01" %}
## Custom theme for online booking

* Give each location's online booking page its own colors, fonts, corner style and custom CSS, including Google Fonts.
* When you move an appointment to a time its resource is busy, you can now keep the change instead of having it snap back.

[Custom Theme & Fonts](../reports-and-marketing/online-booking/custom-theme-and-fonts.md) · [Calendar](../daily-operations/appointments/calendar.md)
{% endupdate %}

{% update date="2026-06-23" %}
## Check-in emails for staff

When a client checks in at the kiosk, the staff member they're booked with gets an email.

[Check-In Kiosk](../daily-operations/appointments/check-in-kiosk.md)
{% endupdate %}

{% update date="2026-06-22" %}
## SMS replies in one place

Client replies and confirmations arrive in one compact notification, and the SMS panel puts replies first with a **Replies / All** filter.

[SMS Replies & Confirmations](../reports-and-marketing/notifications/sms-replies-and-confirmations.md)
{% endupdate %}

{% update date="2026-06-21" %}
## Booking suggestions

The booking wizard suggests services that are often booked together, and lets you match a returning client's last duration and price in one tap.

[New Appointment Wizard](../daily-operations/appointments/new-appointment-wizard.md)
{% endupdate %}

{% update date="2026-06-18" %}
## New staff and service reports

Popular Services, Clients Served by Staff, Staff Rebooking / Retention and Staff Clients.

[Staff Reports](../reports-and-marketing/reports/staff-reports.md) · [Revenue & Sales Reports](../reports-and-marketing/reports/revenue-and-sales-reports.md)
{% endupdate %}

{% update date="2026-06-10" %}
## New appointment editor

A redesigned editor with Summary, Edit, Notes, Transactions and Audit tabs, one-tap status changes and quick contact options.

[Appointment Editor](../daily-operations/appointments/appointment-editor.md)
{% endupdate %}

{% update date="2026-06-08" %}
## New appointment wizard

A 5-step booking flow: Service, Staff, Date & Time, Client and Confirm, with multi-service bookings and inline new clients.

[New Appointment Wizard](../daily-operations/appointments/new-appointment-wizard.md)
{% endupdate %}

{% update date="2026-06-06" %}
## Park appointments, kiosks and memberships

* Park an appointment, with an optional urgent flag.
* Improved Check-In and Checkout kiosks.
* Redesigned memberships in the client profile, with payment history.

[Park Appointment](../daily-operations/appointments/park-appointment.md) · [Memberships](../daily-operations/packages/memberships.md)
{% endupdate %}
{% endupdates %}
