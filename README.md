# Drip Theory by Fabee storefront

Next.js 16 (App Router, Cache Components) headless storefront for the Drip Theory by Fabee Shopify store.
Shopify is the source of truth: products, prices, inventory, images, cart and checkout all come from the
Shopify Storefront API, so the team manages everything in the Shopify admin.

## Setup

1. In Shopify admin, install the **Headless** sales channel (or create a custom app with Storefront API access)
   and copy the Storefront API access token. Grant these scopes: `unauthenticated_read_product_listings`,
   `unauthenticated_read_product_inventory`, `unauthenticated_write_checkouts`, `unauthenticated_read_checkouts`,
   `unauthenticated_write_customers` (newsletter).
2. Publish your products to that sales channel.
3. Copy `.env.example` to `.env.local` and fill in `SHOPIFY_STORE_DOMAIN`, `SHOPIFY_STOREFRONT_ACCESS_TOKEN`
   and a random `SHOPIFY_REVALIDATION_SECRET`. On Vercel, connect the **Shopify** integration
   (`vercel integration add shopify`) or add the same env vars in project settings.
4. `npm run dev`

## How the design maps to Shopify

| On the site | In Shopify |
| --- | --- |
| Fragrance family (Floral, Woody…) and "Shop by family" | Product → **Product type** |
| Bag price, stock, "Sold out" | Variant price / inventory |
| "Sample" button | A variant whose title contains "Sample" (e.g. option "Size: Sample") — otherwise it links to the Discovery Set |
| Notes line ("Rose absolute · Saffron · Suede") | Metafield `custom.notes` (single-line text) |
| "No. 07" | Metafield `custom.number` (single-line text) |
| Bottle tint (shown when no photo) | Metafield `custom.tint` (color or hex text) |
| Full formula list | Metafield `custom.ingredients` — JSON `[{"name":"Birch tar oil","role":"Smoky top note"}]` or one `Name \| Role` per line |
| Hero + ingredient panel | Product with handle `ember-theory` (override with `SHOPIFY_FEATURED_PRODUCT_HANDLE`) |
| Discovery Set section | Product with handle `discovery-set` (override with `SHOPIFY_DISCOVERY_SET_HANDLE`); description lines become the bullets |
| Hidden from the site | Product tag `hidden` |

Metafield definitions must have **Storefront access** enabled (Settings → Custom data → Products).

## Instant inventory updates

Catalog data is cached for an hour. To refresh immediately when stock or products change, add webhooks in
Shopify admin → Settings → Notifications → Webhooks (JSON) for *Product creation / update / deletion* and
*Inventory level update*, pointing to:

```
https://<your-domain>/api/revalidate?secret=<SHOPIFY_REVALIDATION_SECRET>
```
# driptheorybyfabee
