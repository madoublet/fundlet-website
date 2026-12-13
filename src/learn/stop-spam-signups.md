---
layout: page.njk
title: How to Stop Spam Campaign and Participant Sign-Ups in Fundlet
description: Block bots from submitting fake campaigns and participants through your Fundlet forms with Cloudflare Turnstile, and clean up any fake sign-ups you already have.
---

## Overview

The campaign onboard form and the participant form are public, so bots can find them. A bot submission creates a fake campaign or participant, and can trigger a "campaign created" or welcome email to a made-up address.

Fundlet supports **Cloudflare Turnstile**, a free check that stops bots without making real people solve puzzles. Once it's set up, both forms reject submissions that don't pass the check.

---

## Before You Start

- You need a free Cloudflare account. You don't need to move your domain to Cloudflare to use Turnstile.
- Know your store's domains, for example `yourstore.com` and `yourstore.myshopify.com`.

---

## Step 1: Create a Turnstile Widget in Cloudflare

1. Sign in to the Cloudflare dashboard and open **Turnstile**.
2. Click **Add widget**.
3. Give it a name, such as "Fundlet forms".
4. Add your store's domains as hostnames.
5. Keep the widget mode on **Managed**.
6. Click **Create**.

Cloudflare shows a **Site Key** and a **Secret Key**. Keep this page open.

---

## Step 2: Add the Keys to Fundlet

1. In the Fundlet app, go to **Settings**.
2. Scroll to the **Bot Protection** section.
3. Paste the site key into **Turnstile Site Key**.
4. Paste the secret key into **Turnstile Secret Key**.
5. Click **Save**.

The secret key isn't shown again after you save. To change it, enter a new one.

---

## Step 3: Test the Forms

1. Open your campaign onboard form and your participant form in a private browser window.
2. Confirm a small Cloudflare check appears near the submit button.
3. Submit a test sign-up and confirm it goes through.

---

## Step 4: Clean Up Fake Campaigns

Campaigns submitted through the onboard form show as **Needs review** in your campaign list, and aren't live until you activate them.

1. In the Fundlet app, go to **Campaigns**.
2. Find the fake campaign and open its actions.
3. Click **Delete campaign** and confirm.

If you're not sure whether a submission is real, click **Archive campaign** instead to hide it from your list without deleting it.

---

## Step 5: Clean Up Fake Participants

1. Open the campaign and click **More actions → Manage Participants**.
2. Select the fake participants.
3. Click **Delete selected**.

---

## Notes

- Turnstile protects the Fundlet onboard and participant forms. It doesn't affect checkout.
- If you'd like help setting this up, [contact us](/contact) and we'll walk you through it.
