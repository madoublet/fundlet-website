---
layout: page.njk
title: How to Help Supporters Get Back to Your Fundraiser Page
description: Bring supporters back to the campaign page when they wander into your store, or let them shop your whole store while their purchases still count toward the fundraiser.
---

## Overview

Supporters often click away from the campaign page: to your homepage, a collection or a product they found in search. Then they can't find their way back, or they buy something that doesn't count toward the fundraiser.

Fundlet has two blocks for this, depending on what you want:

- **Fundlet Return Dialog:** when a supporter leaves the campaign page, a popup asks if they'd like to return to the fundraiser.
- **Fundlet Shop Site Button:** a button on the campaign page that sends supporters to shop your whole store, with everything they buy still credited to the campaign and participant.

---

## Step 1: Add the Return Dialog

The Return Dialog only appears on pages it's added to, so add it to the pages supporters wander into.

1. In Shopify, go to **Online Store → Themes** and click **Edit theme** (or **Customize**).
2. In the page selector at the top, choose a template, such as **Products → Default product**.
3. Click **Add section**, open the **Apps** tab and choose **Fundlet Return Dialog**.
4. Click **Save**.
5. Repeat for other templates supporters might visit, such as your home page and collection pages.

The dialog never shows on the campaign page itself.

---

## Step 2: Customize the Dialog Text

In the **Fundlet Return Dialog** block settings:

- **Return Text:** the question, for example "Would you like to return to your fundraiser?"
- **Return Button Text:** the button that goes back to the campaign page.
- **Keep Shopping Button Text:** the button that closes the dialog.
- **Show keep shopping?** Uncheck it to show only the return button.

---

## Step 3: Let Supporters Shop the Whole Store (Optional)

If you'd rather let supporters shop everything and still credit the fundraiser, add the **Fundlet Shop Site Button** to the campaign page:

1. Open your campaign template in the theme editor (**Fundlet Campaign** in the page selector).
2. Click **Add section**, open the **Apps** tab and choose **Fundlet Shop Site Button**.
3. Under **Track orders to the campaign**, choose when tracking starts:
   - **When the shopper lands on this page:** tracking starts as soon as they open the campaign page.
   - **When the shopper clicks the button:** tracking starts only if they click the button.
4. Set **Redirect URL** to where the button should go, such as `/` for your homepage or a collection.
5. Change the button **Text** if you like, for example "Shop Our Entire Store".
6. Click **Save**.

Everything the supporter buys afterward counts toward the campaign, and toward the participant if they came from a participant's link. The campaign's discount code and any [fundraiser shipping rates](/learn/customize-shipping-rates) are applied automatically.

To hide the button but still track everyone who lands on the page, uncheck **Show button**.

---

## Step 4: Test It

1. Open the campaign page, then click through to your homepage or a product page.
2. Confirm the return dialog appears, and that its button takes you back to the campaign page.
3. If you added the Shop Site Button, click it, buy an item from elsewhere in the store and check that the order appears in the campaign in Fundlet.

---

## Notes

- The return dialog appears for 15 minutes after a supporter leaves the campaign page, in the same browser tab. After they answer it once, it won't show again.
- For other store items to count toward the fundraiser, leave **Exclude items not directly added from campaign** off on the campaign. See [Choose Which Sales Count](/learn/choose-which-sales-count).
- If you'd like help setting this up, [contact us](/contact) and we'll walk you through it.
