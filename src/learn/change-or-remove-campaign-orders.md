---
layout: page.njk
title: How to Add, Reassign, or Remove Orders in a Fundlet Campaign
description: Fix campaign orders from inside Fundlet. Add a missed order, credit an order to a different participant, or take an order out of a campaign's totals.
---

## Overview

Sometimes an order doesn't land where it should. A supporter bought from your regular store instead of the campaign page, typed the wrong participant code, or placed an order that shouldn't count toward the fundraiser at all.

You can fix all three from the campaign dashboard in Fundlet, without editing order tags in Shopify:

- **Add Order to Campaign** counts an existing Shopify order toward the campaign.
- **Change Participant** credits every item on an order to a different participant.
- **Remove Order from Campaign** takes an order out of the campaign's totals and payout.

These actions only change how Fundlet counts the order. The Shopify order itself, including its payment, items and fulfillment, isn't cancelled, refunded or edited.

---

## Before You Start

- Have the order number handy (for example `1001` or `#1001`). You can find it in Shopify under **Orders**.
- To credit a participant, they must already be in the campaign. Add them first under **Manage Participants** if needed.

---

## Step 1: Open the Campaign Dashboard

1. In the Fundlet app, go to **Campaigns**.
2. Open the campaign.
3. Click **More actions** at the top of the page.

The three order actions are in this menu.

---

## Step 2: Add a Missed Order

Use this when a supporter's order isn't showing up in the campaign.

1. Click **More actions → Add Order to Campaign**.
2. Enter the order number in **Order ID**.
3. Optionally, choose who gets credit in **Participant (optional)**.
4. Click **Add Order**.

Fundlet adds its campaign tags to the order, and the order appears in the campaign's order list with updated totals.

### Orders without a participant

If an order in the campaign's order list has no participant, click the **Add Participant** link in its row. The same dialog opens with the order number already filled in.

---

## Step 3: Credit an Order to a Different Participant

Use this when an order was credited to the wrong participant, or the participant code on it was mistyped.

1. Click **More actions → Change Participant**.
2. Enter the order number in **Order ID**.
3. Choose the correct participant in **New participant**.
4. Click **Find Order**.
5. Fundlet shows who the order is credited to now. Check it, then click **Confirm Change**.

Every item on the order moves to the new participant, and both participants' totals are updated. The order's tags in Shopify aren't changed.

---

## Step 4: Remove an Order from the Campaign

Use this when an order shouldn't count toward the fundraiser, such as a test order or an order that belongs to a different campaign.

1. Click **More actions → Remove Order from Campaign**.
2. Enter the order number in **Order ID**.
3. Click **Find Order**.
4. Confirm the order, and the participant it's credited to if there is one, then click **Remove Order**.

Fundlet removes the campaign's tags and order data, so the order no longer counts toward the campaign's totals or payout. If a participant was credited, their totals are recalculated.

Changed your mind? Add the order back with **Add Order to Campaign**.

---

## Step 5: Check the Totals

Go back to the campaign dashboard and confirm:

- The order appears in (or is gone from) the order list as expected.
- The campaign's total sales and payout look right.
- Open **Manage Participants** and check the affected participants' totals.

---

## Notes

- Removing an order from a campaign does not refund or cancel it. Do that in Shopify under **Orders** if you need to.
- Organizers using a [shared dashboard](/learn/share-campaign-dashboard) can credit an order that has no participant. Once saved, only you can change it.
- You can still add orders by editing tags in Shopify. See [Add an Existing Order to a Campaign](/learn/add-existing-order-to-campaign).
- If you'd like help setting this up, [contact us](/contact) and we'll walk you through it.
