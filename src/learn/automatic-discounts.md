---
layout: page.njk
title: How to Use Shopify Automatic Discounts with Your Fundlet Fundraiser
description: Stop store sales and automatic discounts from replacing the Fundlet tracking code at checkout by letting the discounts combine, or by keeping fundraiser products out of the sale.
---

## Overview

Every Fundlet campaign has a Shopify discount code, named like `FUNDLET_ABCD1234`. It takes 0% off, so it doesn't change any prices. It's there to tag the order for the campaign.

Shopify only applies discounts together when they're set to combine. Fundlet's code isn't set to combine with other discounts, so if your store runs an automatic discount, such as a site-wide sale or "buy 2, get 1 free", Shopify may apply the automatic discount and drop the Fundlet code.

There are two ways to avoid this:

- **Let the discounts combine**, so supporters get your sale and the order is still tagged.
- **Keep fundraiser products out of the sale**, so the two never compete.

---

## Does This Affect My Tracking?

When a supporter shops from the campaign page, Fundlet also tags their cart, so the order is usually still credited even if the code is dropped. The discount code matters most when supporters type the code in at checkout themselves. See [Use Discount Codes](/learn/use-discount-codes).

Fixing the conflict keeps every order tagged the same way and avoids confusion at checkout.

---

## Step 1: Let the Fundlet Code Combine

1. In Shopify, go to **Discounts**.
2. Open the Fundlet discount. It's named **Fundlet Campaign** followed by your campaign's name.
3. In the **Combinations** section, check the types of discounts your sale uses: **Product discounts**, **Order discounts** or **Shipping discounts**.
4. Click **Save**.

---

## Step 2: Let the Automatic Discount Combine

1. In **Discounts**, open your automatic discount.
2. In the **Combinations** section, check **Product discounts**. The Fundlet code is a product discount.
3. Click **Save**.

Both discounts need to allow the combination for Shopify to apply them together.

---

## Alternative: Keep Fundraiser Products Out of the Sale

If the sale shouldn't apply to fundraiser items anyway, skip Steps 1 and 2 and exclude them instead:

- Set the automatic discount to apply to specific collections or products that don't include your fundraiser products.
- Or sell the fundraiser items as separate, unlisted products that only appear on the campaign page. See [Use Unlisted Shopify Products](/learn/unlisted-shopify-products).

---

## Step 3: Test It

1. Open your campaign page and add a fundraiser product to the cart.
2. Go to checkout.
3. Confirm the Fundlet code is listed, along with your automatic discount if you let them combine.
4. Place a test order and check that it appears in the campaign in Fundlet.

---

## Notes

- Each campaign has its own Fundlet discount, so repeat Step 1 for every campaign while the sale runs.
- Pro plans can turn off Fundlet discount codes entirely and track with order tags instead. See [White Label Your Fundraisers](/learn/whitelabel-fundraisers).
- If you'd like help setting this up, [contact us](/contact) and we'll walk you through it.
