---
description: >-
  Let SimpleSpa suggest a client's next appointment based on their past booking
  history, and pick a time that is actually free.
icon: wand-magic-sparkles
---

# Smart Appointment Recommendations

SimpleSpa can automatically suggest a client’s next appointment based on their past booking history.

This feature looks at a client’s service patterns, timing preferences and preferred staff, and proposes an ideal date and time for their next visit.

## How it works

When you open an existing appointment on your calendar, SimpleSpa reviews the client’s recent booking history to:

* Identify their most frequently booked service(s).
* Detect their typical booking cadence (for example, every 2 weeks or every month).
* Recognize their preferred time of day and staff member.

It then recommends the next best appointment to keep the client on their usual schedule, and checks whether that time is free.

## Using Smart Appointment Recommendations

{% stepper %}
{% step %}
### Open the appointment

In the **Calendar** view, click the client’s appointment to open the appointment details dialog.
{% endstep %}

{% step %}
### Click the lightning button ⚡

Look for the lightning icon in the appointment dialog toolbar. This is the **Smart Recommendation** button.
{% endstep %}

{% step %}
### View the suggested next visit

After a quick analysis, a **Next visit** card shows the recommended:

* **Service** (for example, “Awesome Cut”)
* **Date and time**
* **Staff** (if a clear preference is found)

Under it, SimpleSpa shows whether that time is free with that staff member:

* **Available**: the suggested time is free.
* **Nearest free time**: the suggested time is taken, so the closest free time is shown instead.
* **No free time found**: the staff member has no free time in the next 2 weeks. Choose another time when booking.
{% endstep %}

{% step %}
### Pick a time and book

Under **Pick a time**, choose one of 2–3 free times. The selected time is highlighted. Then use the suggestion to create the booking. With the new look on, **Book with wizard** opens the [New Appointment Wizard](new-appointment-wizard.md) with the service, staff, date and time already filled in.
{% endstep %}
{% endstepper %}

## Notes

* If there is not enough booking history, the feature may not be able to make a strong recommendation.
* The system uses both AI-powered and non-AI fallback logic so you always get the best suggestion possible.
* Recommendations are based on historical patterns and do not book the appointment automatically. You choose whether to apply them.

## Related

* [Creating an Appointment](creating-an-appointment.md)
* [New Appointment Wizard](new-appointment-wizard.md)
