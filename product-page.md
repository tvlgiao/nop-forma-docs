---
layout: default
title: Product cards and product page
permalink: /product-page/
lead: What Forma adds to product cards, the product page and the cart, and the settings that shape them.
---

## Category pages

Category pages show products as a grid or a list. Shoppers switch with the buttons above the products, beside *Sort by* and the number of products; the selects and view buttons follow your [button corner radius]({{ '/look-and-feel/#buttons' | relative_url }}). In list view each product's price and buttons sit in one group on the right. On screens under 1024 px wide the filters open in a drawer from the *Filters* button; the chosen filters show as chips above the products, with *Clear all*.

<div class="shots">
{% include figure.html src="category-grid" alt="The Outdoor Lounge category page in grid view: price and attribute filters on the left and four product cards" caption="Grid view." eager=true %}
{% include figure.html src="category-list" alt="The Outdoor Lounge category page in list view: one product per row with its manufacturer, rating and swatches, then its price, wishlist, compare, quick view and Add to cart buttons" caption="List view." %}
</div>

## Product cards

### Second picture on hover

Cards show a product's second picture when the pointer is over the card, for every product that has at least two pictures. No setting is needed: add a second picture to the product.

### Quick view and quick add

On devices with a mouse, buttons appear on the card's picture on hover:

- **Add to cart**, unless the product's buy button is disabled;
- **Quick view**: opens the product in a window, with its pictures, price, options and *Add to cart*, and a *View full details* link;
- **Add to wishlist** and **Add to compare list**, when those features are on in your store.

On touch screens these buttons are hidden and the card links to the product page. In list view the buttons are always shown.

{% include figure.html src="card-hover" alt="Product cards on a category page; the first card shows its second picture, wishlist and compare buttons at the top and Add to cart and Quick view at the bottom" caption="The first card on hover: its second picture and the card buttons." %}

{% include figure.html src="quick-view" alt="The quick view window for the Tidal Teak Three-Seat Sofa, with its pictures, rating, price, cushion color swatches, quantity, an Add to cart button and a View full details link" caption="Quick view." %}

### Card details

**Forma theme core → Configure → Product cards**

These apply to the product cards of category, search and home pages.

- **Show the manufacturer** (on by default): the product's first manufacturer, above its name.
- **Sale badge**: *Sale* (the word, the default) or *Percentage saved (-15%)*. Applying a preset sets this
  too: *Sale* for Home and Jewel, the percentage for Wear and Skin.
- **Show color swatches** (on by default): the colors of the product's first *Color squares* attribute under the
  price, up to four, then the number of others.

Products nobody can buy (out of stock without back orders, or no longer available) always show a *Sold out* badge.

## Product page

{% include figure.html src="product" alt="The Tidal Teak Lounge Chair product page: the picture gallery on the left; the manufacturer, name, price, cushion color swatches, Add to cart, the trust row, Wishlist, Compare and Email buttons and the Description block on the right" caption="A product page." %}

### Product options

Radio-list attributes show as buttons and color squares as round swatches. With **Show drop-down lists as buttons**
(Forma theme core → Configure → *Product options*, on by default), drop-down list attributes become buttons too; an
optional one gets a *None* button. Shoppers without JavaScript still get the drop-down.

### Trust row and information blocks

**Forma theme core → Configure → Product page: trust row and info blocks**

Under the *Add to cart* button of every product page:

- **Trust row** (on by default): three short reassurances, each with an icon (choose *Hidden* to leave one out) and a
  text per language. The icons are Lock, Delivery truck and Returns at first. A text left empty uses the default:
  *Secure checkout*, *Free shipping over* the free-shipping amount from **Shipping settings** (*Free shipping on
  qualifying orders* when no amount is set) and *Easy returns*. `{threshold}` in a text shows that amount.
- **Info blocks (topics)**: the system names of up to six topics to show as collapsible blocks, separated by commas,
  for example `ShippingInfo, ProductCare` (`ShippingInfo` at first). The topic's title is the block's heading. Topics
  that are unpublished, password protected or not in the store are skipped; a name no topic has is kept and reported
  when you save.

The product's specifications show in a collapsible block too.

### Recently viewed

**Forma theme core → Configure → Product page: recently viewed**: with **Show recently viewed** ticked (the default), a
row of the products the shopper viewed last, at the bottom of the product page. **Number of products** is from 1 to 8
(4 by default); a value outside that range is refused with a message. It needs **'Recently viewed products' enabled**
in **Configuration → Settings → Catalog settings**, and stays hidden until the shopper has viewed another product.
nopCommerce remembers only as many products as **Number of 'Recently viewed products'** there, so the row never shows
more than that; the panel tells you when either setting limits it.

### Sticky add to cart

On phones, a bar with the product name, the price and an **Add to cart** button stays at the bottom of the product page while the page's own *Add to cart* button is scrolled out of view. It shows for single products, not grouped ones, and takes the place of the mobile bottom navigation while it shows.

{% include figure.html src="sticky-add-to-cart" alt="A product page on a phone, scrolled down to the description, with a bar at the bottom showing Tidal Teak Lounge Chair, $980.00 and Add to cart" caption="The sticky add to cart bar on a phone." mobile=true %}

## Cart drawer

After *Add to cart*, the **cart drawer** opens with the cart contents. Shoppers can change quantities, remove items, go to checkout or open the cart page. The cart icon in the header opens the drawer too.

**Forma theme core → Configure → Cart drawer**:

- **Free shipping progress** (on by default): how much more the shopper needs for free shipping, in the drawer and on
  the cart page. It shows only when **Free shipping over 'X'** is on in **Configuration → Settings → Shipping
  settings**, where **Value of 'X'** sets the amount.
- **Order note link** (on by default): *Add a note to your order* in the drawer, linking to the cart page. It shows
  only when the store has a text box checkout attribute (**Catalog → Attributes → Checkout attributes**). Whenever the
  store has checkout attributes, nopCommerce sends shoppers from the drawer to the cart page instead of straight to
  checkout.

{% include figure.html src="cart-drawer" alt="The cart drawer open on the right of a product page: a full free shipping progress bar, one item with its option, quantity buttons and a remove button, the subtotal, a Checkout button and a View cart link" caption="The cart drawer." %}
