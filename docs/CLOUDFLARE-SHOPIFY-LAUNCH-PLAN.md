# Launch plan: new site on Cloudflare, Shopify checkout, retire WordPress

_Status: **saved for later**, not started. Written December 24, 2026; recheck prices and payment rules before starting. Replaces the "Deploy to Vercel" steps in the README._

## Decision

**Our own site on Cloudflare, with Shopify Basic running the products, cart and checkout.**

Only one product is live today (Elderberry Ginger, 16 oz, $30), but more are coming (Beauty, Energy, Gut and Mood
blends, skincare, apparel). Customers will want several items in one order, and the owner needs stock counts and
shipping labels. Shopify does that without WordPress to maintain, and the finished design stays as it is.

| | **Shopify Basic, checkout only** | Stripe Payment Links | Keep WooCommerce on shop.yufemi.com |
|---|---|---|---|
| Monthly | $39, or $29 billed yearly | $0 | Bluehost + Divi + upkeep |
| Card fee on $30 | 2.9% + 30¢ = $1.17; 3.5% + 30¢ on premium cards | 2.9% + 30¢ = $1.17 | depends on the payment plugin |
| Mixed cart | Yes | **No**, one link per product | Yes |
| Stock per product | Yes | **No**: can stop after N *checkouts*, not jars | Yes |
| Owner adds products alone | Yes, in Shopify | No, needs a site change each time | Yes, in WordPress |
| Shipping labels | Yes, discounted | No, buy separately | Plugin |
| Subscriptions | App; from a custom site not confirmed | Yes | Paid plugin |
| Shop app | Possible | No | No |

**Stripe is still the fallback** if launch must happen with one product and no monthly fee. Only the Buy buttons
would change later. Shopify Starter ($5), mentioned in the older notes, is no longer offered to new stores.

**How products reach the site:** start with Shopify's Buy Button, which gives a real cart on our pages. When there are
about four or more products, build the product grid from Shopify's data (Storefront API) so anything the owner adds
in Shopify appears by itself. Each product still gets its own page on our site, for Google and AI search.

## Blockers, in order

1. **Health wording and payment approval.** Shopify Payments excludes products making unverified health
   claims (Stripe has a similar rule). "Immune Support Blend" may trigger a review, and future names like "Gut" and
   "Mood" carry the same risk. Ask Shopify in writing about the exact products and labels *before* launch. Using another
   payment provider on Basic adds 2%.
2. **Food licensing, the "Organic" claim and cold shipping** (OUTSTANDING-ISSUES 3, 4, 5). Owner's decisions.
3. **Email.** yufemi.com's mail goes to `mail.yufemi.com`, which is the *same Bluehost server* as the website. Cancelling
   Bluehost ends any @yufemi.com mailbox. Ask the owner which exist. The new site uses hello@yufemi.com, so set it up on
   Google Workspace (or forward it with Cloudflare Email Routing) and move old mail before cancelling.
4. **Accounts belong to the owner:** Cloudflare, Shopify, and the domain (registered at Squarespace, expires May 8, 2027).

## Steps

**Phase 1: Preview (we can do this now, no effect on the live site)**
- Run the `cloudflare-site` skill's `scaffold.py` with `--dir public`; copy the headers from `vercel.json` to `public/_headers`.
- Deploy to a `workers.dev` test address and share it with the owner. Connect GitHub.

**Phase 2: Checkout**
- Owner opens Shopify Basic. Enter the products, stock, a flat cold-shipping rate (US only) and local pickup if wanted.
- Add the Buy Button cart, styled to match, in place of the old-store links in `public/index.html` (four links, plus one in
  the structured data) and the link in `public/llms.txt`.
- Create a page per product (`/shop/elderberry-ginger`) from one template, so adding the next product is quick.
- Import customers and past orders from WooCommerce if worth keeping.
- Ask the owner's accountant about NC sales tax, then switch it on in Shopify.
- Place one real order, buy its label, and refund it.

**Phase 3: Clean up what is live today** (can start any time)
- Remove the $0 "COMING SOON" product, "Service 1", "Hello world!" and the consulting text.

**Phase 4: Switch the domain**
- Export WooCommerce orders, customers and products; take a full Bluehost backup.
- Redirect `/product/elderberry-ginger-sea-moss` to its new page, and `/cart`, `/checkout` and `/my-account` as well as those already in `vercel.json`.
- Follow the skill: record DNS, add the domain to Cloudflare, copy the mail records (`mail` stays **DNS only**), change name
  servers **at Squarespace**, then swap the web records, HTTPS and www.
- Send and receive a test email. Submit the sitemap in Search Console and Bing.

**Phase 5: Retire WordPress**
- After 2 to 4 weeks of real orders, and once email has moved, cancel Bluehost and the Divi and plugin renewals.

## Effort

Phase 1 is short. The schedule depends on the owner: Shopify's answer, the product list, licensing, shipping and email.

## Sources (checked December 24, 2026)

- Stripe: [pricing](https://stripe.com/pricing), [Payment Links](https://docs.stripe.com/payment-links/customize), [restricted businesses](https://stripe.com/legal/restricted-businesses)
- Shopify: [pricing](https://www.shopify.com/pricing), [Starter plan](https://help.shopify.com/en/manual/intro-to-shopify/pricing-plans/plans-features/shopify-starter-plan), [Buy Button](https://help.shopify.com/en/manual/online-sales-channels/buy-button), [Shopify Payments eligibility](https://help.shopify.com/en/manual/payments/shopify-payments/onboarding/eligibility)
