> **This project has moved.** Since 7 December 2026 it lives at
> **https://github.com/getpaire/paire-meta-feed**, and the feeds are published at:
>
> - Meta: https://getpaire.github.io/paire-meta-feed/feed.xml
> - Google: https://getpaire.github.io/paire-meta-feed/feed_google.xml
>
> Meta Commerce Manager and all three Google Merchant Center supplemental
> sources were pointed at those addresses on 7 December 2026.
>
> This copy is archived (read-only) and its schedule is switched off, so the
> files at the old `ny1k.github.io` addresses no longer update. It is kept as a
> rollback until at least 6 January 2027. To roll back: unarchive it
> (Settings → General → Danger Zone → Unarchive), switch the workflow back on
> (Actions → Build & publish feed → Enable workflow), run it once, and point
> Meta and Google back at the `ny1k.github.io` addresses.

# Paire Meta feed

This repository replaces the paid **Flexify** Shopify app. Every hour it reads
the product catalog from Shopify (read-only — it cannot change anything in the
store) and publishes an XML file that Meta (Facebook/Instagram) downloads to
decide **which image, gallery and video** each catalog item shows in ads.

**The feed URL** (this is what Commerce Manager points at):

```
https://ny1k.github.io/paire-meta-feed/feed.xml
```

Everything else about a catalog item — title, price, availability, links —
comes from the Shopify "Facebook & Instagram" sales channel, exactly as
before. This feed only wins the image/video attributes, matched to catalog
items by the numeric Shopify variant ID.

---

## Forcing a rebuild right now

The feed rebuilds itself every hour. To rebuild immediately (e.g. after the
merch team changes an image):

1. Open the repository on GitHub → **Actions** tab.
2. Click **Build & publish feed** in the left sidebar.
3. Click the **Run workflow** dropdown (right side) → green **Run workflow**
   button.
4. Wait ~3–5 minutes for the green tick. The feed URL now serves the new XML.
   (Meta itself re-fetches the feed on its own hourly schedule.)

## Changing which image or video a variant uses

All done in Shopify admin — never in this repository.

**Each size gets its own main image (Meta feed).** For every colour, the
sizes — in Shopify's variant order (XS, S, M, …) — take that colour's
images one each:

1. first, any images tagged `meta` for that colour: add the word `meta` as
   its own comma-separated token in the alt text, e.g. `Snow,meta` or
   `Espresso[portrait],meta` (`meta,[global]` = every colourway). Tag
   several to cover several sizes;
2. then the colour's other images, **in media-gallery order** — so dragging
   images into a new order in Shopify decides which size shows which picture.

An image counts for a colour only if its alt text names that colour (the
merch team's convention: comma-separated colour names, `[portrait]` marks a
lifestyle/on-model shot, `[global]` means "applies to every colour" — but a
`[global]` shot of *another* colour never becomes a main image). If a colour
has fewer images than sizes, the leftover sizes reuse its first image (the
`meta` one, if any) — so tag more images for that colour to give every size
its own. Products **without** a colour option rotate through their images
that **have alt text** (any text), `meta`-tagged ones first — an image with an
empty alt (flat lays, packaging) is never sent.

**Fallbacks**, for a colour with no tagged images at all: the legacy variant
metafield `flexify.image_link` (~1,300 variants hold Flexify-era values;
they keep working after Flexify is uninstalled because the data lives in the
store), then a `[global]` image, then — last resort — the variant's own
image. That last resort is usually an untagged flat lay, so every build
**lists those colours in the Actions log under "needs a tag"**: tag an image
for each and the next build picks it up. `flexify.video` sets videos the
same way, comma-separated URLs.

The gallery (`additional_image_link`, the Shops carousel) holds **only
tagged images**: products **with** a Color/Colour option get the images
tagged for that colour or `[global]`; products **without** a colour option
get the images that have alt text. Untagged images never appear — a colour
with a single tagged image gets no extra gallery images. Capped at 20, main
image never duplicated.

Changes take effect at the next hourly rebuild (or force one, above).

## If you see a red ❌ in the Actions tab

A failed run means **the feed simply was not updated** — Meta keeps using the
last good version, so there is no urgent breakage. Click the failed run to see
the log. The common causes:

- **"SAFETY GUARD: only N items generated"** — Shopify returned incomplete
  data (usually a temporary API problem). The run refused to publish a
  near-empty feed on purpose. Re-run it; if it keeps failing, something
  changed in the store.
- **"Could not get an access token"** — the app's credentials were rotated,
  or the app was uninstalled from the store. In the Shopify **Dev Dashboard**
  open the app "Paire Meta feed generator" → **Settings**, copy the current
  **Client ID** and **Client secret**, and paste them into GitHub: repo
  **Settings → Secrets and variables → Actions** → update
  `SHOPIFY_CLIENT_ID` and `SHOPIFY_CLIENT_SECRET`. (If the app was
  uninstalled, reinstall it from the app's Home page first.)
- Anything else: re-run once before investigating; most one-off failures are
  network blips.

## The Google Merchant Center feed

The same build also publishes a **supplemental feed for Google Merchant
Center** (account 288154111):

```
https://ny1k.github.io/paire-meta-feed/feed_google.xml
```

It keeps **one** main image per colour — not the Meta feed's per-size
rotation (meta tag → legacy metafield → first portrait/model shot for the
colour → any image tagged for it → the variant's own image) — and emits
**only** that main image —
no galleries, no custom labels (Google Ads campaigns may use custom labels
for segmentation, so we never touch them), and no link/price/title. Each
variant appears twice, once per Google offer-id scheme
(`shopify_AU_{productId}_{variantId}` for the Shopify app source and
`{productId}_{sku}` for the "Found by Google" crawl source) — whichever
source the feed is attached to ignores the ids it doesn't hold, exactly like
Meta ignores unknown ids.

## Expected warnings in Meta

This feed deliberately covers **more** items than Flexify did (it includes
POS-only products that exist in the Meta catalog, e.g. the three Track Pants
products). A few emitted rows may not match any catalog item — Meta ignores
unknown IDs in supplementary feeds and may log warnings about them. That is
normal and expected.

## Things NOT to touch

- **Do not** commit a `feed.xml` to this repository — it is generated fresh
  each run and published straight to GitHub Pages.
- **Do not** add fields like price, title, availability or `gtin` to the
  feed. Supplementary feeds cannot override price/availability, and the
  store's barcode data is not valid GTINs (Flexify emitting them caused
  ~1,228 warnings). The principle: *emit only the fields we intend to win.*
- **Do not** give the Shopify app any scope beyond `read_products` (scopes
  live on the app version in the Dev Dashboard). The generator refuses to
  run if its access can write to the store.
- The schedule note: GitHub pauses hourly schedules if the repository sees no
  activity for 60 days. Pressing **Run workflow** (or any commit) wakes it up
  again — worth doing after long quiet periods.

## Config knobs (top of `generate_feed.py`)

- `EXCLUDE_TITLE_PATTERN` — products whose title matches are left out of the
  feed entirely (gift cards, outlet, clearance, …).
- `STRICT_VIDEO_COLOUR` — `False` (current): a variant with no colour-matched
  video falls back to the product's videos, like Flexify did. `True`: such
  variants get no video.
- `MIN_ITEMS_GUARD` — refuse to publish a feed smaller than this (1,000).
