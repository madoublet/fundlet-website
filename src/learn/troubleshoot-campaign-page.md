---
layout: page.njk
title: How to Fix Common Problems with Your Fundlet Campaign Page
description: Fix a fundraiser page that shows a 404 error, products that don't appear, missing variant images, and cart problems on your Shopify campaign page.
---

## Overview

Most campaign page problems come from a handful of causes: a theme change, a product that isn't published, or a block setting. This guide walks through each one.

Work through the section that matches what you're seeing. Each fix only affects the campaign page unless noted.

---

## Step 1: Fix a 404 Error on the Campaign Page

**Symptom:** the campaign link shows a "Page not found" or 404 error.

**Cause:** campaign pages use a **Fundlet Campaign** template in your theme. If you switch themes or install a theme update, the new theme doesn't have that template, so Shopify can't show the page.

**Fix:**

1. In Shopify, go to **Online Store → Themes**.
2. Click **Edit theme** (or **Customize**) on your live theme.
3. In the page selector at the top, choose **Fundlet Campaign**.
4. Click **Create template**, then add the Fundlet blocks again.
5. Click **Save** and reload the campaign link.

See [Set Up Your Storefront](/learn/setup-your-storefront) for the blocks to add. If campaigns use their own templates, recreate those too. See [Create Custom Theme Templates](/learn/create-custom-theme-templates).

### "Customize" is missing

Shopify renamed the **Customize** button to **Edit theme**. It's the same thing.

---

## Step 2: Fix Products That Don't Appear

**Symptom:** the campaign page loads, but some or all products are missing.

Check these in order:

1. **Sales channel:** in Shopify, open the product and confirm it's published to the **Online Store** sales channel. Products that aren't published there don't show on the campaign page.
2. **Collection:** in Fundlet, open the campaign editor and check which collection the campaign uses. Make sure the products are in that collection.
3. **Unlisted products:** unlisted products don't appear in collections by design. Add them to the campaign directly in the campaign editor. See [Use Unlisted Shopify Products](/learn/unlisted-shopify-products).

---

## Step 3: Fix Missing Images in the Product Popup

**Symptom:** some images, such as a size chart or a color photo, show on the regular product page but not in the campaign's product popup.

**Cause:** the popup shows the image assigned to each **variant**, not every image in the product gallery.

**Fix:**

1. In Shopify, open the product.
2. Open each variant and assign the right image to it.
3. Click **Save** and reload the campaign page.

---

## Step 4: Fix Cart Problems After Adding a Product

**Symptom:** items don't show up in the cart right away, or the cart and product popup get out of sync.

**Fix:**

1. Open the campaign template in the theme editor.
2. Click the **Fundlet Collection** block.
3. Check **Reload page on Add to Cart?**. It's on by default and recommended.
4. Click **Save**.

---

## Step 5: Fix a Product Block That Doesn't Work

**Symptom:** the **Fundlet Product** block doesn't appear or work on your own product pages.

**Cause:** the Fundlet Product block needs a modern Shopify theme that supports app blocks. Older themes can't use it.

**Fix:** switch to a current Shopify theme, such as any theme from the Shopify Theme Store built for Online Store 2.0. Then follow [Use an Existing Product Page](/learn/use-existing-product-page).

---

## Notes

- After switching themes, check every campaign link, not just one.
- If some product options can't be selected, the product may have more than 250 variants, which is a Shopify limit. Move some options, like flavors, into [custom fields](/learn/setup-custom-fields) to reduce the variant count.
- If you'd like help fixing your campaign page, [contact us](/contact) and we'll take a look.
