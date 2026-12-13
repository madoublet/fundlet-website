---
layout: page.njk
title: How to Set Up Custom Fields in Fundlet
description: Collect additional information alongside purchases — like team names, engravings, or locations — using custom fields on your campaign.
dateModified: 2026-12-13
---

<iframe width="560" height="315" src="https://www.youtube.com/embed/dKLdRiTWAqQ" frameborder="0" allowfullscreen></iframe>

---

## Overview

Custom fields let you capture extra information alongside each purchase — things like a team name, team location, an engraving, or anything else specific to your campaign. You can add up to two custom fields per campaign.

---

## Step 1: Open the Campaign Editor

In the Fundlet app, go to **Campaigns** and open the campaign you want to edit. Scroll down to the **Custom Fields** section.

---

## Step 2: Add Your Fields

For each field, fill in **Field 1 Label** (or **Field 2 Label**). Then choose the field type with **Field 1 Values (optional)**:

- **Open text:** leave the values blank and the supporter can type anything (e.g. "Team Name").
- **Dropdown:** enter a comma-separated list, and the supporter picks one (e.g. `St. Louis, New York, San Diego`).

To show a field only on some products, enter a Shopify product tag in **Field 1 Product Tag (optional)**. Leave it blank to show the field on every product.

---

## Step 3: Choose Where the Field Is Asked

Use **Field 1 Applies To** to decide when supporters answer:

- **Product level:** the field appears in the product popup, and supporters answer it for each item they add. Use this for answers that differ per item, like an engraving or a size.
- **Cart level (Fundlet cart only):** the field is asked once in the Fundlet cart on the campaign page, and the answer is applied to every item in the cart. Use this for answers that are the same for the whole order, like a team name or a pickup location.

A cart-level field ignores the product tag, since it's asked once for the whole cart. It only appears in the Fundlet cart, not your theme's regular cart.

---

## Step 4: Make a Field Required

Check **Field 1 is required** if supporters must answer before buying.

- **Product level:** the supporter can't add the item to the cart until the field is filled in.
- **Cart level:** the supporter can't continue to checkout from the Fundlet cart until the field is filled in.

Required fields are marked with an asterisk. Dropdowns that are required start blank, so supporters have to make a choice.

---

## Step 5: Choose Whether to Remember Values Across Products

There's a **Remember values and pre-fill across products** option. Check this if the same answer applies to multiple products in one shopping session, for example a team name that shouldn't have to be re-entered for every item.

Leave it unchecked if the field is specific to each product, for example an engraving that will be different per item.

---

## Step 6: Save and Test

1. Click **Save**.
2. Visit the campaign page and click a product. Product-level fields appear in the product popup.
3. Add the product to the cart and open the Fundlet cart. Cart-level fields appear there.
4. Place a test order. The answers are saved on each line item of the order, and appear in the campaign's order list and CSV export.
