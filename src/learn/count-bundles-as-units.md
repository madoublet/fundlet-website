---
layout: page.njk
title: How to Count Bundles as Multiple Units in Your Shopify Fundraiser
description: Use the Fundlet Units metafield so a 6-pack or case counts as 6 or 12 items toward your unit goal, leaderboard, and per-item payout instead of 1.
---

## Overview

By default, Fundlet counts every item sold as one unit. That's a problem when you sell bundles. If a supporter buys a "6 Flavor" pack of popcorn, the fundraiser only gets credit for 1 item, even though the organization sold 6 bags.

The **Fundlet Units** metafield fixes this. Set it on a product or variant to say how many units one of that item counts as. A 6-pack set to `6` counts as 6 units every time it sells.

The multiplier applies everywhere Fundlet counts items:

- Item totals for the campaign and each participant
- The progress bar and goal, when the campaign measures **Units sold**
- The leaderboard and milestones, when tracking units
- **Per-item payouts:** with a $2-per-item payout, one 6-pack pays $12
- Orders, reports and exports, which show the math, for example `(1×6) 6`

Prices and percent-of-sales payouts aren't affected. They're based on what the supporter paid, not the unit count.

---

## Before You Start

- Fundlet creates the **Fundlet Units** metafield in your store automatically. If you don't see it, open the Fundlet app once so setup can finish.
- Decide how many units each bundle should count as, for example `6` for a 6-pack or `12` for a case.

---

## Step 1: Set Units on a Product

Use this when every variant of the product is the same bundle size.

1. In Shopify, go to **Products** and open the bundle product.
2. Scroll to the **Metafields** section.
3. Find **Fundlet Units** and enter a whole number, such as `6`.
4. Click **Save**.

---

## Step 2: Set Units on a Variant

Use this when variants are different sizes, for example a single bag, a 6-pack and a 12-pack of the same product.

1. Open the product and click the variant, such as **6-pack**.
2. Scroll to the variant's **Metafields** section.
3. Enter the number of units in **Fundlet Units**, such as `6`.
4. Click **Save**, then repeat for the other variants.

A value on a variant overrides the product's value. Leave single-item variants blank, since blank counts as 1.

---

## Step 3: Track Progress in Units (Optional)

To show unit totals on the progress bar:

1. In the Fundlet app, open the campaign and click **More actions → Edit Campaign**.
2. In the **Progress** section, set **Measure progress by** to **Units sold**.
3. Enter a **Unit Goal**, such as `500`.
4. Enter a **Unit Label**, such as `bags`. The storefront shows it as "120 bags".
5. Click **Save**.

See [Choose What Your Progress Bar Tracks](/learn/progress-tracking) for more on progress settings.

---

## Step 4: Test It

1. Place a test order for one bundle from the campaign page.
2. Open the campaign dashboard in Fundlet. The order's items should show the multiplier, for example `(1×6) 6`.
3. Check that the item total, progress bar and participant's total went up by the full unit count.

---

## Notes

- Units must be a whole number of 1 or more. Blank, zero or invalid values count as 1.
- Changing a product's units also changes how past orders of that product are counted, the next time Fundlet recalculates totals. Set units before the fundraiser starts if you can.
- If you use a per-item payout, double-check your payout amount. It's paid per unit, not per bundle. [Payout exceptions](/learn/create-custom-payouts) are paid per unit too.
- To set units on many products at once, use Shopify's bulk editor and add the **Fundlet Units** column.
- If you'd like help setting this up, [contact us](/contact) and we'll walk you through it.
