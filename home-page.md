---
layout: default
title: Home page sections
permalink: /home-page/
lead: Build the home page from sections. Add, edit, reorder and hide them in the admin area.
---

Go to **Configuration → Local plugins → Forma theme core → Configure** and click **Edit home page sections**.

{% include figure.html src="admin-home-sections" alt="The Forma home page sections list in the nopCommerce admin: each section's type, heading, display order, status and Hide button" caption="The home page sections list." eager=true %}

## Replace the nopCommerce home page blocks

Tick **Replace the nopCommerce home page blocks** and click **Save** next to it to hide nopCommerce's own home page text, categories, featured products and bestsellers, so only Forma's sections show.

Widgets placed in home page zones still show. If your store was installed with sample data, its **Swiper** slider shows under Forma's sections. Turn it off in **Configuration → Widgets** when Forma's hero replaces it.

## Add, order and hide sections

- **Add a section**: below the list, choose a section type and click **Add section**.
- **Edit a section**: click **Edit** to set its content and display order.
- **Display order**: sections show by display order, lowest first, like categories and products in nopCommerce.
- **Status** and **Hide / Show**: the badge says whether a section is on the home page; click **Hide** to take it off or **Show** to bring it back. A hidden section keeps its settings.
- **Delete**: removes the section and its settings. To keep the settings, hide the section instead.

{% include figure.html src="admin-home-section-edit" alt="Editing a Hero slideshow section in the nopCommerce admin: general settings and the first slide" caption="Editing a section." %}

## Settings every section has

| Setting | What it does |
| --- | --- |
| Show on the home page | Untick it to hide the section. Hidden sections keep their settings. |
| Display order | The section's position on the home page; the lowest shows first. |
| Color scheme | One of the six [color schemes]({{ '/look-and-feel/#color-schemes' | relative_url }}). |
| Top padding (px), Bottom padding (px) | Space above and below the section on desktop, from 0 to 200. Tablets and phones use less. |

Every section except the hero slideshow also has a heading area:

| Setting | What it does |
| --- | --- |
| Eyebrow | A short label above the heading. |
| Heading | The section heading. |
| Subheading | One line under the heading (sections without a Text field, and Rich text). |
| Text | Rich text (Rich text, Image with text and Newsletter). |
| Button label, Button link | Leave the label empty for no button (Product grid, Rich text, Image with text). The Newsletter section has a button label only: its button submits the form. |
| Text alignment | Left, center or right. |

## Section types

### Hero slideshow

Full-width slides with text on a picture.

{% include figure.html src="section-hero" alt="A hero slide with the heading Slow living, well made, two buttons and slide controls" %}

- **Slides**: each slide has a picture, an eyebrow (short label above the heading), a heading, text, two buttons (label and link), a text position (top, center or bottom; left, center or right) and a **Text box opacity (%)** from 0 (none) to 100. Use **Add slide** and **Remove slide** to manage slides.
- **Height**: Small, Medium, Large, or Picture proportions.
- **Height on phones**: the same choices, or *Same as desktop*, so a tall desktop hero can stay compact on phones.
- **Play automatically**: moves to the next slide by itself; shoppers can pause it. **Seconds per slide** sets the speed, from 3 to 20.

Upload hero pictures at least 2000 pixels wide.

### Product grid

{% include figure.html src="section-products" alt="A product grid section with the heading Featured pieces and four product cards" %}

- **Products** come from one of:
  - *Shown on home page (product setting)*: the products with *Show on home page* ticked;
  - *Marked as new*;
  - *Bestsellers*;
  - *From a category*: choose the **Category**.
- **Number of products**: from 1 to 24.
- **Columns on desktop**: from 2 to 5.
- **Layout**: *Grid*, or *Carousel*: one row that scrolls sideways, with arrows and a progress bar on computers, swipe on phones and tablets, and the arrow keys on a keyboard.

### Category grid

{% include figure.html src="section-categories" alt="A category grid section with the heading Shop by room and category tiles" %}

- **Categories**: the categories you choose, in the order you choose them.
- Leave it empty to show the categories marked *Show on home page*.

### Image with text

A picture beside a heading, rich text and a link.

{% include figure.html src="section-image-text" alt="An image with text section: a photo on one side, a heading, text and a button on the other" %}

- **Picture position**: left or right of the text on wide screens.

### Rich text

A heading and rich text, centered or aligned left or right.

### Testimonials

Customer quotes.

{% include figure.html src="section-testimonials" alt="A testimonials section with customer quotes, star ratings and author names" %}

- Each testimonial has a **Quote**, an **Author**, a **Rating** (0 to 5 stars) and an optional **Photo**. Quotes left empty aren't shown.
- **Show stars**: shows each quote's star rating.

### Logo list

Brand logos.

{% include figure.html src="section-logos" alt="A logo list section with a row of brand logos" %}

- **Layout**: a grid, or a scrolling row.
- Each logo has a **Logo** picture, a **Brand name** (read by screen readers instead of the image) and an optional **Link**.
- **Logo height (px)**: from 24 to 160.
- **Grayscale logos**: shows logos in gray, in color on hover.

### Newsletter

Subscribes visitors to your store's newsletter: the same list as the footer box.

{% include figure.html src="section-newsletter" alt="A newsletter section with a heading, text and an email sign-up form" %}

- **Layout**: text beside the form, or everything centered.
- **Note under the form**: plain text, for example a privacy note.

If your store asks for a captcha to subscribe, the section shows its text without the form, and the footer box takes the subscription.

### Shop the look

A room picture with up to 5 dots, each linked to a product. A click (or tap) on a dot opens a card with the product's picture, price and a link to it; on phones and tablets the card opens at the bottom of the screen.

1. Choose the section **Picture**, then click *Save and continue edit*: the form shows the picture with numbered dots.
2. For each dot, type at least three letters of a product name in **Product** and pick it from the list.
3. To place a dot, click its *Place on the picture* button, then click the spot on the picture. **Across (%)** and **Down (%)** fill in; you can also type them (0 is the left or top edge, 100 the right or bottom edge).

The card opens beside a dot near the left or right edge of the picture, above a dot low on it, and below the others. A dot without a product, or with a product shoppers cannot see, is not shown.

### Trust strip

Up to 4 short promises (delivery, returns, quality…). Each item has an **Icon** (or *None*), a title and a line of text, translatable per language.

### Video

A poster picture with a play button; the video opens in a window over the page. Paste the video's address in **Video link**:

- YouTube: `https://www.youtube.com/watch?v=…`, `https://youtu.be/…` or a Shorts link;
- Vimeo: `https://vimeo.com/…`;
- a file: an `.mp4`, `.webm` or `.m4v` file on your store (`/files/clip.mp4`) or at an http(s) address.

Any other address is refused with a warning and the section is not shown. YouTube plays from its privacy-enhanced (no-cookie) address and Vimeo without tracking; nothing loads from either site until a visitor presses play.

- **Proportions**: the poster's shape, 16:9, 4:3, square or 9:16.
- The section **Picture** is the poster.

## Languages

When your store has more than one language, the section form shows a **Standard** tab and one tab per language for every text, also inside slides, testimonials and logos. Leave a translation empty to use the standard text.

<div class="callout">
<p>A language you add later starts without translated strings for nopCommerce and for Forma. Import its language pack under <strong>Configuration → Languages</strong>.</p>
</div>

## Several stores

In a multi-store installation, each store can have its own section list. See [Multi-store]({{ '/multi-store/' | relative_url }}).
