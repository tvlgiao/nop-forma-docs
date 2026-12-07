---
layout: default
title: Look and feel
permalink: /look-and-feel/
lead: Set Forma's presets, fonts, page width, buttons, color schemes and dark mode, without code.
---

All of these settings are on one page: **Configuration → Local plugins → Forma theme core → Configure**.

{% include figure.html src="admin-configure" alt="The Forma theme core configuration page in the nopCommerce admin: the store scope selector, the Home page sections panel and the Presets panel with Home (modified) selected" caption="The Forma theme core settings page." eager=true %}

Changes show on the storefront as soon as you click **Save**. The page has several **Save** buttons: the one under
*Color schemes* saves Typography, Layout, Buttons and Color schemes; each panel below it (Announcement bar, Mobile
bottom navigation, Footer payment icons, Cart drawer, the product page panels, Product cards, Product options and
Search) has its own **Save** and saves only that panel.

A number outside its range is saved as the nearest limit, except in *Seconds per message* (announcement bar) and
*Number of products* (recently viewed): there Forma shows a message and saves nothing from that panel.

## Presets

A preset is a complete look in one click: fonts, buttons, layout and every color scheme. Forma has four presets: **Home** (the default on a new install), **Wear**, **Skin** and **Jewel**, each named after its [live demo store]({{ '/live-demos/' | relative_url }}).

<div class="callout">
<p>Before 1.1.7 the presets were named Atelier (now Home), Living (now Wear), Luma (now Skin) and Noble (now Jewel). Updating to 1.1.7 renames the preset saved for each store; nothing else changes.</p>
</div>

1. Under **Presets**, choose a preset.
2. Click **Apply preset**.

<div class="callout callout--warn">
<p>Applying a preset replaces your fonts, buttons, layout and every color scheme with the preset's values, and cannot be undone: Forma asks you to confirm first. Note any values you want to keep before you apply one.</p>
</div>

What a preset sets:

- **Typography**: heading font, body font, heading size scale, heading letter spacing and body line height;
- **Layout**: page width and page margin;
- **Buttons**: every button setting;
- **Color schemes**: all six schemes, light and dark colors, and the default color scheme;
- the product cards' **Sale badge** (see [Card details]({{ '/product-page/#card-details' | relative_url }})).

It keeps **Load fonts from Google Fonts**, both logo widths, the logo for dark mode, the three light and dark mode settings, and every other
panel's settings.

Once you change a value the preset set, the list shows the preset as, for example, **Home (modified)**. Apply the
preset again to go back to its values.

In a multi-store installation, applying a preset with a store selected in the store scope gives that store its own
value for every setting in Typography, Layout, Buttons and Color schemes (the ones the preset does not set keep their
current value, now stored for that store). See [Multi-store]({{ '/multi-store/' | relative_url }}).

Each preset on its own [live demo store]({{ '/live-demos/' | relative_url }}):

{% include figure.html src="preset-atelier" alt="The Forma Home demo with the Home preset: Playfair Display headings, square dark buttons in capitals on a warm light background" caption="**Home** (the default), on Forma Home: Playfair Display and Source Sans 3, square buttons, warm light schemes." %}

{% include figure.html src="preset-living" alt="The Forma Wear demo with the Wear preset: Cormorant headings, slightly rounded buttons in capitals on a near-white background" caption="**Wear**, on Forma Wear: Cormorant and DM Sans, slightly rounded buttons, near-white light schemes." %}

{% include figure.html src="preset-luma" alt="The Forma Skin demo with the Skin preset: Lora headings, pill-shaped buttons in sentence case on a soft pink-white background" caption="**Skin**, on Forma Skin: Lora and DM Sans, pill buttons, soft light schemes." %}

{% include figure.html src="preset-noble" alt="The Forma Jewel demo with the Jewel preset: DM Serif Display headings in white on a dark header and dark text box" caption="**Jewel**, on Forma Jewel: DM Serif Display and Manrope, square buttons, dark schemes. Upload a light version of your logo for its dark header." %}

## Typography

| Setting | What it does |
| --- | --- |
| Heading font | Font family for headings. The list holds 18 Google Fonts families: Playfair Display, Cormorant, Cormorant Garamond, Lora, DM Serif Display, Libre Baskerville, EB Garamond, Fraunces, Merriweather, Source Sans 3, DM Sans, Manrope, Inter, Jost, Work Sans, Nunito Sans, Montserrat and Outfit. |
| Body font | Font family for body text, from the same list. |
| Load fonts from Google Fonts | On by default. Untick it when the store must not contact Google (GDPR) or you self-host the fonts. Pages then use the fonts' system fallbacks. |
| Heading letter spacing | In hundredths of an em, from -5 to 10. |
| Body line height | From 1.0 to 2.4. |
| Heading size scale (%) | Makes every heading larger or smaller, from 80 to 150. |

## Layout

| Setting | What it does |
| --- | --- |
| Page width | The maximum content width, in rem or px, for example `90rem` or `1320px`. |
| Page margin (px) | The minimum space at the page edges, from 0 to 80. |
| Logo width (px) | The largest width of the header logo on wide screens. See [Logo width]({{ '/header-and-menu/#logo-width' | relative_url }}). |
| Logo width on mobile (px) | The same on phones and tablets. |
| Logo for dark mode | A light version of your logo, shown where dark mode turns the header, mobile menu or footer dark. See [The logo in dark mode](#the-logo-in-dark-mode). |

## Buttons

| Setting | What it does |
| --- | --- |
| Button corner radius (px) | From 0 (square buttons) to 40 (pill buttons). Toolbar selects, view buttons, cards and panels follow it too. |
| Button vertical padding (px) | From 0 to 40. |
| Button horizontal padding (px) | From 0 to 80. |
| Button font size | `sm`, `base` or `md`. |
| Uppercase buttons | Shows button labels in capitals. |
| Button letter spacing | In hundredths of an em, from 0 to 30. |

## Color schemes

Forma has six color schemes. Each scheme has these colors:

- Background
- Surface
- Text
- Secondary text
- Border
- Accent and Accent hover
- Button, Button text and Outline button

Colors are hex values, such as `#1a1a1a`. The presets' schemes meet WCAG AA contrast. If an accent color is too light
(or too dark) for links on the scheme's background, or for the button text on the cart and wishlist count badges, the
Configure page highlights it and shows a warning under the color schemes with the contrast ratio (text needs at least
4.5:1).

**Default color scheme** is the scheme that colors the header, the footer and every page outside the home page sections. Each [home page section]({{ '/home-page/' | relative_url }}) and the [announcement bar]({{ '/header-and-menu/#announcement-bar' | relative_url }}) pick their own scheme.

The schemes are named `scheme-1` to `scheme-6` in every list that offers them. In a multi-store installation, tick
**Override color schemes for this store** to give a store its own schemes.

## Dark mode

**Forma theme core → Configure → Color schemes → Light and dark mode**

From 1.1.7 Forma has a dark look. Each color scheme has a dark palette, and each preset sets its own.

| Setting | What it does |
| --- | --- |
| Enable dark mode | On by default. Turned off, the store is always light: no dark colors, no light/dark switch, and a visitor's earlier choice is ignored. |
| Default mode | The mode visitors see first: **System** (the default) follows the visitor's device setting; **Dark** or **Light** fixes it. |
| Show the light/dark switch to visitors | On by default. Adds a sun/moon button to the header and a *Theme* row to the mobile menu. A visitor's choice is remembered on their device. Turned off, every visitor sees the default mode. |

<div class="callout callout--warn">
<p>With <strong>System</strong> as the default, visitors whose phone or computer is set to dark see the dark look as soon as you update to 1.1.7. To keep the store light, untick <strong>Enable dark mode</strong>.</p>
</div>

### Dark colors

With dark mode on, a **Dark mode** table under the color schemes holds each scheme's dark colors. Change them like
the light ones; applying a preset sets them too. Stores saved before 1.1.7 use their preset's dark palette.

### The logo in dark mode

**Forma theme core → Configure → Layout → Logo for dark mode** (from 1.1.10)

nopCommerce stores one logo, made for a light background. Where dark mode turns a light header, mobile menu or
footer dark, Forma needs a logo that shows on the dark background:

- **Logo for dark mode set**: Forma shows that picture there instead of the regular logo. Upload a light version of
  your logo (for example white text on a transparent background).
- **Left empty**: Forma shows the regular logo inverted (hues kept), as before 1.1.10. Check how it looks; a logo
  with photos or many colors usually needs its own dark version.

Tips:

- Give the dark logo the same shape (width to height) as the regular one, so the header keeps its height when a
  visitor switches mode. Both follow the [logo width]({{ '/header-and-menu/#logo-width' | relative_url }}) settings.
- The picture preview in the admin sits on a white background, so a white logo is hard to see there. Check it on the
  store with the light/dark switch.
- Like the other Forma settings it can differ per store: pick the store in the store scope and tick its override
  box. See [Multi-store]({{ '/multi-store/' | relative_url }}).
- A scheme that is dark in light mode too (for example the Jewel header) shows the regular logo in both modes, so the
  regular logo should suit that header.

## Footer payment icons

**Forma theme core → Configure → Footer payment icons** (off by default)

Tick **Show payment icons**, then under **Icons** tick the methods your store takes: Visa, Mastercard, American
Express, Discover, Diners Club, JCB, Maestro, UnionPay, PayPal, Apple Pay and Google Pay (Visa, Mastercard, American
Express, PayPal, Apple Pay and Google Pay are ticked at first). Click the panel's **Save**. They show as their brand
marks in the footer's bottom bar. nopCommerce cannot tell which cards your payment plugins accept, so pick only the
ones they really do.

The icons show in the order of the list above.

The icons are from [activemerchant/payment_icons](https://github.com/activemerchant/payment_icons) (MIT licence,
copyright Shopify Inc.); the licence is in `Plugins/Misc.FormaCore/PaymentIcons/LICENSE`. The marks belong to their
owners and show only that your store takes those payment methods.

## Storefront texts

Forma's storefront words are locale resources whose names start with `Forma.`, for example `Forma.Badge.Sale`
(*Sale*), `Forma.Cart.Title` (*Your cart*) and `Forma.Footer.DesignedBy` (*Theme designed by {0}*). Change them under
**Configuration → Languages**: click **Edit** on a language, open **String resources** and search for the name.

<div class="callout callout--warn">
<p>A plugin update writes Forma's resources again, so it resets any <code>Forma.</code> text you reworded, except
<code>Forma.Footer.DesignedBy</code>, which updates keep. Note your changes before you update. See
<a href="{{ '/faq/#can-i-change-or-remove-theme-designed-by-papathemes-in-the-footer' | relative_url }}">the footer credit</a>.</p>
</div>
