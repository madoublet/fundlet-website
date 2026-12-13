---
layout: page.njk
title: How to Customize the Emails Fundlet Sends for Your Fundraisers
description: Edit the emails Fundlet sends when campaigns and participants are created or activated, add your branding, and make sure replies reach your inbox.
---

## Overview

Fundlet sends three emails during a fundraiser:

- **Campaign Created:** sent to the organizer when they sign up a new campaign using the [campaign onboard form](/learn/onboard-campaigns).
- **Participant Created:** the welcome email sent to a participant when they sign up from the campaign page, or when you add them and check **Send welcome email**. It includes their personal fundraising link.
- **Campaign Activated:** an optional email to the organizer when you activate a campaign.

You can change the subject and body of each one, add your logo, and choose where replies go. These templates are shared by every campaign in your store.

For emails sent on a schedule, like a reminder halfway through a campaign, see [Automated Emails](/learn/automated-emails).

---

## Step 1: Set Your Branding and Contact

1. In the Fundlet app, go to **Settings**.
2. In the **Branding** section, choose a branding image. It can be used in emails and on the organizer dashboard.
3. Enter a **Contact Name** and **Contact Email**.

Replies to Fundlet emails go to this **Contact Email**, so use an inbox someone checks.

---

## Step 2: Turn Emails On or Off

In the **Emails** section of **Settings**, check **Send notification emails** to send emails when campaigns and participants sign up.

Uncheck it if you'd rather handle communication yourself. No campaign or participant emails will be sent.

---

## Step 3: Edit the Templates

In the **Emails** section, open **Campaign Created**, **Participant Created** or **Campaign Activated**, then:

1. Edit the subject line.
2. Edit the body. HTML is supported.
3. Click **Variables** to see the placeholders you can use, and click **Preview** to check how the email looks.
4. Click **Save**.

To start over, click **Reset to Defaults**.

### Variables

Variables are replaced with real values when the email is sent:

| Variable | Replaced with |
|---|---|
| `{campaign_name}` | The campaign title |
| `{campaign_start_date}` | The campaign start date, or blank |
| `{campaign_end_date}` | The campaign end date, or blank |
| `{campaign_contact}` | The campaign's contact name, or your shop contact name |
| `{campaign_email}` | The campaign's contact email, or your shop contact email |
| `{campaign_logo}` | The campaign logo image URL (body only) |
| `{shop_name}` | Your shop name |
| `{contact_name}` | Your shop contact name |
| `{contact_email}` | Your shop contact email |
| `{branding_image}` | Your branding image URL (body only) |
| `{link}` | The participant's personal fundraising link |

Image variables go inside an image tag, for example `<img src="{branding_image}">`.

---

## Step 4: Send the Campaign Activated Email

The Campaign Activated email is sent when you activate a campaign, not automatically:

1. Open a draft campaign and click **Activate**.
2. In the **Activate Campaign** dialog, check **Email the campaign organizer**.
3. Enter the **Organizer email**. You can adjust the subject and message for this one send.
4. Click **Activate**.

---

## Step 5: Test It

Add yourself as a participant with your own email address and check **Send welcome email**. Confirm the email arrives, looks right and that replying goes to your **Contact Email**.

---

## Notes

- There's a daily limit on how many emails Fundlet sends for your shop. Large welcome-email uploads beyond the limit are skipped, but the participants are still added.
- Pro plans can remove "Powered by Fundlet" from emails and send from your own domain. See [White Label Your Fundraisers](/learn/whitelabel-fundraisers).
- To send updated links to past supporters for a new season, [duplicate the campaign](/learn/duplicate-campaign), then email participants their new links.
- If you'd like help setting this up, [contact us](/contact) and we'll walk you through it.
