---
layout: default
title: Forma Lite
permalink: /lite/
lead: Install the free Forma Lite theme and set it up.
---

Forma Lite is a free theme for nopCommerce 5.00: one light look, a mega menu with pictures and a home page made of
sections. Live demo: [nop-forma-lite.papathemes.com](https://nop-forma-lite.papathemes.com/).

## Requirements

- nopCommerce **5.00.x**, which runs on .NET 10. Other versions, such as 4.90, do not work.
- Tested on nopCommerce 5.00.1 with PostgreSQL.

The package `FormaLite-nopCommerce-5.00-v1.0.0.zip` holds the theme `Themes/FormaLite` and the plugin
`Plugins/Misc.FormaLite` (system name `Misc.FormaLite`). nopCommerce unpacks both in one upload.

## Install

1. In the admin area, go to **Configuration → Local plugins** and click **Upload plugin or theme**. Choose the ZIP; don't unzip it first.
2. Click **Restart application**. The plugin appears as **Forma Lite theme core**.
3. Click **Install** next to *Forma Lite theme core*, then restart the application again.
4. Go to **Configuration → Settings → General settings**, choose **FormaLite** as *Default store theme* and click **Save**.

<div class="callout">
<p>Installing the plugin also adds <em>Forma Lite theme core</em> to <strong>Configuration → Widgets</strong> and makes it active. Leave it active: it renders the design settings and the home page sections.</p>
</div>

## Settings

Open **Configuration → Local plugins → Forma Lite theme core → Configure**:

- **Look**: six color schemes, Google Fonts (with a switch that stops loading fonts from Google), logo width for computers and phones.
- **Header**: announcement bar with up to three messages, search that can also look in product descriptions.
- **Product cards**: sale badge and card options.
- **Home page**: add, order, hide and edit sections: hero (one slide), products (featured, new, bestsellers or one category), categories, image with text, rich text and newsletter.

The mega menu uses nopCommerce's own menu: give a category menu item the **Grid** template to open a wide panel with the subcategories and their pictures. See [Header and menu](/header-and-menu/).

## What is not in Forma Lite

Dark mode, the other looks, slideshows and product carousels, Shop the look, video, testimonials, logo list and trust
strip sections, quick view and quick add, the cart drawer, search suggestions, recently viewed products, the free
shipping bar, footer payment icons, the bottom tab bar and sticky add to cart on phones, color swatches and a second
picture on product cards.

## Uninstall

Choose another default theme first, then uninstall *Forma Lite theme core* in **Configuration → Local plugins** and
delete it. See [Uninstall](/uninstall/).
