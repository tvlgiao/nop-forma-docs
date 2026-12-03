---
layout: default
title: Look and feel
permalink: /look-and-feel/
lead: Set Forma's presets, fonts, page width, buttons and color schemes, without code.
---

All of these settings are on one page: **Configuration → Local plugins → Forma theme core → Configure**.

{% include figure.html src="admin-configure" alt="The Forma theme core configuration page in the nopCommerce admin, with the Presets panel at the top" caption="The Forma theme core settings page." eager=true %}

Changes show on the storefront as soon as you click **Save**.

## Presets

A preset is a complete look in one click: fonts, buttons, layout and every color scheme. Forma has four presets: **Atelier**, **Living**, **Luma** and **Noble**.

1. Under **Presets**, choose a preset.
2. Click **Apply preset**.

<div class="callout callout--warn">
<p>Applying a preset replaces your fonts, buttons, layout and every color scheme with the preset's values, and cannot be undone: Forma asks you to confirm first. Note any values you want to keep before you apply one.</p>
</div>

Each preset on its own [live demo store]({{ '/live-demos/' | relative_url }}):

{% include figure.html src="preset-atelier" alt="The Forma Home demo with the Atelier preset: Playfair Display headings, square dark buttons in capitals on a warm light background" caption="**Atelier** (the default), on Forma Home: Playfair Display and Source Sans 3, square buttons, warm light schemes." %}

{% include figure.html src="preset-living" alt="The Forma Wear demo with the Living preset: Cormorant headings, slightly rounded buttons in capitals on a near-white background" caption="**Living**, on Forma Wear: Cormorant and DM Sans, slightly rounded buttons, cool light schemes." %}

{% include figure.html src="preset-luma" alt="The Forma Skin demo with the Luma preset: Lora headings, pill-shaped buttons in sentence case on a soft pink-white background" caption="**Luma**, on Forma Skin: Lora and DM Sans, pill buttons, soft light schemes." %}

{% include figure.html src="preset-noble" alt="The Forma Jewel demo with the Noble preset: DM Serif Display headings in white on a dark header and dark text box" caption="**Noble**, on Forma Jewel: DM Serif Display and Manrope, square buttons, dark schemes. Upload a light version of your logo for its dark header." %}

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

## Footer payment icons

**Forma theme core → Configure → Footer payment icons** (off by default)

Tick **Show payment icons** and the methods your store takes: Visa, Mastercard, American Express, Discover, Diners
Club, JCB, Maestro, UnionPay, PayPal, Apple Pay and Google Pay. They show as their brand marks in the footer's bottom
bar. nopCommerce cannot tell which cards your payment plugins accept, so pick only the ones they really do.

The icons are from [activemerchant/payment_icons](https://github.com/activemerchant/payment_icons) (MIT licence,
copyright Shopify Inc.); the licence is in `Plugins/Misc.FormaCore/PaymentIcons/LICENSE`. The marks belong to their
owners and show only that your store takes those payment methods.
