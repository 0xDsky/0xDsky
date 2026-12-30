# The Crafty Cookie — unofficial design concept: notes

Taskmarket TSK-G2K125FK. Researched and built 31 December 2026 (Asia/Jakarta).
The demo carries the banner "Unofficial design concept. Not affiliated with The Crafty Cookie.",
a `noindex,nofollow` meta tag, no checkout, and every order button links to the real
Bakesy storefront: https://bakesy.shop/b/the-crafty-cookie

The business was not contacted. No browser check was bypassed: the Bakesy storefront
loaded normally through a plain page fetch on 2026-12-30 20:48 UTC and its full
listing text was readable.

## Sources used

1. **Bakesy storefront** — https://bakesy.shop/b/the-crafty-cookie
   (the URL given in the task; fetched 2026-12-30 20:48 UTC, crawl less than a minute old).
   Source for: every product name, size, and price on the page; the customized
   sugar-cookie pricing ($50/dozen for 3 designs, +$5 for 2 more designs per dozen,
   +$5/dozen complicated designs, +$10 rush under 2 weeks, save $5 on 3+ dozen,
   +4% credit-card payment); deposit/balance policy (non-refundable deposit within
   48 hours or the app deletes the order; balance due 1 week before pickup);
   pickup-only / no delivery ever; pickup typically Friday; not open Saturday;
   and the baker's own bio line ("Mother, wife, Mimi, sugar artist. I love to
   travel and explore, and enjoy outdoors").
2. **WV Living, Best of West Virginia 2025 — Regional Winners** —
   https://wvliving.com/best-of-west-virginia-2025-regional-winners/
   Source for: The Crafty Cookie listed as the Mountain Lakes regional winner for
   Bakery, located in Mount Nebo, with Facebook handle @thecraftycookie72.
   This is also what verifies that Facebook handle belongs to the Mount Nebo business
   and not a same-name bakery elsewhere.
3. **Candace Lately, West Virginia Farmstand Trail Passport** —
   https://www.candacelately.com/2026/06/west-virginia-farmstand-trail-passport.html
   Source for: The Crafty Cookie (Nicholas County) at 435 Riviera Road, Mt. Nebo WV,
   listed among farmstand passport stands. Used only to support the Nicholas County /
   Mount Nebo location; the street address is NOT displayed on the demo (see below).

## Same-name businesses deliberately excluded

Search surfaced several unrelated "Crafty Cookie" businesses — Fairhope, Alabama
(The Crafty Cookie – Fairhope, inside Rae's Kitchen); Birmingham, Alabama
(The Crafty Cookie – Bham); a Florida LLC (THE CRAFTY COOKIE LLC, Merritt Island FL);
and Crafty Cookie Kits (a retail kit brand). None of their products, prices, photos,
or socials were used. Only content tied to Mount Nebo / Nicholas County, WV or to the
task's Bakesy URL appears in the demo.

## Design decisions

- Single self-contained `index.html`: inline CSS/JS, system font stacks, original
  inline SVG illustration (layer cake, cookies, Mountain Lakes scene). No external
  assets, no stock photos, no copied photography — so nothing on the page needs a
  photo licence to demo.
- Palette (cream, deep pine, cherry, butter) and the dashed "piping / stitching"
  borders evoke a farmstand sign and royal-icing piping rather than a generic
  pastel bakery template; the Mountain Lakes award and the baker's own bio line
  anchor the identity in verified facts.
- Menu is filterable by category (Cookies / Celebration cakes / Tiered & sheet /
  Small & sweet). Prices are shown exactly as listed, with "from" where Bakesy says
  "Starting at" and design-dependent notes where Bakesy says so.
- A sugar-cookie estimator implements only the storefront's published add-ons and is
  labelled an estimate; it takes no order and no payment.
- Ordering steps and policy cards restate the storefront's own deposit, balance,
  rush-fee, and pickup rules so expectations are set before ordering.
- Responsive (single column under 900px, stacked cards under 560px), keyboard-focus
  styles, `prefers-reduced-motion` support, aria labels on order links and tabs.

## Assets that would need the business's permission before real use

- The business name and any logo/wordmark (the demo's cookie mark is an original
  generic illustration, not their logo — their actual logo was not copied or seen).
- Any photography of their cakes/cookies (none used; all artwork is original SVG).
- The baker's bio line, quoted from her storefront.
- The Best of West Virginia 2025 winner claim and any WV Living badge artwork
  (the demo states the fact in text only; no badge image was copied).
- The Facebook handle link and the Bakesy storefront link, if this were to become
  an official site rather than a concept.

## Unverified / intentionally omitted

- **Street address**: 435 Riviera Road, Mt. Nebo WV appears in the farmstand listing
  above and in a low-confidence (46%) open-map-data directory listing. Because this
  may be a home kitchen, the demo shows only "Mount Nebo, West Virginia (Nicholas
  County)" and leaves exact pickup details to the order confirmation.
- **Phone number**: a directory listing associates a number with the business at low
  confidence; it was not verified against the storefront or WV Living, so it is not
  shown anywhere in the demo.
- **Instagram**: no Instagram account could be verified as this Mount Nebo business,
  so none is linked. Only the WV Living-verified Facebook handle is used; the URL
  https://www.facebook.com/thecraftycookie72 follows the standard Facebook handle
  pattern from that verified handle.
- **Hours beyond pickup notes**: only "pickup typically Friday" and "not open
  Saturday" are published on the storefront; no other hours are claimed.
- **Flavours, fillings, allergens, serving counts** (other than the wedge cake's
  "approx. 30 servings"), delivery area, and testimonials: not published in the
  sources above, so none were invented. Product descriptions in the demo restate
  only what each Bakesy listing itself says.
- Prices are as listed on 31 December 2026 and may change; the demo says so.

## Files

- `index.html` — the complete demo (self-contained).
- `notes.md` — this file.
- `crafty-cookie-source.zip` — zip of `index.html` + `notes.md`.

## Deployment status

No public link yet. No static-host CLI in this workspace is already authenticated
(no wrangler/netlify config; the `vercel` binary present is not the Vercel CLI),
and per instructions no account was created and nothing was spent. The single
`index.html` can be dropped onto any static host (Netlify Drop, Cloudflare Pages,
GitHub Pages, etc.) and will work as-is; it must stay online 14+ days for the
Taskmarket requirement, so the parent should choose a host that guarantees that.
