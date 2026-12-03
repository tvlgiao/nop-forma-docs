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

Click **Restart application** after uploading, install **Forma theme core** under **Configuration → Local plugins**, restart again, then select **Forma** under **Configuration → Settings → General settings → Store theme**.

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

Tick **Replace the nopCommerce home page blocks** on the home sections page and click **Save**.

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

They are off by default. Under **Forma theme core → Configure → Footer payment icons**, tick *Show payment icons* and at least one payment method, then save. See [Look and feel](/look-and-feel/#footer-payment-icons).

## Design

### Can I stop the store from loading Google Fonts?

Yes. Untick **Load fonts from Google Fonts** in the [Typography]({{ '/look-and-feel/#typography' | relative_url }}) settings.

### I applied a preset and lost my colors.

Applying a preset replaces fonts, buttons, layout and every color scheme. Set your colors again under **Color schemes**, or apply the preset you used before and adjust it.
