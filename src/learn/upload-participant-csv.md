---
layout: page.njk
title: How to Upload Participants via CSV
description: Quickly add multiple participants to a campaign at once by uploading a CSV file, and send each one a welcome email with their personal link.
dateModified: 2026-12-19
---

<iframe width="560" height="315" src="https://www.youtube.com/embed/jLN3QxupJEM" frameborder="0" allowfullscreen></iframe>

---

## Overview

Instead of adding participants one by one, you can upload a CSV to add everyone at once. The only required column is **Name**. You can also include **Email** and, if you use groups, **Group**.

You can send each participant a welcome email with their personal fundraising link as part of the upload.

---

## Step 1: Prepare Your CSV

At minimum, your CSV needs a Name column. Add an Email column if you want to send welcome emails:

```
name,email
Alex Johnson,alex@example.com
Jordan Smith,jordan@example.com
```

If you use participant groups, add a `group` column and it will be filled in automatically during the upload.

To give participants a personal message for their campaign page, add a `message` column. Messages are plain text only. A message with a link in it is left off, and the participant is still added.

Not sure about the format? Click **Download sample CSV** in the upload dialog to get a template.

---

## Step 2: Upload the CSV

1. In the Fundlet app, go to **Campaigns** and open your campaign.
2. Click **More actions → Manage Participants**.
3. Click **More actions → Upload CSV**.
4. Select your CSV file.

Fundlet shows a preview of the participants it found.

---

## Step 3: Choose Whether to Send Welcome Emails

Check **Send welcome email** to email each participant the same welcome message they'd get if they signed up from the storefront, including their personal link.

- Only rows with an email address get a welcome email. The rest are added without one.
- Welcome emails are capped per day across your whole shop. If the upload has more email addresses than the cap allows, the extra participants are still added but don't get an email.
- If notification emails are turned off in **Settings**, no welcome emails are sent.

You can edit the welcome message in **Settings**.

---

## Step 4: Add Participants

Click **Add Participants** and keep the window open until the upload finishes. Fundlet shows how many participants were added and how many welcome emails were sent.

Each participant's code and referral link are generated automatically as part of the import.

---

## Notes

- Adding one participant by hand? Click **Add Participant** on the **Manage Participants** page. Check **Send welcome email** to email them their link.
- Organizers can also import participants from a [shared campaign dashboard](/learn/share-campaign-dashboard).
- If you'd like help setting this up, [contact us](/contact) and we'll walk you through it.
