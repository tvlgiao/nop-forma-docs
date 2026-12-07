---
layout: default
title: Release notes
permalink: /release-notes/
lead: What's new in each version of Forma for nopCommerce.
---

## 1.1.11

- [Logo for dark mode](/look-and-feel/#the-logo-in-dark-mode): with **Default mode** set to Dark, the dark logo loads
  with the page, since most visitors see it first.
- Product page: the Description, Specifications and info block titles are marked up as headings, so search engines
  and screen readers read the page in order. They look as before.
- Quick view: the quantity and **Add to cart** row stays at the bottom of the quick view on narrow windows too, not
  only on phones.

Updating from 1.1.10: replace the two folders as in [Update to a new version](/getting-started/#update-to-a-new-version);
no new settings.

## 1.1.10

- [Logo for dark mode](/look-and-feel/#the-logo-in-dark-mode): upload a light version of your logo (per store).
  Where dark mode turns a light header, footer or mobile menu dark, Forma shows it instead of the inverted regular
  logo. Leave it empty to keep the inverted logo.
- Forma theme core settings: saving with one store picked in the store scope no longer fails when Default mode, the
  fonts, the page width or the color schemes are not overridden for that store.

Updating from 1.1.9: replace the two folders as in [Update to a new version](/getting-started/#update-to-a-new-version);
the update adds the new setting's texts.

## 1.1.9

- Shop the look: an open product card is no longer covered by the dots that come after it.

Updating from 1.1.8: replace the two folders; no new settings.

## 1.1.8

- Catalog toolbar: the sort, page size and view controls share one compact height, so the toolbar row lines up and
  takes less room.

Updating from 1.1.7: replace the two folders; no new settings.

## 1.1.7

Dark mode, logo width settings and a design review of the live demos:

- Presets renamed after their [live demo stores](/live-demos/): Atelier is now **Home**, Living is **Wear**, Luma is
  **Skin** and Noble is **Jewel**. The update renames the preset saved for each store; nothing else changes. The demo
  stores moved to `nop-forma-wear`, `nop-forma-skin` and `nop-forma-jewel.papathemes.com` (Forma Home stays on
  `nop-forma-demo`); the old `nop-forma-living`, `nop-forma-luma` and `nop-forma-noble` addresses redirect. The
  entries below keep the names used at the time.
- [Dark mode](/look-and-feel/#dark-mode): **Enable dark mode**, **Default mode** (System, Dark, Light) and **Show the
  light/dark switch to visitors**, with a dark palette for every color scheme and preset. Visitors get a sun/moon
  button in the header and a *Theme* row in the mobile menu, and their choice is remembered. The logo is shown
  inverted where dark mode turns a light header or footer dark; a separate dark-mode logo is planned.
- [Logo width](/header-and-menu/#logo-width): **Logo width (px)** and **Logo width on mobile (px)**; the logo keeps its
  shape and the header does not shift while it loads.
- Footer: the "Theme designed by PapaThemes" line is the locale resource `Forma.Footer.DesignedBy`; reword it or set
  it to `-` to hide it, and plugin updates keep your value. See the [FAQ](/faq/#footer).
- Catalog: toolbar selects and view buttons follow the button corner style; list view groups the card buttons;
  filter chips evenly spaced on phones.
- Product page: the estimate shipping popup shows the address fields in a grid and the shipping options as cards;
  availability, SKU and delivery date share one line.
- Cart: the discount and gift card codes each have one combined field and button; each preset has one corner style
  for cards and panels.
- Pages: one spacing scale for headings, lists and tables in topics, blog posts and accordions; the contact page
  card has labelled groups; the login page explains guest checkout and registering; blog comments show an initial,
  the name and the date.

<div class="callout callout--warn">
<p>Dark mode is on after the update and follows each visitor's device, so visitors with a dark device see the dark look. To keep the store light, untick <strong>Enable dark mode</strong>.</p>
</div>

Updating from 1.1.6 or earlier: replace the two folders as in
[Update to a new version](/getting-started/#update-to-a-new-version); the plugin adds its new texts and settings and
renames the preset the first time the store starts.

## 1.1.6

An eighth design review, checked on the four [live demos](/live-demos/), one for each preset:

- Color: every preset's color schemes meet WCAG AA contrast (secondary text, links, stars, sale and error text, field
  borders); a section on another color scheme keeps that scheme's text colors; dark schemes get dark form fields; the
  Configure page [warns](/look-and-feel/#color-schemes) when an accent color is too light for links or count badges.
- Layout: a page header with breadcrumbs on every page; the home page's first section sits right under the header;
  refined type scale, heading weights, fields and buttons.
- Catalog: card and product page pictures share one portrait shape; refreshed swatches, pagination, filter drawer and
  ratings; card names no longer clip the tails of letters; a *Featured* sort; the toolbar stays on one row on tablets
  and the page-size choice follows the filtered results.
- Product: quick view on desktop with a full-height picture column; four related products, without a lone card on
  the last row; the quick search shows old prices struck through.
- Cart and checkout: *Estimated total* until shipping is known, *Free* for free shipping, no tax line when the tax is
  zero; addresses in postal order on the Addresses page, in order details and at the confirm step; empty phone and
  fax lines are hidden.
- Account and pages: more space between the account menu and the page; FAQ questions written as `<details>` show as an
  accordion; the forum search field has a visible border.

Updating from 1.1.5 or earlier: replace the two folders as in
[Update to a new version](/getting-started/#update-to-a-new-version); the plugin adds its new texts the first time the
store starts.

## 1.1.5

Polish from the sixth and seventh review rounds:

- Product page: the wishlist button shows when a product is saved; action buttons in one row; two columns from
  tablet width.
- Catalog and header: one layout switch at 1024 pixels; card names stay at two lines; a side drawer for the menu on
  tablets; Esc closes the More menu.
- Cart and checkout: a new thank-you page; order details and the confirm step aligned; cart drawer totals dim while
  a quantity saves.
- Forms: errors returned by the server are announced and focused; empty password, review and comment fields are
  caught before sending.
- Pages: full empty states for recently viewed, search and compare; the sitemap shows the category tree; the
  store-closed page shows only the notice.
- Admin: the [home sections](/home-page/) list shows each section's status with Hide and Show; out-of-range numbers
  are refused with a message; the preset reads "(modified)" after you change its values.

## 1.1.4

Fixes from a sixth review round:

- Every page: the theme's stylesheets stay in their intended order when nopCommerce bundles them (home carousels,
  login and account pages showed wrongly with bundling on).
- Home sections: hero slides, testimonial photos and brand logos have a picture upload with a preview again.
- Wide screens: page content and the hero's text line up with the header; short rows of related and recently viewed
  products are centred.
- Product page: sharper main pictures on large and high-density screens.
- Add to cart: a failed request shows a message by the button.
- Checkout: the order summary shows the subtotal until the total is known; address errors list one line per field;
  *Checkout as guest* comes first on the checkout login page.
- Cookie notice: a bar along the bottom of the screen in the theme's colours.
- Admin: [Apply preset](/look-and-feel/#presets) asks before it replaces your settings.

## 1.1.3

- **Footer payment icons**: show the payment methods your store takes (Visa, Mastercard, American Express, Discover,
  Diners Club, JCB, Maestro, UnionPay, PayPal, Apple Pay, Google Pay) in the footer's bottom bar. Off until you turn it
  on; see [Look and feel](/look-and-feel/#footer-payment-icons).

## 1.1.2

- Faster pages on phones: the home, category and product pages load only the stylesheets they use; the home page
  fetches fewer pictures before its first picture shows; the store logo comes as a small copy instead of the full upload.
- Without JavaScript, the menu on phones and tablets takes its own scrolling row instead of covering the logo.
- Drop-down arrows follow the text colour, so they show on dark colour schemes.
- Cart drawer: a quantity being typed is kept, and not sent early, when another line updates.

## 1.1.1

Changes from a review by a business analyst, a designer and shoppers:

- Product page: colour swatches work with the keyboard and name the chosen value; one accordion for description,
  specifications, shipping and care; reviews with a summary, *Write a review* and cards; quick view side by side on
  larger screens and as a bottom sheet on phones.
- Catalog and search: cards line up whatever their details; filter chips with *Clear all*; the Back button steps through
  filter, sort and page changes; new setting [Search in product descriptions](/header-and-menu/#search); prices in
  search suggestions.
- Cart, checkout and account: order summary beside the checkout steps; Checkout higher on the phone cart; account
  overview, order cards with status, address cards; show password on register.
- Home and global: compact hero on phones, swipeable testimonials, one focus-ring colour, cleaner 404, blog, contact
  and empty pages.
- Fix: category product sections on the home page include subcategories (when the store shows them).

## 1.1.0

New storefront features, each with its own card on the Forma theme core *Configure* page:

- [Mobile bottom navigation](/header-and-menu/#mobile-bottom-navigation) (Home, Search, Cart, Account) on phones.
  **On by default**: turn it off under *Mobile bottom navigation*.
- [Announcement bar](/header-and-menu/#announcement-bar): up to three messages per store and language. Off by default.
- Cart drawer and cart page: [free-shipping progress](/product-page/#cart-drawer) and a drawer footer with Checkout
  and View cart.
- Product page: [trust row, information blocks](/product-page/#trust-row-and-information-blocks), collapsible
  specifications, [recently viewed products](/product-page/#recently-viewed).
- [Product cards](/product-page/#card-details): manufacturer line, *Sold out* badge, sale badge ("Sale" or "-15%"),
  colour swatches.
- [Product options](/product-page/#product-options): drop-down attributes as buttons.
- Category pages: filters in a drawer on tablets and phones.
- Home page sections: [product carousel](/home-page/#product-grid), [Shop the look](/home-page/#shop-the-look),
  [Trust strip](/home-page/#trust-strip) and [Video](/home-page/#video); a separate hero height on phones.

## 1.0.0

First release of Forma for nopCommerce 5.00.

- Four presets: Atelier, Living, Luma and Noble.
- Typography, layout, button and color scheme settings, with six color schemes, in the Forma theme core plugin.
- Home page built from sections: hero slideshow, product grid, category grid, image with text, rich text, testimonials, logo list and newsletter, each with its own color scheme and padding, and translations per language.
- Mega menu from nopCommerce's Grid menu template, a More menu for long menus, and a side drawer menu on phones.
- Search dialog with nopCommerce's search autocomplete.
- Product cards with a second picture on hover, quick view and quick add.
- Sticky add to cart bar on phones and a cart drawer.
- Settings and home page sections per store in multi-store installations.
- Right-to-left language support.
