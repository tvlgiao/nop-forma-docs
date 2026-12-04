---
layout: default
title: Look and feel
permalink: /look-and-feel/
lead: Set Forma's presets, fonts, page width, buttons, color schemes and dark mode, without code.
---

All of these settings are on one page: **Configuration → Local plugins → Forma theme core → Configure**.

{% include figure.html src="admin-configure" alt="The Forma theme core configuration page in the nopCommerce admin, with the Presets panel at the top" caption="The Forma theme core settings page." eager=true %}

Changes show on the storefront as soon as you click **Save**.

## Presets

A preset is a complete look in one click: fonts, buttons, layout and every color scheme. Forma has four presets: **Home**, **Wear**, **Skin** and **Jewel**, each named after its [live demo store]({{ '/live-demos/' | relative_url }}).

<div class="callout">
<p>Before 1.1.7 the presets were named Atelier (now Home), Living (now Wear), Luma (now Skin) and Noble (now Jewel). Updating to 1.1.7 renames the preset saved for each store; nothing else changes.</p>
</div>

1. Under **Presets**, choose a preset.
2. Click **Apply preset**.

<div class="callout callout--warn">
<p>Applying a preset replaces your fonts, buttons, layout and every color scheme with the preset's values, and cannot be undone: Forma asks you to confirm first. Note any values you want to keep before you apply one.</p>
</div>

Each preset on its own [live demo store]({{ '/live-demos/' | relative_url }}):

{% include figure.html src="preset-atelier" alt="The Forma Home demo with the Home preset: Playfair Display headings, square dark buttons in capitals on a warm light background" caption="**Home** (the default), on Forma Home: Playfair Display and Source Sans 3, square buttons, warm light schemes." %}

{% include figure.html src="preset-living" alt="The Forma Wear demo with the Wear preset: Cormorant headings, slightly rounded buttons in capitals on a near-white background" caption="**Wear**, on Forma Wear: Cormorant and DM Sans, slightly rounded buttons, cool light schemes." %}

{% include figure.html src="preset-luma" alt="The Forma Skin demo with the Skin preset: Lora headings, pill-shaped buttons in sentence case on a soft pink-white background" caption="**Skin**, on Forma Skin: Lora and DM Sans, pill buttons, soft light schemes." %}

{% include figure.html src="preset-noble" alt="The Forma Jewel demo with the Jewel preset: DM Serif Display headings in white on a dark header and dark text box" caption="**Jewel**, on Forma Jewel: DM Serif Display and Manrope, square buttons, dark schemes. Upload a light version of your logo for its dark header." %}

## Typography

| Setting | What it does |
| --- | --- |
| Heading font | Font family for headings, from the Google Fonts list. |
| Body font | Font family for body text. |
| Load fonts from Google Fonts | Untick it when the store must not contact Google (GDPR) or you self-host the fonts. Pages then use the fonts' system fallbacks. |
| Heading size scale (%) | Makes every heading larger or smaller, from 80 to 150. |
| Heading letter spacing | In hundredths of an em, from -5 to 10. |
| Body line height | From 1.0 to 2.4. |

## Layout

| Setting | What it does |
| --- | --- |
| Page width | The maximum content width, in rem or px, for example `90rem` or `1320px`. |
| Page margin (px) | The minimum space at the page edges, from 0 to 80. |
| Logo width (px) | The largest width of the header logo on wide screens. See [Logo width]({{ '/header-and-menu/#logo-width' | relative_url }}). |
| Logo width on mobile (px) | The same on phones and tablets. |

## Buttons

| Setting | What it does |
| --- | --- |
| Button corner radius (px) | 0 gives square buttons; 40 or more gives pill buttons. |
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

**Default color scheme** is the scheme that colors the header, the footer and every page outside the home page sections. Each [home page section]({{ '/home-page/' | relative_url }}) picks its own scheme.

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

nopCommerce stores one logo, made for a light background. Where dark mode turns a light header, mobile menu or
footer dark, Forma shows the logo inverted (hues kept) so a dark logo stays visible. Check your logo in dark
mode; a logo with photos or many colors may look better with dark mode off. A separate logo for dark mode is planned
for a later version.

## Footer payment icons

**Forma theme core → Configure → Footer payment icons** (off by default)

Tick **Show payment icons** and the methods your store takes: Visa, Mastercard, American Express, Discover, Diners
Club, JCB, Maestro, UnionPay, PayPal, Apple Pay and Google Pay. They show as their brand marks in the footer's bottom
bar. nopCommerce cannot tell which cards your payment plugins accept, so pick only the ones they really do.

The icons are from [activemerchant/payment_icons](https://github.com/activemerchant/payment_icons) (MIT licence,
copyright Shopify Inc.); the licence is in `Plugins/Misc.FormaCore/PaymentIcons/LICENSE`. The marks belong to their
owners and show only that your store takes those payment methods.
