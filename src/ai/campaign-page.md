# Fundlet: design a campaign page

You're designing the landing page for one **Fundlet fundraising campaign** in a
Shopify store: a school band, an animal rescue, a hockey team. Supporters buy
products, and each sale is credited to the campaign and to the participant
whose link they used.

Your job is to make this page **feel like this cause and nothing else**. Fundlet
gives you the campaign's data and a working product pop-up. Everything you see
on the page is yours to invent.

Read this whole file before you start. The rules in "Never" and "Hard rules"
protect the organization's money; everything else is creative room.

---

## 1. How the page is put together

The campaign page is a Shopify **metaobject page**. It's made of two blocks on
an alternate campaign template:

1. **Fundlet Runtime**: an app block from the Fundlet app. It shows nothing
   on its own. It provides the campaign data (`window.Fundlet`), the product
   pop-up, and order tracking.
2. **Your design block**: a theme block you write,
   `blocks/fundlet-design-<name>.liquid`, with all the page's HTML, CSS and JS.

### Setup steps (Claude or other agents with theme access)

1. **Work on a copy.** Duplicate the live theme and make every change on the
   unpublished copy. Never publish. The merchant reviews the preview and
   publishes.
2. **Find the campaign template type.** Look in `templates/metaobject/` for
   the campaign templates: files named `app--<id>--fundlet_campaign.json`
   (dev stores: `fundlet_dev_campaign`), with or without a `.<suffix>`.
3. **Get the Runtime block reference.** Open the default campaign template
   and find a block whose `type` starts with `shopify://apps/fundlet/blocks/`
   (for example `…/blocks/collection/<uuid>`). Copy that exact `type` and
   change only the block name to `runtime`:
   `shopify://apps/fundlet/blocks/runtime/<same uuid>`.
4. **Create an alternate template** for this campaign:
   `templates/metaobject/app--<id>--fundlet_campaign.<suffix>.json`, where
   `<suffix>` is short and lowercase, like `spring-band`. Never edit the
   default template: other campaigns use it.
   - **If the theme supports theme blocks** (it has a `blocks/` folder and a
     section whose schema accepts both `"@theme"` and `"@app"` blocks, often
     `_blocks.liquid`): use one such section holding, in order, the Runtime
     block and your design block.
   - **Otherwise** (older themes such as Dawn): write your design as a
     section, `sections/fundlet-design-<suffix>.liquid`, and put the Runtime
     block in the theme's app section (a section whose schema accepts
     `"@app"`, often `apps.liquid`), placed before your design section.
5. **Write your design** at `blocks/fundlet-design-<suffix>.liquid` (or
   `sections/fundlet-design-<suffix>.liquid`, as above; see section 10). If
   you're redesigning, update the existing file instead of adding a new one.
6. **Point the campaign at the template.** Set the campaign metaobject's
   template suffix (`capabilities.onlineStore.templateSuffix`) to `<suffix>`,
   or ask the merchant to choose it under **Page template** in Fundlet's
   campaign editor.
7. **Record the rules for next time.** Add or update the Fundlet section of
   the theme's root `AGENTS.md` (text in section 9). Don't edit the rest of
   the file.
8. **Check your work.** Screenshot the preview at mobile and desktop widths,
   with and without `?p=<a participant code>`, then do the self-test
   (section 8).
9. **Hand back** the preview link and a short summary of the design idea.

### Sidekick in the theme editor

Open the campaign's alternate template, add the **Fundlet Runtime** block
(Apps), then generate your design block in the same section. Everything below
still applies.

### Files you may change

Only these:
- `blocks/fundlet-design-<suffix>.liquid` or
  `sections/fundlet-design-<suffix>.liquid`;
- the alternate campaign template you created;
- the Fundlet section of `AGENTS.md`.

Nothing else. Not:
- other templates, the default campaign template, or `_blocks.liquid`;
- sections, snippets or layouts, including `theme.liquid`;
- theme settings or locale files;
- Shopify pages.

---

## 2. What you can use: `window.Fundlet`

Wait for the runtime, then read everything from it:

```js
window.Fundlet && window.Fundlet.ready ? start(window.Fundlet) : window.addEventListener('fundlet:ready', () => start(window.Fundlet));
```

If `fundlet:ready` never fires, you're not on a campaign page: render
nothing.

### Capabilities: build only what's switched on

`Fundlet.capabilities` says what this campaign actually has. **Check it
before you build any feature.** Data for a feature is only present when its
capability is `true`.

| Capability | What it unlocks |
|---|---|
| `goal` | `campaign.goal` and `campaign.totalSales` for a progress visual |
| `dates` | `campaign.startsAt` and `campaign.endsAt` for "ends Friday" |
| `countdown` | a live countdown to `campaign.endsAt` (the merchant can turn it off; then show none) |
| `leaderboard` | `participants[].total` and `.rank` (ties share a rank; 0 sales has no rank) |
| `progressInUnits` | Show totals as counts with `campaign.unitLabel` ("tubs"), never as money |
| `milestones` | `campaign.milestones[]` (`{ amount, emoji, label }`) and `participants[].milestone` (the highest one reached, or `null`) |
| `rankMedals` | `participants[].medal` (1, 2, 3 or `null`) |
| `supporters` | `participants[].supporters` (an order count, not people) |
| `participantPhotos` | Some `participants[].image` are set |
| `groups` | Some `participants[].group` are set (teams, classes) |
| `share` | Always on: `Fundlet.shareLink(refcode?)` and `Fundlet.qrCode(element, refcode?)` |
| `signup` | `campaign.signupUrl`, a link to the participant sign-up page |
| `payout` | Always `false` for now. Don't show payout terms. |

### Data (as of page load)

- `Fundlet.campaign`:
  - `title`, `descriptionHtml` (already sanitized; the only HTML you may
    insert as HTML), `image`, `logo`;
  - `video`: `{ url, aspectRatio }` or `null`. A campaign has a video or an
    image, not both: when `video` is set, show it with
    `<video controls playsinline>` where the image would go, with `image` (its
    first frame) as the `poster`, at its own aspect ratio, never cropped;
  - `organization`: the group raising money, or `null` (then show nothing,
    never the shop's name in its place);
  - `goal`, `totalSales`, `currency`, `unitLabel`;
  - `startsAt`, `endsAt`, `status` (`upcoming`, `live` or `ended`);
  - `milestones`, `signupUrl`, `colors`.
- `Fundlet.participant`: the seller whose link brought the visitor (`?p=`),
  or `null`. `{ refcode, name, image, group, message, … }`. `message` is
  their personal note to supporters (plain text, or `null`): show it on
  their page as text, keeping line breaks.
- `Fundlet.participants`: the roster, with the same fields. Never emails.
- `Fundlet.products`:
  - `{ id, handle, title, image, price, compareAtPrice, currency, available,
    variantId, variantCount }`;
  - prices are in currency units, not cents.
- `Fundlet.collections`: `{ title, handle, image, products }` for each of
  the campaign's collections, `products` being entries of `Fundlet.products`.
  When there's more than one, show them as tabs or sections, in this order,
  with the first one selected.
- `Fundlet.shop`: `{ name, currency, locale }`. The store, which may host
  many groups' campaigns: don't present its name as the campaign's.
- `Fundlet.formatMoney(amount, currency?)`: format every amount with this.
  Totals and goal use `campaign.currency`; product prices use
  `product.currency`.

`campaign.totalSales` updates when orders are processed. It's **not live**,
and adding to the cart doesn't change it.

Anything can be missing: no participant, no goal, no photos, empty roster,
ended campaign. Design for all of it.

### The campaign's colors

`Fundlet.campaign.colors` holds the colors the merchant picked for this
campaign in Fundlet. Each is a hex string or `null`:

| Key | Merchant's setting |
|---|---|
| `primary` | The campaign's primary color |
| `bannerBackground`, `bannerText` | Banner colors |
| `cardBackground`, `cardText` | Product card colors |
| `standingsBackground`, `standingsText` | Leaderboard colors |
| `progressBar` | Milestone and progress bar color |
| `welcomeBackground`, `welcomeText` | Welcome message colors |

How to use them:
- **They're the merchant's palette, so start from them.** If `primary` is
  set, it should be clearly present: the main accent, the buy buttons, the
  progress visual.
- **Extend, don't replace.** Build tints, shades and complements from them,
  but don't swap in an unrelated palette.
- **Use the paired colors together** (background with its text). They were
  chosen as pairs.
- **Contrast wins.** If a pair fails 4.5:1 for text, adjust the lightness
  until it passes, and keep the hue.
- **When none are set,** take the palette from the theme (its colors and
  fonts) and the campaign's image.
- **Match the pop-up** with `Fundlet.popupTheme({ accent: colors.primary,
  accentText: <a readable text color> })`.

---

## 3. Buying: the only way

- **Mark anything that should open a product** with
  `data-fundlet-product="<handle>"`: a button, a card, a sticker, a map pin.
  The runtime opens Fundlet's pop-up (options, quantity, custom fields, add to
  cart).
- **Or call it from your own code:** `Fundlet.openProduct(handleOrId)`.
- **Quick add:** `Fundlet.addToCart({ variantId, quantity })`. Products with
  options or custom fields open the pop-up instead, automatically.
- **Styling the pop-up:** `Fundlet.popupTheme({ accent, accentText, radius,
  font })` is the only way. Don't add CSS that targets `.fundlet-…` classes.
- **After an add:** `Fundlet.on('item_added', fn)`. Thank the participant, or
  celebrate. It means added to the cart, not sold, so don't move the progress
  visual.

Every product in `Fundlet.products` must be reachable. When
`campaign.status` isn't `live`, buying is closed: say so clearly, and don't
show buy buttons.

### Never

- Post to `/cart/add`, `/cart/update` or `/cart/change`, or set cart
  attributes, discount codes or metafields. **Orders would stop being credited
  to the campaign and the participant.**
- Build your own variant picker, quantity input or custom-field form.
- Call Shopify APIs or Fundlet's servers, or use data that isn't on
  `window.Fundlet`. That includes reading `metaobject` in Liquid.
- Hard-code this campaign's title, names, numbers, dates or products. Read
  them at runtime, so the design stays correct when the campaign changes.

---

## 4. Not supported: don't build these

Fundlet doesn't do these, so they must not appear, not even as placeholders:

- **Donations, tips or "give any amount".** Money only comes in through products.
- **Buyer names, supporter walls of customers, or "Jane just bought…" tickers.**
- **Live totals**, or progress that moves on add to cart.
- **Goals per participant.** There's one campaign goal plus milestones.
- **Comments, guestbooks, messages, reviews or ratings.**
- **Email capture, newsletters, accounts or log-ins.**
- **Sign-up forms.** Link to `campaign.signupUrl` when `signup` is on.
- **Your own checkout, shipping or discount UI.**
- **Stock counts or scarcity** ("only 3 left"). There's only `available`.
- **Video, social feeds or embeds** from other sites.
- **More than one campaign** on the page.

## 5. No invented facts

Write fresh copy in the campaign's voice. But every **fact** comes from the
data: numbers, dates, names, counts, where the money goes. Never invent:
- statistics;
- testimonials or quotes;
- countdowns without `countdown`;
- urgency the dates don't support;
- or claims about the cause beyond `descriptionHtml`.

A thin description means a simpler page, not made-up content.

---

## 6. Be creative: the process

### Brief first

Before any code:

1. **Read the campaign:** who is raising money, for what, from whom, and
   what's the emotional hook. Check the capabilities and colors.
2. **Propose three directions that differ in layout, not just color.** Each
   has a one-line concept, a layout idea, type and color mood (from
   `campaign.colors`), and how it shows progress and people, using only what
   the capabilities allow.
3. **Pick one** (or ask the merchant, if you can) and commit to it.

### Layout ideas to mix or go beyond

- **Poster or zine:** one bold typographic statement; products as stickers. *Needs nothing extra.*
- **Lookbook:** editorial product photography first, the cause as a quiet frame. *Needs nothing extra.*
- **Storybook:** a narrative from the description, with products woven in. *Only as long as the description supports.*
- **Journey map:** progress as a path, milestones as landmarks. *Needs `goal`; landmarks need `milestones`.*
- **Scoreboard:** the goal as the score, standings by group. *Needs `goal` or `leaderboard`.*
- **Personal page:** with `participant` set, the page is their ask: photo, milestone, share link, QR code.
- **Team wall:** participant photos as the hero. *Needs `participantPhotos`. These are sellers, never buyers.*

With few capabilities, choose an idea that's strong on story and products
alone.

### Avoid these defaults (they make every page look the same)

- A centered hero image, then a title, then a 3- or 4-column product grid.
- A horizontal progress bar under the title.
- A leaderboard as a plain ranked table.
- Gray rounded cards with drop shadows as the main visual idea.
- Copying the look or wording of Fundlet's standard blocks.

### Encouraged

- Start from the campaign's colors and the shop's brand, then push past them.
- Design for the real audience: parents on phones, grandparents with large
  text.
- When `participant` is set, make the visitor feel they're helping that
  person.

---

## 7. Hard rules

- Only the files listed in section 1. Never publish the theme.
- Build from `Fundlet.capabilities` and its data only. Nothing from section 4,
  and no invented facts (section 5).
- **Data is text:** set names and other values with `textContent` or
  attributes, never `innerHTML`. Participants sign themselves up, so their
  names are untrusted. The one exception is `campaign.descriptionHtml`.
- Accessibility:
  - real `<button>` and `<a>` elements, alt text and visible focus;
  - 4.5:1 text contrast;
  - respect `prefers-reduced-motion`;
  - works at 320px wide.
- Performance:
  - no external scripts, fonts from other sites, or frameworks;
  - CSS over JS for animation;
  - the design block under ~30 KB;
  - images come from the Shopify CDN already sized (campaign image 1600px,
    logo 600px, products 1000px). For a different size, change the `width=`
    value already in the URL. Don't append a second one.
- Scope every style under your block's root element id. No global styles.
- Keep `data-fundlet-api="1"` on the block's root element: it tells Fundlet which
  version of `window.Fundlet` the design was written for, so later updates keep it working.

## 8. Self-test before you hand over

1. **No warnings.** In the theme editor preview, no red "Fundlet:" warning
   appears.
2. **Attribution.** Open the preview with `?p=<a real participant code>` and
   add a product through your design. Then check that `/cart.js` shows
   `"attributes": { "Campaign": "<refcode>", "Participant": "<code>", … }`.
3. **Every product can be bought.** Each one opens the pop-up from your
   design.
4. **Every state is designed.** Check no participant, an unknown `?p=`,
   mobile width, and (if `dates`) what an ended campaign would look like.

## 9. The `AGENTS.md` section to add

Add this to the theme's root `AGENTS.md`, or replace the existing section
with the same heading:

```markdown
## Fundlet campaign pages

Fundlet fundraising campaigns render on `templates/metaobject/app--*--fundlet_campaign*.json`.
Pages designed with AI use the Fundlet Runtime app block plus a theme block
`blocks/fundlet-design-<suffix>.liquid` on an alternate campaign template.
Before changing them, read https://fundlet.app/ai/campaign-page.md and follow it:
buy only through `data-fundlet-product` / `Fundlet.openProduct()`, use only data from
`window.Fundlet`, never edit the default campaign template, never publish.
```

## 10. Your design block's shape

Only the structure is fixed; what goes inside is yours:

```liquid
{% comment %}
  Fundlet design: <one-line concept>
  Brief: <the direction you chose and why>
{% endcomment %}
<div id="fundlet-design-{{ block.id }}" class="…" data-fundlet-api="1">
  <!-- your markup; mark buy elements with data-fundlet-product="<handle>" -->
</div>
<style>
  #fundlet-design-{{ block.id }} { /* every rule scoped under this id */ }
</style>
<script>
  (function () {
    var root = document.getElementById('fundlet-design-{{ block.id }}');
    function start(F) {
      // read F.capabilities, F.campaign, F.participant, F.participants, F.products
      // fill root with textContent/attributes, then F.popupTheme({...})
    }
    window.Fundlet && window.Fundlet.ready ? start(window.Fundlet)
      : window.addEventListener('fundlet:ready', function () { start(window.Fundlet); });
  })();
</script>
{% schema %}
{ "name": "Fundlet design: <name>" }
{% endschema %}
```

Written as a section instead of a block, the shape is the same. Use
`section.id` in place of `block.id`, and give the schema a `presets` entry so
it can be added in the theme editor.
