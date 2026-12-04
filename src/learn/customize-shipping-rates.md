---
layout: page.njk
title: How to Customize Shipping Rates for Your Shopify Fundraiser
description: Show fundraiser-only shipping rates like free fundraiser pickup, and hide rates like express shipping, on fundraiser orders — without creating custom products or shipping profiles.
---

<iframe width="560" height="315" src="https://www.youtube.com/embed/tbfjJBw7Vrg" frameborder="0" allowfullscreen></iframe>

---

## Overview

Fundlet can customize the shipping rates supporters see at checkout based on whether an order is a fundraiser order. You can show rates that only apply to fundraisers, such as a free **Fundraiser Pickup** option, and hide rates that don't make sense for fundraisers, such as **Express**.

In a [previous guide](/learn/custom-pricing-and-shipping), we used Shopify shipping profiles to customize rates, which required custom fundraiser products with shipping profiles targeted at them. This approach works for every type of fundraiser and doesn't require any custom products.

---

## Step 1: Add a Fundraiser Shipping Rate in Shopify

1. In your Shopify admin, go to **Settings** and search for **Shipping**.
2. Open **Shipping and delivery** and add a new rate, for example **Fundraiser Pickup**.
3. Make it free with no transit time.
4. Hit **Save**.

At this point every checkout shows the new rate alongside your existing ones (for example, Standard, Express, and Fundraiser Pickup). The next step limits it to fundraiser orders.

---

## Step 2: Enable Fundraising Rates in Fundlet

1. In the Fundlet app, go to **Settings**.
2. Under **Shipping**, enable **Fundraising Rates**.
3. Under **Fundraiser Only Rates**, select **Fundraiser Pickup**. This rate only appears on fundraiser orders.
4. Under the rates to hide on fundraiser orders, select **Express**. This rate is removed from fundraiser checkouts.
5. Hit **Save**.

---

## Step 3: Test It at Checkout

Add an item from your fundraiser to the cart and go to checkout. Because the cart is recognized as a fundraiser order, the shipping options now show **Fundraiser Pickup** and **Standard**, and **Express** is hidden.

Regular, non-fundraiser orders aren't affected: they still see your normal rates and never see Fundraiser Pickup.
