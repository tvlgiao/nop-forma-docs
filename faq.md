---
layout: default
title: Frequently asked questions
permalink: /faq/
lead: Quick answers to common questions about Forma.
---

## Setup

### Which nopCommerce versions does Forma support?

nopCommerce 5.00.x. See [Getting started]({{ '/getting-started/' | relative_url }}).

### I uploaded the package but Forma isn't in the theme list.

Click **Restart application** after uploading, install **Forma theme core** under **Configuration → Local plugins**, restart again, then select **Forma** under **Default store theme** in **Configuration → Settings → General settings**.

### Forma looks plain, and the home page has no Forma sections.

The **Forma theme core** plugin is not installed or not enabled. The theme still shows your pages without it, but with default fonts and colors and without the home page sections and the other Forma settings. Install **Forma theme core** under **Configuration → Local plugins** and restart the application; then check that it is active under **Configuration → Widgets**, where Forma must stay active to apply its design settings and home page sections.

### Why doesn't my store look like the demo?

The [live demos]({{ '/live-demos/' | relative_url }}) use their own products, pictures, menu and home page sections. Set up your [main menu]({{ '/header-and-menu/' | relative_url }}) and [home page sections]({{ '/home-page/' | relative_url }}) with your own content.

## Header and menu

### My menu changes don't show on the storefront.

Forma shows the **first published** main menu. A store installed with sample data has two: *Categories* (published) and *Menu* (unpublished). Publish the menu you edit and unpublish the other one. See [The main menu]({{ '/header-and-menu/#the-main-menu' | relative_url }}).

### My category item opens a dropdown, not a mega menu.

Set its **Template** to **Grid** and remove its child menu items. When an item has child menu items, nopCommerce shows them as a dropdown. See [Mega menu]({{ '/header-and-menu/#mega-menu' | relative_url }}).

### Where did some of my menu items go?

On wide screens, items that don't fit on one row move into the **More** dropdown at the end of the menu.

## Home page

### I see the nopCommerce home page blocks under Forma's sections.

**Replace the nopCommerce home page blocks** on the home sections page is ticked by default; if it was unticked, tick it and click **Save** next to it. It works only while *Forma theme core* is active under **Configuration → Widgets**. In a multi-store installation, check it with your store selected in the store scope.

### A slider still shows under Forma's sections.

That's the **Swiper** widget from the nopCommerce sample data. Turn it off in **Configuration → Widgets**.

### The newsletter section shows text but no form.

Your store asks for a captcha to subscribe. The section then shows its text only, and the footer newsletter box takes subscriptions.

### A tab bar appeared at the bottom of my store on phones after updating.

That is the **Mobile bottom navigation** (Home, Search, Cart, Account), added in 1.1.0 and on by default. To remove it, untick *Show on phones* under **Forma theme core → Configure → Mobile bottom navigation**. See [Header and menu](/header-and-menu/#mobile-bottom-navigation).

## Product cards

### Cards don't change picture on hover.

The hover picture is the product's second picture. Add a second picture to the product.

### The quick view button doesn't show on my phone.

Card buttons show on devices with a mouse. On touch screens the card opens the product page.

## Footer

### The payment icons don't show in my footer.

They are off by default. Under **Forma theme core → Configure → Footer payment icons**, tick *Show payment icons* and at least one payment method under *Icons*, then click the panel's **Save**. See [Look and feel](/look-and-feel/#footer-payment-icons).

### Can I change or remove "Theme designed by PapaThemes" in the footer?

Yes. It is the locale resource `Forma.Footer.DesignedBy` (default: `Theme designed by {0}`, where `{0}` becomes the
PapaThemes link). Under **Configuration → Languages**, click **Edit** on a language, open **String resources**, search
for `Forma.Footer.DesignedBy` and edit its value:

- to reword it, keep `{0}` where the PapaThemes link goes, for example `Design: {0}`;
- to hide it, set the value to `-` (any text without `{0}` hides the line).

Do this for each language your store uses. Plugin updates keep your value; uninstalling the plugin removes it.

## Design

### I reworded a Forma text and an update put it back.

A plugin update writes all of Forma's `Forma.` texts again, except `Forma.Footer.DesignedBy`. Reword them again after
the update. See [Storefront texts]({{ '/look-and-feel/#storefront-texts' | relative_url }}).

### I saved a setting but nothing changed.

Each panel on the Forma settings page below *Color schemes* has its own **Save** button, and saves only that panel.
In a multi-store installation, check which store is selected in **Multi-store configuration for** at the top of the
page. See [Look and feel]({{ '/look-and-feel/' | relative_url }}).

### Can I stop the store from loading Google Fonts?

Yes. Untick **Load fonts from Google Fonts** in the [Typography]({{ '/look-and-feel/#typography' | relative_url }}) settings.

### I applied a preset and lost my colors.

Applying a preset replaces fonts, buttons, layout and every color scheme. Set your colors again under **Color schemes**, or apply the preset you used before and adjust it.

### My store turned dark after updating.

From 1.1.7 Forma has a dark mode that follows each visitor's device setting by default, so visitors whose device is
set to dark see the dark look. To keep the store light, untick **Enable dark mode** under **Forma theme core →
Configure → Color schemes → Light and dark mode**. See [Dark mode]({{ '/look-and-feel/#dark-mode' | relative_url }}).

### My logo looks different in dark mode.

nopCommerce keeps one logo, made for a light background, so Forma shows it inverted where dark mode turns the header
or footer dark. From 1.1.10 you can upload a light version instead: **Forma theme core → Configure → Layout → Logo
for dark mode**. See
[The logo in dark mode]({{ '/look-and-feel/#the-logo-in-dark-mode' | relative_url }}).
