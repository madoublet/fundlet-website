---
layout: page.njk
dateModified: 2026-12-20
title: How to Design a Custom Shopify Fundraiser Page with AI (No Code)
description: Click Create theme in Fundlet, describe the look you want, and paste the prompt into Claude or ChatGPT. Save the AI's code as a theme, preview it, and assign it to any campaign.
---

<iframe width="560" height="315" src="https://www.youtube.com/embed/zlc8ULj5Gns" frameborder="0" allowfullscreen></iframe>

---

## Overview

Fundlet's standard blocks give every campaign a clean, familiar page. Sometimes you want something with more personality: a game-day poster for a hockey team, a storybook for an animal rescue, a polished lookbook for a boutique.

With **Create theme**, you describe the feel you want in plain words. Fundlet turns that into a prompt for Claude or ChatGPT, and the AI writes the page for you. You paste the result back into Fundlet, preview it, and assign it to any campaign. You don't write any code.

- It's a **template**, not a one-off page. Each campaign fills it in with its own title, story, image, colors, products and participants.
- Products, the product pop-up, participant tracking, discount codes and checkout keep working exactly as they do now.
- You don't need to connect your AI to your store. You copy a prompt in and paste code back.

This is a **Preview Feature**. Let us know how it works for you.

---

## Before You Start

- Have an account with Claude or ChatGPT. Either one works.
- Make sure your campaign page is already set up in your theme. If not, start with [Set Up Your Storefront](/learn/setup-your-storefront).
- Try it on a duplicate of your theme first if you'd like to experiment without changing your live store.

---

## Step 1: Describe the Look in Fundlet

1. In the Fundlet app, click **Themes** in the left menu, then click **Create theme**.
2. In the box under **What should your campaign pages feel like?**, describe the look. For example: "loud and proud like a game-day poster, in our team colors, with the goal as a giant scoreboard."
3. Not sure where to start? Click one of the sample cards, like **Game-day poster**, **Storybook**, **Journey map**, **Team wall**, **Lookbook** or **Bake-sale zine**, to fill in the box. Edit it however you like.
4. Optionally, choose an **Example campaign**. It gives the AI a feel for your fundraisers. The template still works for every campaign.
5. Click **Copy prompt**.


---

## Step 2: Build the Theme with Claude or ChatGPT

1. Open Claude or ChatGPT and start a new chat.
2. Paste the prompt and send it.
3. The AI replies with three short design directions. Reply with the one you like, or just "go".
4. The AI writes one block of code. Copy all of it.

If you don't like the result, tell the AI what to change ("bigger product photos", "less text at the top") and copy the new version. You can do this as many times as you like.

---

## Step 3: Save and Preview the Theme in Fundlet

1. Back in Fundlet, give your new theme a name, like "Game Day", and paste the AI's code.
2. Fundlet checks the code right away. If it says something is wrong, copy the AI's whole code block again, or tell the AI what Fundlet said.
3. Click **Preview** to see the rendered page on a sample campaign, then click **Save**.

---

## Step 4: Assign the Theme to Campaigns

You can assign a theme in two ways:

- **From the theme's campaign list**: tick every campaign that should use the theme and click **Save**.
- **From a campaign's settings**: open the campaign, choose the theme under **Design Options → Fundlet Theme**, and save.

To change the design later, click **Remix with your AI** on it in **Saved Themes**, then paste the AI's new version with **Replace code**. **Undo last change** puts the previous version back. See [Remix Your Theme with AI](/learn/remix-theme-with-ai).

---

## Step 5: Add the Runtime Block to Your Theme (One Time)

You only do this once. After that, every theme you save works on any campaign.

1. In Fundlet, open **Themes**, and on the **Saved Themes** tab click **Add the Runtime block to my theme**. The theme editor opens on your campaign page template with the **Fundlet Runtime** block added.
2. Remove any other Fundlet blocks from this template, like the Fundlet Collection block. The Fundlet Header block can stay.
3. Click **Save**.

### Block settings

The **Fundlet Runtime** block has a few settings that work with every design:

- **When a shopper clicks a product**: **Show the product pop-up**, **Add it to the cart**, or **Go to the product page**. With **Add it to the cart**, products with several options, or with a required custom field, still open the pop-up so the shopper can choose.
- **Show leaderboard**: shows the leaderboard and participants' sales and rankings. Turn it off to hide them.
- **Show countdown**: shows the countdown to the campaign's end date. Turn it off to hide it.
- **Allow supporter counts**: shows how many orders each participant has.
- **Reload page on Add to Cart?**: on by default, so the cart count is always right after a product is added. Turn it off if your theme updates its cart without a reload, like Shopify's Horizon theme.

The sign-up link follows the campaign's **Show Signup Button** setting, and the discount code is applied automatically when **Use discount codes for tracking** is on in Fundlet's **Settings**.

---

## Step 6: Test It

1. Preview a campaign that uses the design.
2. Click a product and add it to the cart. Check that the cart shows the item.
3. Add `?p=` and a participant code to the end of the page URL, for example `?p=MAYA1`. The page should show that participant, and items added to the cart are credited to them.
4. Go through checkout with a test order and confirm it shows up on the campaign's dashboard.

---

## Notes

- The AI only uses data Fundlet provides: the campaign's title, story, image, colors, goal and dates, its products, and its participants. It won't invent facts like statistics or deadlines, and buying always goes through Fundlet, so orders are credited to the campaign and participant.
- Password-protected campaigns stay hidden until the supporter enters the password. See [Password-Protected Fundraisers](/learn/password-protected-fundraisers).
- If the design shows nothing in the theme editor, a red note in the corner explains why. Usually the pasted code was cut off. Copy it again, or ask the AI to fix it.
- If you switch to a different Shopify theme, repeat Step 5 once on the new theme. Your saved themes and campaign choices stay in Fundlet.
- Designs keep working after Fundlet updates. To pick up new improvements, use **Remix with your AI** on the design.
- For other ways to give campaigns different layouts, see [Create Custom Theme Templates](/learn/create-custom-theme-templates).
- If you'd like help setting this up, [contact us](/contact) and we'll walk you through it.
