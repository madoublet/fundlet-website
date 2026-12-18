---
layout: page.njk
title: How to Design a Fundraiser Page with Your AI in Fundlet
description: Describe the look you want, paste Fundlet's prompt into Claude or ChatGPT, and get a custom campaign page template that every fundraiser can reuse.
---

<iframe width="560" height="315" src="https://www.youtube.com/embed/xs1Dw0puZ10" frameborder="0" allowfullscreen></iframe>

---

## Overview

Fundlet's standard blocks give every campaign a clean, familiar page. Sometimes you want something with more personality: a game-day poster for a hockey team, a storybook for an animal rescue, a polished lookbook for a boutique.

**Design with Your AI** lets you describe the feel you want in plain words. Fundlet turns that into a prompt for Claude or ChatGPT, and the AI writes the page for you. You paste the result into your theme once, and any campaign can use it.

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

1. In the Fundlet app, click **Design with Your AI** in the left menu.
2. In the box under **What should your campaign pages feel like?**, describe the look. For example: "loud and proud like a game-day poster, in our team colors, with the goal as a giant scoreboard."
3. Not sure where to start? Click one of the sample cards, like **Game-day poster**, **Storybook**, **Journey map**, **Team wall**, **Lookbook** or **Bake-sale zine**, to fill in the box. Edit it however you like.
4. Optionally, choose an **Example campaign**. It gives the AI a feel for your fundraisers. The template still works for every campaign.
5. Click **Copy prompt**.

You can also get here from a campaign: open it, and under **Design Options** click **Design a template with your AI**.

---

## Step 2: Paste the Prompt into Your AI

1. Open Claude or ChatGPT and start a new chat.
2. Paste the prompt and send it.
3. The AI replies with three short design directions. Reply with the one you like, or just "go".
4. The AI writes one block of code. Copy all of it.

If you don't like the result, tell the AI what to change ("bigger product photos", "less text at the top") and copy the new version. You can do this as many times as you like.

---

## Step 3: Create a Template in Your Theme

1. In Shopify, go to **Online Store → Themes → Customize**.
2. In the page menu at the top, open **Metaobjects**, then your Fundlet campaigns.
3. Choose **Create template** and give it a name for this design, like "Game Day".
4. On the new template, click **Add block → Apps** and add **Fundlet Runtime**.
5. Remove any other Fundlet blocks from this template, like the Fundlet Collection block. The Fundlet Header block can stay.
6. Paste the AI's code into the block's **Design code** box.
7. Click **Save**.

The design appears in the theme editor preview right away.

### Block settings

The **Fundlet Runtime** block has a few settings that control how the page behaves:

- **When a shopper clicks a product**: **Show the product pop-up**, **Add it to the cart**, or **Go to the product page**. With **Add it to the cart**, products with several options, or with a required custom field, still open the pop-up so the shopper can choose.
- **Allow participant standings**: lets the design show participants' sales and rankings.
- **Allow supporter counts**: lets the design show how many orders each participant has.
- **Show participant sign-up link**: lets the design link to the participant sign-up form on the campaign page.
- **Automatically add discount code?** and **Reload page on Add to Cart?** work the same as on the Fundlet Collection block.

---

## Step 4: Use the Template on Your Campaigns

1. In Fundlet, open a campaign that should use the design.
2. Under **Design Options**, choose your new template under **Theme Template**.
3. Click **Save**.
4. Do the same for every campaign that should use it.

Each campaign shows the design with its own details. To give a different fundraiser a different look, repeat these steps with a new prompt and a new template.

---

## Step 5: Test It

1. Preview a campaign that uses the template.
2. Click a product and add it to the cart. Check that the cart shows the item.
3. Add `?p=` and a participant code to the end of the page URL, for example `?p=MAYA1`. The page should show that participant, and items added to the cart are credited to them.
4. Go through checkout with a test order and confirm it shows up on the campaign's dashboard.

---

## Notes

- The AI only uses data Fundlet provides: the campaign's title, story, image, colors, goal and dates, its products, and its participants. It won't invent facts like statistics or deadlines, and buying always goes through Fundlet, so orders are credited to the campaign and participant.
- Password-protected campaigns stay hidden until the supporter enters the password. See [Password-Protected Fundraisers](/learn/password-protected-fundraisers).
- If the design shows nothing in the theme editor, a red note in the corner explains why. Usually the pasted code was cut off. Copy it again, or ask the AI to fix it.
- Changing your theme or switching themes can remove the template. If that happens, create it again and paste the same code.
- Templates you made before an update keep working. To pick up new improvements, generate a fresh prompt from **Design with Your AI** and paste the new code.
- For other ways to give campaigns different layouts, see [Create Custom Theme Templates](/learn/create-custom-theme-templates).
- If you'd like help setting this up, [contact us](/contact) and we'll walk you through it.
