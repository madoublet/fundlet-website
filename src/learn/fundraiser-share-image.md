---
layout: page.njk
title: How to Show Only the Fundraiser Image in Shared Link Previews
description: Stop shared fundraiser links from showing your store's default image next to the campaign image in iMessage, Facebook, and other link previews.
---

## Overview

When someone shares a fundraiser link in iMessage, Facebook, Slack, or a text message, the preview image comes from the page's `og:image` tag. Fundlet adds an `og:image` tag with the campaign's image to every fundraiser page. Your theme also adds one with your store's default social sharing image.

Because the page has two `og:image` tags, some apps show both images side by side (and crop them). Other apps show only the store's default image.

This guide explains how to make fundraiser links show only the campaign's image. The change affects **fundraiser pages only**: your homepage, products, collections, navigation, and other pages keep your store's default sharing image.

---

## What Fundlet Does Automatically

On a fundraiser page with a campaign image, Fundlet:

1. Adds `og:image` tags that use the campaign image.
2. Runs a small script that replaces the theme's `og:image` with the campaign image and removes the duplicate tags.

The script fixes previews from apps that load the page like a browser, such as iMessage. Apps that only read the page's raw HTML never run the script, and that includes Facebook, X, LinkedIn, and Slack. They still see both tags and usually pick the first one, which is your store's default image.

For every app to show the fundraiser image, make the small theme edit below.

---

## Before You Start

- Make sure the campaign has an image set in the Fundlet app. Campaigns without an image keep using your store's default sharing image.
- Edit a **duplicate** of your theme first: go to **Online Store → Themes**, click **⋯ → Duplicate** on your live theme, and make the change on the copy. Publish the copy once you've checked it.

---

## Step 1: Open the Meta Tags Snippet

1. Go to **Online Store → Themes**.
2. On your duplicated theme, click **⋯ → Edit code**.
3. Under **Snippets**, open `meta-tags.liquid`. This is the file name in Dawn and most Online Store 2.0 themes. If your theme doesn't have it, search the theme's code for `og:image` to find the right file.

---

## Step 2: Replace the og:image Block

Find the block that outputs `og:image`. In Dawn it looks like this:

```liquid
{% raw %}{%- if page_image -%}
  <meta property="og:image" content="http:{{ page_image | image_url }}">
  <meta property="og:image:secure_url" content="https:{{ page_image | image_url }}">
  <meta property="og:image:width" content="{{ page_image.width }}">
  <meta property="og:image:height" content="{{ page_image.height }}">
{%- endif -%}{% endraw %}
```

Replace it with:

```liquid
{% raw %}{%- liquid
  assign fundlet_share_image = blank
  if request.page_type == 'metaobject' and metaobject.refcode != blank and metaobject.image != blank
    assign fundlet_share_image = metaobject.image | image_url: width: 1200 | prepend: 'https:'
  endif
-%}

{%- if fundlet_share_image != blank -%}
  <meta property="og:image" content="{{ fundlet_share_image }}">
  <meta property="og:image:secure_url" content="{{ fundlet_share_image }}">
{%- elsif page_image -%}
  <meta property="og:image" content="http:{{ page_image | image_url }}">
  <meta property="og:image:secure_url" content="https:{{ page_image | image_url }}">
  <meta property="og:image:width" content="{{ page_image.width }}">
  <meta property="og:image:height" content="{{ page_image.height }}">
{%- endif -%}{% endraw %}
```

Click **Save**.

If your theme's block looks different, keep the `{% raw %}{%- liquid ... -%}{% endraw %}` part at the top as it is. Then wrap your theme's existing `og:image` lines in the `{% raw %}{%- elsif page_image -%}{% endraw %}` branch.

### What this changes

- **Fundraiser pages with a campaign image:** the theme's `og:image` tags use the campaign image.
- **Fundraiser pages without a campaign image:** they use your store's default sharing image, as before.
- **Every other page:** nothing changes.

---

## Step 3: Check the Preview

1. Preview the duplicated theme, then publish it once you're happy with it.
2. Paste the fundraiser link into [Facebook's Sharing Debugger](https://developers.facebook.com/tools/debug/) and click **Scrape Again**. The preview should show only the campaign image.
3. Apps cache link previews, sometimes for days. To check iMessage right away, add something to the end of the link, such as `?v=2`, so iMessage treats it as a new link.

---

## Notes

- Theme updates and theme switches can replace `meta-tags.liquid`. If the store image comes back after an update, repeat Step 2.
- If you'd like help making this change on your theme, [contact us](/contact) and we'll walk you through it.
