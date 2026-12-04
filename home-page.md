---
layout: default
title: Home page sections
permalink: /home-page/
lead: Build the home page from sections. Add, edit, reorder and hide them in the admin area.
---

Go to **Configuration → Local plugins → Forma theme core → Configure** and click **Edit home page sections**.

{% include figure.html src="admin-home-sections" alt="The Forma home page sections list in the nopCommerce admin: the store scope selector, the Replace the nopCommerce home page blocks box, and each section's type, heading, display order, Shown status and Hide, Edit and Delete buttons" caption="The home page sections list." eager=true %}

## Replace the nopCommerce home page blocks

**Replace the nopCommerce home page blocks** is ticked by default: it hides nopCommerce's own home page text,
categories, featured products and bestsellers, so only Forma's sections show. Untick it and click **Save** next to it
to show those blocks under Forma's sections. It works only while *Forma theme core* is active under
**Configuration → Widgets**; in a multi-store installation each store can override it.

Forma's sections render in the `home_page_top` widget zone. Widgets placed in the home
page zones still show. If your store was installed with sample data, its **Swiper** slider (also in `home_page_top`)
shows under Forma's sections. Turn it off in **Configuration → Widgets** when Forma's hero replaces it.

## Add, order and hide sections

- **Add a section**: below the list, choose a section type and click **Add section**. There are eleven types, listed
  under [Section types](#section-types).
- **Edit a section**: click **Edit** to set its content and display order.
- **Display order**: sections show by display order, lowest first, like categories and products in nopCommerce.
- **Status** and **Hide / Show**: the badge says whether a section is on the home page; click **Hide** to take it off or **Show** to bring it back. A hidden section keeps its settings.
- **Delete**: removes the section and its settings. To keep the settings, hide the section instead.

{% include figure.html src="admin-home-section-edit" alt="Editing a Hero slideshow section in the nopCommerce admin: the General panel with height, height on phones and autoplay, and the first slide's picture" caption="Editing a section." %}

Click **Save** to go back to the list, or **Save and Continue Edit** to stay on the form. Numbers outside their range
are saved as the nearest limit.

## Settings every section has

| Setting | What it does |
| --- | --- |
| Show on the home page | Untick it to hide the section. Hidden sections keep their settings. |
| Display order | The section's position on the home page; the lowest shows first. A new section goes last. |
| Color scheme | One of the six [color schemes]({{ '/look-and-feel/#color-schemes' | relative_url }}). |
| Top padding (px), Bottom padding (px) | Space above and below the section on desktop, from 0 to 200 (64 for a new section). Tablets and phones use less. |

Every section except the hero slideshow also has a heading area:

| Setting | What it does |
| --- | --- |
| Eyebrow | A short label above the heading. |
| Heading | The section heading. |
| Subheading | One line under the heading (sections without a Text field, and Rich text). |
| Text | Rich text (Rich text, Image with text and Newsletter). |
| Button label, Button link | Leave the label empty for no button (Product grid, Rich text, Image with text). The Newsletter section has a button label only: its button submits the form. |
| Text alignment | Left, center (the default) or right. |

## Section types

### Hero slideshow

Full-width slides with text on a picture.

{% include figure.html src="section-hero" alt="A hero slide of a teak sofa on a stone terrace with the heading Made to live outside, two buttons and slide controls" %}

- **Slides**: each slide has a **Picture**, an **Eyebrow** (short label above the heading), a **Heading**, **Text**,
  two buttons (**Button label** and **Button link**, **Second button label** and **Second button link**; leave a label
  empty for no button), a **Text position** (top, center or bottom; left, center or right), a **Text alignment**, a
  **Color scheme** (*Same as the section*, or one of the six) and a **Text box opacity (%)** from 0 (none) to 100
  (70 for a new slide). Use **Add slide** and **Remove slide** to manage slides.
- **Height**: Small, Medium, Large (the default), or Picture proportions.
- **Height on phones**: the same choices, or *Same as desktop* (the default), so a tall desktop hero can stay compact
  on phones (screens narrower than 640 px).
- **Play automatically** (on by default): moves to the next slide by itself; shoppers can pause it. **Seconds per
  slide** sets the speed, from 3 to 20 (6 by default).

Upload hero pictures at least 2000 pixels wide.

### Product grid or carousel

<span id="product-grid"></span>

{% include figure.html src="section-products" alt="A product grid section with the heading Pieces for the season and two rows of four product cards, some with a Sale badge" %}

- **Products** come from one of:
  - *Shown on home page (product setting)* (the default): the products with *Show on home page* ticked;
  - *Marked as new*: the products with *Mark as new* ticked;
  - *Bestsellers*;
  - *From a category*: choose the **Category**. When **Include products from subcategories** is on in
    **Configuration → Settings → Catalog settings**, the section shows the subcategories' products too.
- **Number of products**: from 1 to 24 (8 by default).
- **Columns on desktop**: from 2 to 5 (4 by default).
- **Layout**: *Grid*, or *Carousel*: one row that scrolls sideways, with arrows and a progress bar on computers, swipe on phones and tablets, and the arrow keys on a keyboard.

### Category grid

{% include figure.html src="section-categories" alt="A category grid section with the heading Shop the garden and eight category tiles, each a photo with the category name" %}

- **Categories**: the categories you choose, in the order you choose them.
- Leave it empty to show the categories marked *Show on home page*.

### Image with text

A picture beside a heading, rich text and a link.

{% include figure.html src="section-image-text" alt="An image with text section: a photo of terracotta pots on a potting bench on the left, the heading Tested in our own yard, text and a link on the right" %}

- **Picture**: the section's picture.
- **Picture position**: left (the default) or right of the text on wide screens.

### Rich text

A heading and rich text, centered or aligned left or right.

### Testimonials

Customer quotes.

{% include figure.html src="section-testimonials" alt="A testimonials section with the heading What customers say and three quote cards with star ratings and author names" %}

- Use **Add testimonial** to add one. Each testimonial has a **Quote**, an **Author**, a **Rating** (0 to 5 stars, 5 for a new one) and an optional **Photo**. Quotes left empty aren't shown.
- **Show stars** (on by default): shows each quote's star rating.

### Logo list

Brand logos.

{% include figure.html src="section-logos" alt="A logo list section with the heading Our makers and six brand logos in gray" %}

- **Layout**: *Grid* (the default), or *Scrolling row*: a row that scrolls on its own.
- Use **Add logo** to add one. Each logo has a **Logo** picture (a transparent PNG works best), a **Brand name** (read by screen readers instead of the image) and an optional **Link**.
- **Logo height (px)**: the largest logo height, from 24 to 160 (60 by default).
- **Grayscale logos** (on by default): shows logos in gray, in color on hover.

### Newsletter

Subscribes visitors to your store's newsletter: the same list as the footer box.

{% include figure.html src="section-newsletter" alt="A newsletter section: the heading Letters from the yard and a line of text on the left, an email field, a Subscribe button and a note on the right" %}

- **Layout**: *Text beside the form* (the default), or *Centered*.
- **Note under the form**: plain text, for example a privacy note.

If your store asks for a captcha to subscribe, the section shows its text without the form, and the footer box takes the subscription.

### Shop the look

A room picture with up to 5 dots, each linked to a product. A click (or tap) on a dot opens a card with the product's picture, price and a link to it; on phones and tablets the card opens at the bottom of the screen.

1. Choose the section **Picture** (at least 1800 pixels across), then click **Save and Continue Edit**: the form shows the picture with numbered dots.
2. Click **Add dot** for each product (up to 5). For each dot, type at least three letters of a product name in **Product** and pick it from the list.
3. To place a dot, click its *Place on the picture* button, then click the spot on the picture. **Across (%)** and **Down (%)** fill in; you can also type them (0 is the left or top edge, 100 the right or bottom edge).

The card opens beside a dot near the left or right edge of the picture, above a dot low on it, and below the others. A dot without a product, or with a product shoppers cannot see, is not shown.

### Trust strip

Up to 4 short promises (delivery, returns, quality…). Use **Add item** to add one. Each item has an **Icon** (Parcel, Delivery truck, Returns, Shield, Lock, Star, Heart, Leaf, Clock, Phone, Check mark, or *No icon*), a **Title** and a line of **Text**, translatable per language.

### Video

A poster picture with a play button; the video opens in a window over the page. Paste the video's address in **Video link**:

- YouTube: `https://www.youtube.com/watch?v=…`, `https://youtu.be/…`, or a Shorts, live or embed link;
- Vimeo: `https://vimeo.com/…` or a `player.vimeo.com` link;
- a file: an `.mp4`, `.webm` or `.m4v` file on your store (`/files/clip.mp4`) or at an http(s) address.

Any other address is refused with a warning and the section is not shown. YouTube plays from its privacy-enhanced (no-cookie) address and Vimeo without tracking; nothing loads from either site until a visitor presses play.

- **Proportions**: the shape of the poster and the player: 16:9 (the default), 4:3, 1:1 (square) or 9:16 (portrait).
- The section **Picture** is the poster, shown until the video plays.

## Languages

When your store has more than one language, the section form shows a **Standard** tab and one tab per language for every text, also inside slides, testimonials and logos. Leave a translation empty to use the standard text.

<div class="callout">
<p>Forma adds its texts to the languages your store has when the plugin is installed or updated. A language you add later has none of them yet: under <strong>Configuration → Languages</strong>, click <strong>Edit</strong> on English and <strong>Export resources</strong>, then edit the new language and <strong>Import resources</strong> with that file, and import the nopCommerce language pack for that language after it. Forma's texts are then in English, ready to translate under <strong>String resources</strong>.</p>
</div>

## Several stores

In a multi-store installation, each store can have its own section list. See [Multi-store]({{ '/multi-store/' | relative_url }}).
