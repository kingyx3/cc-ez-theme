# Theme Guide

## 1. Purpose

This repository contains the CCPL storefront theme for
EasyStore. The theme is designed around four goals:

1. Put commercially important collections near the top of the homepage.
2. Make long trading-card product names readable on desktop and mobile.
3. Keep navigation, product data, and merchandising editable through
   EasyStore wherever the platform supports it.
4. Produce a deterministic upload archive that EasyStore can import.

The theme is presentation code. Products, inventory, customers, orders,
collections, navigation records, and installed apps remain managed
by EasyStore.

## 2. What is packaged

The upload builder reads `theme/` but does not copy every file found there. It
ships only supported runtime files from these eight directories:

| Directory | Responsibility | Packaged file types |
|---|---|---|
| `assets/` | Storefront CSS and JavaScript | All runtime asset files |
| `config/` | Published theme settings | JSON |
| `editor_assets/` | Theme-editor copies of storefront assets | All runtime asset files |
| `editor_config/` | Theme-editor settings | JSON |
| `layout/` | Shared HTML document shell | Liquid |
| `sections/` | Configurable page components | Liquid |
| `snippets/` | Reusable rendering fragments | Liquid |
| `templates/` | Route-level templates | Liquid |

The following are intentionally outside `theme/` and never enter the upload
archive:

- `README.md`
- `docs/`
- `.github/`
- `scripts/`
- `tests/`
- coverage output
- local build output
- Git metadata

See [Packaging and deployment](PACKAGING_AND_DEPLOYMENT.md) for the complete
archive contract.

## 3. Rendering architecture

```text
EasyStore data and settings
          |
          v
layout/theme.liquid
          |
          v
route template
          |
          v
configurable sections
          |
          v
reusable snippets
          |
          v
assets + editor_assets
```

### Layout

`layout/theme.liquid` defines the shared page document, loads global assets,
renders EasyStore content hooks, and injects the route content.

The conversion-focused visual layer is loaded from
`assets/conversion-theme.css`. It is deliberately separate from the inherited
base styles so commercial refinements are easier to review and maintain.

### Templates

Templates map EasyStore routes to page-level rendering:

| Template | Route purpose |
|---|---|
| `home.liquid` | Homepage |
| `collection.liquid` | Collection listing |
| `product.liquid` | Product detail |
| `search.liquid` | Search results |
| `cart.liquid` | Cart |
| `list-collections.liquid` | Collection directory |
| `blog.liquid`, `article.liquid` | Editorial content |
| `store-locator.liquid` | Store locations |
| `customers/*` | Customer account routes |
| `404.liquid` | Not-found page |

The homepage template renders EasyStore's dynamic `content_for_index`. The
actual homepage section order is stored in the settings data rather than
hard-coded in `home.liquid`.

### Sections

Sections are configurable page components. Important sections include:

| Section | Purpose |
|---|---|
| `header.liquid` | Announcement, logo, desktop navigation, mobile menu, account/search/cart controls |
| `featured-collection.liquid` | Sales-focused product collection |
| `collection-list.liquid` | Tabbed collection display |
| `image-banner.liquid` | Campaign artwork and call to action |
| `main-product.liquid` | Product details and variants |
| `main-collection.liquid` | Collection grid, sorting, and filters |
| `main-cart.liquid` | Cart contents |
| `footer.liquid` | Social links, contact details, and policy links |

Each configurable section ends with an EasyStore schema block. Keep schema
JSON valid and include exactly one `{% schema %}` / `{% endschema %}` pair when
a schema is present.

### Snippets

Snippets are shared partials. Examples:

- `product-card.liquid` renders products on homepage and collection grids.
- `price.liquid` renders sale and regular prices.
- `search-modal.liquid` renders header search.
- `filters.liquid` and `collection-sorting.liquid` support collection browsing.
- `svg-definitions.liquid` centralizes interface icons. It is a single `case`
  over the whole icon set, so a template that draws one icon many times should
  `{% capture %}` it once and reuse the string rather than including the snippet
  per item - `navigation-browse.liquid` shows the pattern.
- `translation-fallback.liquid` prints a platform translation, or a literal
  fallback when the store has none.
- `low-inventory-notice.liquid` prints the remaining stock when only a few units
  are left, and at every quantity for the configured series.

Use a snippet when the same rendering is needed in several sections or
templates. Use a section when merchants need editor-facing settings or blocks.

## 4. Storefront and editor asset parity

EasyStore maintains separate storefront and editor asset directories. Every
file under `theme/assets/` must have a counterpart with the same relative path
under `theme/editor_assets/`, and vice versa.

When changing a mirrored asset:

1. Edit the storefront file.
2. Apply the identical change to the editor copy.
3. Confirm the files match.
4. Run theme validation.

Example:

```bash
cmp -s \
  theme/assets/conversion-theme.css \
  theme/editor_assets/conversion-theme.css
```

The validator rejects missing counterparts because a storefront/editor mismatch
can make preview behavior differ from the published theme. The validator only
compares file *names*; `tests/theme/test_theme_asset_delivery.py` compares the bytes,
which is the drift that actually matters - a merchant styling a page in the
editor that the shopper never sees.

## 5. What the storefront sends on every page

A section's HTML is re-sent with every page view and cached by nothing, so code
that belongs to the theme rather than to a merchant setting belongs in
`assets/`, where the browser caches it once. Section-level `<style>` and
`<script>` blocks are for values Liquid has to render - a colour setting, a
translated string, a customer's own data - and nothing else.

`tests/theme/test_theme_asset_delivery.py` pins the rules that keep this cheap:

- `sections/header.liquid` renders on every page. Its behaviour lives in
  `assets/header.js` (sticky bar, disclosure menus) and
  `assets/referral-notification.js`, which reads the three Liquid values it
  needs from a `window.referralNotificationConfig` object. Its static styling
  lives in `assets/section-header.css` and
  `assets/component-referral-notification.css`.
- Scripts load with `defer`. A blocking `<script src>` anywhere in the document
  stops the parser; nothing this theme ships needs to run during parse except
  `snippets/login-redirect-boot.liquid`, which is inline and documents why.
- `layout/theme.liquid` preconnects to `code.jquery.com` before requesting from
  it, and preloads the two stylesheets that have to stay linked at the end of
  the body (`compact-spacing.css` and `card-navigation-polish.css`) so the
  cascade keeps its order without the page reflowing after it paints.
- A product grid marks its first row `card_image_eager` so the largest
  contentful paint is not a lazily loaded image. `product-card.liquid` lowers
  the flag again on the way out, because `include` shares one scope.
- A product card's hover image is shipped as a 1px placeholder with its real
  source in `data-hover-src` / `data-hover-srcset`.
  `assets/product-card-hover-image.js` swaps it in on the first desktop hover.
  `loading="lazy"` alone still downloads it with its card, which doubled a
  grid's image bytes (phones included, where it is never shown).
- Any image slot that can hold a merchant upload asks for a size with
  `img_url` and a `srcset`; never print `article.image.src` or a setting's raw
  URL into a large slot. `image-banner`, `image-with-text`, `slider` and
  `video` have an `eager_image` setting for the section at the top of a page, which swaps
  `loading="lazy"` for `eager` + `fetchpriority="high"` so the LCP image is not
  deferred. Leave it off for every other section. A slider slide with a
  separate mobile image stays lazy: both images render, CSS hides one, and an
  eager image is fetched even when hidden.
- No stylesheet is sent twice. Before adding rules to a page-specific
  stylesheet, check whether `base.css` or the template's other stylesheets
  already carry them.

## 6. Homepage merchandising

Homepage order is controlled by `content_for_index` in:

- `theme/config/settings_data.json`
- `theme/editor_config/settings_data.json`

The default order is:

1. Secret Lair x Marvel banner
2. Best Sellers
3. [Pre-order] Nauctis: The Sunken Realm
4. Star Trek Collection
5. Reality Fracture
6. The Hobbit Collection
7. Secrets of Strixhaven

The Marvel Collection section stays defined in settings data but is not in
`content_for_index`, so it does not render on the homepage.

### Secret Lair x Marvel banner

- Section type: `image-with-text`, id `1796341780931`
- Image: `https://cdn.store-assets.com/s/1441746/f/18363331.jpg`
  (1930 x 1287), half width, on the left
- Copy: "Secret Lair × Marvel", "Doomsday is here.", and a line offering three
  drops or all six in one bundle, set as inline-styled HTML in `rich_text`.
  Subtitle and title are empty.
- Colours: background `#04150B`, text `#EAF3E2`
- Button: `Pre-order now`, linking to `/collections/secret-lair`
- `eager_image` is on: the banner image is the first thing on the page, so it is
  the one image fetched first
- The banner was changed in the EasyStore theme editor on 17 Dec 2026,
  replacing the Secret Lair x Dune banner, and copied into the repo so a deploy
  does not put the Dune banner back. When the banner is changed in the editor
  again, copy its settings into both settings files.

### Best Sellers

- Section type: `featured-collection`
- Default title: `Best Sellers`
- Default collection: `feature-on-homepage`
- Default display: 6 products, 3 per desktop row
- Homepage quick add: disabled

### [Pre-order] Nauctis: The Sunken Realm

- Section type: `featured-collection`
- Default title: `Nauctis: The Sunken Realm`
- Default eyebrow: `PRE-ORDERS OPEN`
- Default collection: `nauctis-the-sunken-realm`
- Default display: 3 products, 3 per desktop row
- Homepage quick add: disabled

### Star Trek Collection

- Section type: `featured-collection`
- Default title: `Star Trek Collection`
- Default collection: `star-trek`
- Default display: 3 products, 3 per desktop row
- Homepage quick add: disabled

### Reality Fracture

- Section type: `featured-collection`
- Default title: `Reality Fracture`
- Default collection: `reality-fracture`
- Default display: 3 products, 3 per desktop row
- Homepage quick add: disabled

### The Hobbit Collection

- Section type: `featured-collection`
- Default title: `The Hobbit Collection`
- Default collection: `the-hobbit`
- Default display: 3 products, 3 per desktop row
- Homepage quick add: disabled

### Marvel Collection

- Section type: `featured-collection`
- Default title: `Marvel Collection`
- Default collection: `marvel-super-heroes`
- Default display: 3 products, 3 per desktop row
- Homepage quick add: disabled

### Secrets of Strixhaven

- Section type: `featured-collection`
- Default title: `Secrets of Strixhaven`
- Default collection: `secrets-of-strixhaven`
- Default display: 3 products, 3 per desktop row
- Homepage quick add: disabled

### Editing the homepage in EasyStore

Use the theme customizer to:

- reorder sections;
- change collection assignments;
- edit eyebrow, title, and supporting text;
- change accent colors;
- adjust product count and desktop columns;
- enable or disable mobile swiping;
- add or remove optional campaign sections.

The section chooses which collection to render. Product membership and product
ordering remain collection responsibilities in EasyStore.

## 7. Product cards

`snippets/product-card.liquid` is the shared product-card renderer. It supports:

- primary and secondary product images;
- sale and sold-out badges;
- title and price;
- optional quick add outside homepage featured collections;
- variant thumbnails;
- a remaining-stock notice when five or fewer units are left;
- a view-details call to action.

Product titles are allowed to use the full card width and wrap safely. Variant
thumbnails belong below the primary information rather than competing with the
title for horizontal space.

Homepage featured collections use one section-level spacing margin only. The
conversion stylesheet keeps their heading gap, grid row gap, card padding, and
minimum information height compact on desktop and mobile; avoid adding a
second `spaced-section` class inside the section wrapper.

When changing card layout, test:

- a short title;
- a long title with punctuation;
- a long unbroken token;
- sale pricing;
- sold-out products;
- products with and without variant thumbnails;
- products with one, five, and six units left, and with untracked stock;
- two-column mobile grids;
- three-, four-, and five-column desktop grids.

Avoid single-line truncation for product titles unless a deliberate design
decision is documented. Trading-card product names commonly contain set,
language, configuration, and edition information that customers need before
opening the product.

## 8. Header and announcement

The header settings include:

- primary and alternate logos;
- logo alignment and size;
- sticky-header behavior;
- header colors;
- announcement visibility;
- announcement message, link, background, and text color.

The announcement hover and keyboard-focus state preserves the configured text
color. Do not reintroduce a generic link-hover color on the dark announcement
background.

### Navigation data

The desktop header and mobile drawer expose a Browse dropdown followed by seven
top-level destinations in a fixed order. They are defined once in
`snippets/navigation-top-links.liquid`, which `header.liquid` includes for both
the desktop and mobile menus:

1. Browse (EasyStore product collection hierarchy)
2. Marvel Collection (`/collections/marvel-collection`)
3. Japanese MTG (`/collections/japanese-mtg`)
4. Nauctis (`/collections/nauctis-the-sunken-realm`)
5. Star Trek (`/collections/star-trek`)
6. Secret Lair (`/collections/secret-lair`)
7. Pokemon TCG (`/collections/pokemon`)
8. About Us (`/pages/about-us`)

About Us is pushed to the right edge of the desktop navigation area. The
Browse reads `contents.catalog.links` and renders up to three collection levels
from EasyStore's product catalog hierarchy. On desktop, hovering or focusing a
parent collection opens its child collection flyout; mobile retains nested
drill-down navigation. The six fixed collection shortcuts remain direct
EasyStore links.

The theme controls:

- visual treatment;
- a single-row desktop layout with the logo directly before navigation;
- mobile drawer behavior;
- the Browse dropdown backed by EasyStore navigation records;
- the fixed collection shortcut destinations.

## 9. Product taxonomy

Recommended classification for sealed MTG products:

| Dimension | Recommended EasyStore model |
|---|---|
| Set or release | Primary collection |
| Major product type | Cross-set collection |
| Language | Variant or filter attribute |
| Edition/configuration | Variant or tag |
| Preorder/availability | Operational tag or product state |
| Best seller/new release | Curated collection |

A product can belong to both its set collection and its product-type
collection. Tags are useful for search, administration, reporting, and
filtering, but EasyStore does not directly expose tags as standard navigation
destinations.

Keep product-type collections for the few categories customers actively browse,
such as Collector Booster Boxes, Play Booster Boxes, Bundles, and Booster
Packs. Use tags for narrower operational detail.

## 10. Remaining stock and out-of-stock interest

`snippets/low-inventory-notice.liquid` prints "Only N left" once a product is
down to five or fewer units. Cards report the total across the variants a
shopper can buy; the product page, quick view, and the featured-product section
report the selected variant, and `assets/product-form.js` refreshes it when the
shopper picks another variant. Every surface that renders a `<product-form>`
renders the notice inside it, because the script refreshes it through its own
subtree.

The snippet reads `product` directly and never assigns a product-like object to a
variable of its own — not `product`, and not a lookup such as
`products[handle]`. EasyStore does not carry one through an assignment. The
object does not survive it, so the snippet reads a product with no fields at all
— no handle to match the series on, and no variants to count — and the page it
renders afterwards behaves as though the notice should be hidden even where it
has a count to print. Both failures have been seen on this store: a product page
with no notice at all, and cards that shipped "Only 10 left" inside a hidden
span. Objects are read where they are used and only numbers are kept. Objects reach the snippet as
include parameters only, the way `low_inventory_variant` does. The
featured-product section renders `featured_product` rather than `product`, so it
passes the handle to match the series on as a string,
`low_inventory_identity_override`, and its variant as a parameter.

The count is only printed when the platform reports a positive quantity. A
product whose stock is not tracked reports zero or nothing, which is
indistinguishable here from sold out, so no count is claimed for it. Sold-out
products keep their existing badge.

Which variants are counted is decided by the quantity, not by an availability
flag. `available`, `is_available`, and `is_enabled` are read in that order, and
the first one the variant actually carries decides — only that flag, and only an
exact `false` or `0` drops the variant. They are not synonyms, so they are not
merged: reading all three at once and dropping a variant for a false found
anywhere among them emptied every product page on this store, because EasyStore
sends `available` true alongside an `is_enabled` of 0.

A variant is counted when none of the flags is sent: a product
page renders the product EasyStore loads in full, where a variant carries
`available`, while cards render the product objects from a collection, whose
variants do not all carry that field — the card's own variant thumbnails read
`is_enabled`, and EasyStore names the same idea `is_available` on order line
items. Requiring `available` counted nothing for those variants, so cards on the
collection, home, search, and cart pages fell back to the product-level total
or printed nothing while the product page printed a count.

The notice element is always rendered, empty and hidden while there is nothing
to print, and carries `data-low-inventory-remaining`: the stock the snippet
arrived at. A card that printed nothing is otherwise indistinguishable from a
card that was never asked to, and the difference is the whole diagnosis — 0
means the platform sent no stock with that product, while a positive count that
printed nothing means the product was not recognised as one that prints at every
quantity. The threshold lives in one place, the
`low_inventory_threshold` assignment in the snippet, and reaches the script
through `data-low-inventory-threshold`.

One series is exempt from the threshold and prints its count at every quantity,
so those products advertise their stock the whole way down rather than only in
their last five units. That series is Late Night Crackers, sold through
`/collections/late-night-crackers` and merchandised in the header as
Crack-a-Pack. Each episode is a livestream, so its products sell against a
scheduled stream rather than an on-demand release, and a live count is worth
more to a shopper watching it than a notice that appears only in the last five
units. It is configured by the other assignment in the same snippet:

```liquid
{% assign low_inventory_show_all_handle = 'late-night-crackers' %}
```

The value is matched anywhere in the product's handle, and case does not matter
on either side, so the one line covers `late-night-crackers-ep3`, episodes not
streamed yet, and `bundle-late-night-crackers-ep3`, which carries the series
name in the middle of its handle.

The handle is read from the product's link as well as from `product.handle`,
because a card is not given the same product object a product page is: a listing
serializes less of the product, and a card whose product arrived without a handle
read as a product outside the series and went back to the five-unit threshold —
which is how a series product printed its count on its own page and on none of
its cards. Every card links to its product, so the link always spells the handle
out. Only the segment after `/products/` is read, so a link written within a
collection (`/collections/late-night-crackers/products/mtg-hob-cbb-en`) is
matched on the product it points at, never on the collection it was written
through, and a link naming no product is ignored rather than matched whole. The
SKU is read as well, since this theme already identifies a product by either,
as the purchase limits do. Products whose handle does not contain it stay
on the five-unit threshold. Those products render `all` in place of the number in
`data-low-inventory-threshold`, which is how `assets/product-form.js` keeps
printing the count after a variant change. Leaving the value blank puts every
product back on the threshold.

Printing every count is not a licence to invent one: a product whose stock is
untracked or sold out still shows nothing, exactly as it does under the
threshold.

A collection listing does not carry the same product object a product page does,
and EasyStore is not consistent about it: a probe of the landing page found
`late-night-crackers-ep3` serialized without its stock there and with it on a
collection page, the same product on the same store within one run. Half the
cards on a collection page were given a count and half were given nothing.

A card the listing starved looks its product up by handle — the same global
lookup the featured-collection section makes for its collection — which costs no
request and runs while the page renders. It happens only when the listing gave
nothing, and a page may make twenty-four of them: `include` shares one scope, so
the counter is the page's budget rather than each card's, and twenty-four covers
a full collection grid. Cards past the budget print nothing; raising it is one
number in the snippet, and the honest fix for a page that needs far more is
fewer products on it rather than a cap that silently drops the tail.

The handle comes from the product's link, or from `product.handle` where the
listing sent no link — the two are not populated on the same pages, and a card
with neither makes no lookup. `data-low-inventory-source` says which route
produced a count, `listing` or `lookup`, and `data-low-inventory-handle` says
what the card had to look itself up by.

Nothing is invented: a product the lookup cannot find is left as the snippet
rendered it, empty and hidden.

When a card and its product page disagree about a count, paste
`scripts/console/inventory-notice-probe.console.js` into the browser console on the page
showing the cards. For every product on it, the probe prints what the card
printed, what that product's own page prints, the quantities EasyStore reports
for it, and which of the two is at fault: an untracked product, a card that did
not recognise the series, or a card that counted no stock from the product
object it was given.

For out-of-stock products, a free manual alternative is a theme-rendered
WhatsApp interest link containing the product title, selected variant, and
product URL. Automatic restock detection, subscriber storage, consent
management, and outbound notification require a backend or dedicated app and
should not be implemented as unsecured client-side theme code.

## 11. Theme settings

Settings have two mirrored representations:

- `config/settings_schema.json` defines global editor controls.
- `config/settings_data.json` stores default/current values.
- `editor_config/` contains the editor equivalents.

When changing defaults:

1. Keep schema and stored values compatible.
2. Update both config directories.
3. Preserve valid JSON.
4. Do not remove a setting that Liquid still references.
5. Test existing stores where a newly introduced value may be blank.

Prefer safe Liquid fallbacks and CSS custom-property fallbacks for new settings.

## 12. EasyStore content and app hooks

Calls such as `{% app_snippet 'collection/product_top' %}` are integration
points. They allow installed EasyStore apps to inject storefront behavior.

Do not remove app hooks merely because they render nothing in a local source
review. Installed apps own any storefront UI they inject through these hooks.

## 13. Accessibility requirements

When modifying the theme:

- preserve semantic headings;
- keep visible keyboard focus;
- ensure dropdowns remain keyboard-operable;
- retain accessible names on icon-only buttons;
- keep product images supplied with meaningful alternative text;
- maintain sufficient foreground/background contrast;
- do not communicate sale or stock state using color alone;
- test mobile drawer controls and nested disclosures.

Hover behavior must have a corresponding keyboard-focus treatment when it
communicates interaction.

## 14. Safe change recipes

### Add a new stylesheet

1. Add it to `assets/`.
2. Add the identical file to `editor_assets/`.
3. Reference it from the appropriate Liquid file.
4. Run validation and tests.

### Add a new section

1. Create `sections/name.liquid`.
2. Add markup and settings access.
3. Add one valid JSON schema block.
4. Reference only assets and snippets that exist.
5. Add it to settings data only when it should be present by default.

### Add a new snippet

1. Create `snippets/name.liquid`.
2. Include or render it using a literal snippet name.
3. Document expected variables at the top when its inputs are not obvious.

### Change homepage order

1. Update `content_for_index` in both settings-data files.
2. Confirm every referenced section key exists.
3. Only the first homepage section loads its images first: `eager_image` on a
   banner, or `prioritize_initial_images` on a collection. If you move a
   section to the top, move that setting with it, and keep the documented
   order above in sync.

### Change a collection assignment

Update the section's `collection__id` in both settings-data files, or use the
EasyStore theme customizer after upload. The handle must match an existing
EasyStore collection.

## 15. Maintenance checklist

Before opening a pull request:

- [ ] Storefront and editor assets remain mirrored, byte for byte.
- [ ] New behaviour or styling went into `assets/`, not into a section's inline
      `<script>`/`<style>`, and any new `<script src>` carries `defer`.
- [ ] JSON parses successfully.
- [ ] Liquid references point to existing local files.
- [ ] Section schema blocks are valid.
- [ ] Mobile and desktop behavior have both been considered.
- [ ] App hooks needed by installed apps remain present.
- [ ] Theme validation passes.
- [ ] Unit tests pass.
- [ ] The generated ZIP validates.
- [ ] Documentation and repository tooling are absent from the ZIP.

## 16. Known platform boundaries

- Navigation records, collections, products, inventory, and customer data are
  EasyStore data, not theme source.
- The system Catalog menu is generated by EasyStore.
- Product tags are searchable but are not first-class navigation targets.
- A theme cannot securely persist notification subscribers by itself.
- Checkout source is outside normal theme customization. The theme can style
  those fields but cannot add a label to them, so `base.css` keeps the
  placeholder visible for any `.field__input` with no sibling label — otherwise
  a platform-rendered field such as the checkout email input names itself
  nowhere.
- `/account/auth` may be EasyStore's own flow rather than
  `templates/customers/login.liquid`; the one-time-code step there certainly is.
  No theme deploy can change copy on a page the theme does not render. Paste
  `scripts/console/account-copy-check.console.js` into the browser console on the page
  to tell the two apart: it reports whether the theme's own recovery markup is
  present and which rules the published stylesheet contains, so a change that
  does not appear points either at a stale published build or at the store's
  translations.
- Copy the platform renders in that flow can still be overridden at runtime, and
  two overrides ship for it: `account-recovery-copy.js` replaces the promise of
  a reset email, and `account-otp-copy.js` hides the "continue with email
  instead" link — this store signs customers up by mobile number only, so no
  email path is offered anywhere. Both stay text-only: they read `textContent`
  and, at most, hide the control holding it. Neither writes into a field,
  dispatches an event, or removes a node, because theme scripts writing into the
  platform's verification cells are what broke signup with "Customer already
  exists (phone)". Setting the matching store translations makes each override a
  no-op, and it can be deleted at that point.

- EasyStore owns the one-time-code cells and the verification request. Theme
  code must not write values into those cells or dispatch events into them.
  This is intentionally absolute: the widget submits over `fetch`, its handlers
  can change without a theme deploy, and a theme-side submit lock or synthetic
  event count cannot guarantee a single request. The first request can create
  the customer and a second then returns "Customer already exists (phone)".
  Native typing, paste, and browser autofill are left untouched; Android's
  split-autofill limitation remains a platform issue. The read-only
  `scripts/console/otp-widget-capture.console.js` and
  `scripts/console/otp-handler-probe.console.js` probes may inspect the widget, but
  neither is packaged and neither mutates it.
- A store translation can come back empty. A field whose placeholder and
  floating label both read one key then renders with no visible title at all,
  which is how the email field on `/account/details` shipped untitled while
  every neighbouring field kept its label. Route shopper-visible copy through
  `translation-fallback.liquid` with a literal fallback, and write the copy out
  in the template when the platform text is wrong for this store — the password
  recovery paragraph does that because the platform copy promises a reset email
  while this store confirms a mobile OTP.
- Theme validation reduces known packaging and static-reference failures but
  cannot guarantee that third-party apps or future EasyStore platform changes
  will never affect runtime behavior.
