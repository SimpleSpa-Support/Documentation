---
description: >-
  Add and edit the users who can log in to your SimpleSpa account, and choose
  where each one can sign in.
icon: users-gear
---

# Managing Users

This page shows you how to add and edit users in SimpleSpa.

With our appointment scheduling software, you can have as many users as you need for free. For example, a front desk user does not count against your staff.

{% hint style="info" %}
Only **Manager** and **Admin** users can add, edit or delete users. Only an **Admin** can give someone the Admin role, or edit or delete an existing Admin user.
{% endhint %}

## Adding a user

Click the add user button, then enter:

* **Name** (optional): shown instead of the email wherever SimpleSpa records who did something, such as signed records and appointment history. Leave it blank to show the email.
* **Email:** what they sign in with.
* **Role:** see [User Roles](user-roles.md) for what each role can do.
* **Password:** choose **Create a temporary password** (recommended) and SimpleSpa creates a strong password and shows it to you once after you save, with **Copy**. Or choose **Set a password myself** and enter one (at least 6 characters).

Two more options:

* **Ask them to choose their own password when they first sign in** (on by default). They use the password you give them once, then choose their own.
* **Email them a welcome message with the temporary password.** The email tells them who added them, gives the temporary password and links to the sign-in page. It is available with a temporary password when they choose their own password at first sign-in.

If you choose **Staff**, **Staff (restricted)** or **Staff (view only)**, also choose the staff member this login belongs to. Staff users only see their own schedule, so the link is required. Each staff member can have only one active login.

## Edit a user

Click the user in your list of users. You can then update the user's name, role, password and login information.

Admins and managers also add or remove a user's 2-step verification mobile numbers here. Users can't remove those numbers themselves. When SimpleSpa support resets a password for you, the user list shows it as reset by **SimpleSpa Support**.

## Staff access: where each user can sign in

On the Users page, **Staff access** sets where each user may sign in:

| Choice                            | What it means                                                 |
| --------------------------------- | ------------------------------------------------------------- |
| **Any device**                    | Sign in from anywhere (the default).                          |
| **Approved devices only**         | A manager approves each new device the first time it is used. |
| **Approved devices, at a branch** | An approved device and your branch network are both needed.   |
| **Branch network only**           | Any device, but only on your branch network.                  |

Devices waiting for approval are listed under Staff access, and managers who have phone notifications turned on get a notification.

## Related

* [User Roles](user-roles.md)
* [Account Security](account-security.md)
* [Staff Login](../staff/staff-login.md)
* [Medical Approvals](../forms/medical-approvals.md)
