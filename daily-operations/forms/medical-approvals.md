---
description: >-
  Let a medical director clear clients before treatment (Good Faith Exam) and
  co-sign the records your staff write, with their drawn signature.
icon: user-doctor
---

# Medical Approvals

This page explains how to set up medical approvers, record medical clearances and have records co-signed.

Many medspas and clinics need a licensed provider to:

* **Clear a client** before treatments such as neurotoxin, filler, laser, IV therapy or GLP-1 weight loss medication. This is often called a Good Faith Exam.
* **Review and co-sign** the records written by injectors and other staff.

Who can approve, and how often records must be reviewed, depends on your state and on each provider's license. SimpleSpa gives you the tools; you set the rules.

## Set up a medical director

{% stepper %}
{% step %}
### Give them a login

In **Users**, add a user with their name (for example Dr Maria Patel) and email. Choose the **Manager** role so they can open any appointment and the Forms page. See [Managing Users](../users/managing-users.md).
{% endstep %}

{% step %}
### Choose them as an approver

On **Forms › Record templates**, press **Choose approvers** in the **Medical approvers** panel and tick them. Set how many days records must be co-signed within (7 by default) and how long a clearance lasts when it has no valid-until date (12 months by default), then press **Save**.

Only active users who can open the location are listed. If someone is missing, check in **Users** that they're active and have access to this location.
{% endstep %}

{% step %}
### Add the clearance template

Press **Add medical clearance template** in the same panel. It is linked to your injectable, laser, IV and weight loss services. Check the services under the template and add or remove any.
{% endstep %}

{% step %}
### Choose which records need a co-signature

Tick **Needs medical co-sign** under each record template that needs review, for example the **Injectables chart**.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Approvers are set for each location. Only approvers can sign clearances and co-sign records. Anything an approver signs themselves doesn't need a co-signature.
{% endhint %}

If an approver is deactivated or loses access to the location, the panel names them in amber. Press **Save** to take them off the list, and choose someone else if you need to.

## Medical clearance (Good Faith Exam)

The **Medical clearance (GFE)** template records the exam date, history and findings, the treatments the client is **cleared for** (neurotoxin, dermal filler, laser and energy, IV therapy and vitamin injections, GLP-1 weight loss medication, peels and microneedling, and others), contraindications, and **Valid until**.

Services linked to the clearance template need a current clearance. On those appointments, the records card shows:

* **Cleared** for the treatment until the valid-until date, and who cleared the client, or
* a warning when there is **no medical clearance** on file, when it has **expired**, or when it **doesn't cover** this treatment, with **Start clearance**.

A clearance counts once a medical approver signs it. If another provider or a telehealth service did the exam, staff fill in **Cleared by outside provider** and can then sign it themselves.

A clearance covers the treatments ticked in it; with none ticked, it covers every treatment. It lasts until its **Valid until** date, or for the number of months set in the Medical approvers panel.

## The provider's signature

When an approver presses **Sign & lock** on a medical clearance, or **Co-sign** on a record, a signing window opens. They:

1. Draw their signature with a finger, stylus or mouse.
2. Check their **Name**, choose their **Credentials** (MD, DO, NP, PA, RN, DDS, DMD or Other) and enter their **Licence number**.
3. Press **Sign & lock** (or **Co-sign**).

All three are required. The name, credentials and licence number are filled in from their last signature next time.

The signed record, and its printout, show the drawn signature with the provider's name, credentials, licence number and the date and time, under **Provider signature** or **Medical co-signature**. They are saved with the record and can't be changed afterwards.

A clearance recorded from an **outside provider** is signed by staff without a drawn signature, because the outside provider did the exam.

## Co-signing records

When someone who isn't an approver signs a record on a template marked **Needs medical co-sign**, the record shows **Awaiting medical review**. Once an approver co-signs it, it shows **Co-signed by** their name, with the date, and their signature.

Approvers can co-sign:

* **On the appointment:** press **Co-sign** on the record.
* **On the Forms page:** the **To review** tab lists every record waiting, with who signed it, when it's due and an **Overdue** flag. Press **View** to read a record, **Co-sign** for one, or **Select all** and **Co-sign selected**. One signature is added to each record you co-sign.

Manager and Admin users can see the **To review** list too, but only approvers can co-sign.

### Dashboard reminder

Approvers see a reminder on the dashboard when records are waiting, for example **2 records waiting for your medical co-signature · 1 overdue**, with **Review**. Managers and admins who aren't approvers see it only when records are overdue. Press **×** to hide it until the next day.

### Notifications on the approver's phone

Where SimpleSpa notifications are available for your account, an approver who has turned them on (with the bell at the top of the dashboard) also gets a notification as soon as a record needs their co-signature, for example **Record to co-sign: Brenda N. · Injectables chart · signed by Anna Smith · 3 waiting**. Tapping it opens the **To review** list. The person who signed the record isn't notified.

## Related

* [Visit Records](visit-records.md)
* [Managing Users](../users/managing-users.md)
* [User Roles](../users/user-roles.md)
