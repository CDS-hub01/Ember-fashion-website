# EMBER | Luxury Fashion Storefront

EMBER is a multi-page fashion storefront built with HTML, CSS, and vanilla JavaScript. The project uses an editorial-inspired visual style to present a small product collection and demonstrate common e-commerce interactions in the browser.

It is a frontend portfolio project. It does not process payments, submit orders to a server, or connect to an inventory or customer-management system.

## Features

- **Homepage:** Editorial hero section and dynamically rendered featured products.
- **Shop catalogue:** Browse the product collection, filter by category, and sort by featured order, price, or newest item.
- **Product details:** Open a product using its URL ID, view its image gallery, select a size, adjust quantity, and add it to the bag.
- **Shopping bag:** Review selected products, sizes, quantities, and subtotal, and remove items.
- **Persistent cart:** Save cart contents in browser `localStorage` so they remain after a page reload in the same browser.
- **Lookbook:** Browse a fashion editorial image grid.
- **About page:** Read the fictional brand story and its stated values.
- **Newsletter interaction:** Validate an email address and show an on-page confirmation message. No email is sent or stored.
- **Responsive navigation:** Use the mobile hamburger menu, which closes after a navigation link is selected or when clicking outside the navigation.
- **Toast feedback:** Display short messages for cart interactions.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Homepage and featured products |
| `shop.html` | Product catalogue, category filters, and sorting |
| `product.html` | Product detail page populated from the `?id=` URL parameter |
| `cart.html` | Shopping bag and order summary |
| `lookbook.html` | Editorial image gallery |
| `about.html` | Brand story and values |

## Technology

- **HTML5** for page structure
- **CSS3** for layout, styling, and responsive behaviour
- **Vanilla JavaScript** for product data, rendering, event handling, and cart logic
- **Browser localStorage** for cart persistence
- **URLSearchParams** for reading product IDs from the page URL
- **Font Awesome** for icons
- **Google Fonts** for typography
- **Unsplash-hosted images** for product and editorial imagery

No JavaScript framework, package installation, or build process is required.

## Project structure

```text
Ember-fashion-website/
├── index.html
├── shop.html
├── product.html
├── cart.html
├── lookbook.html
├── about.html
├── style.css
├── Fashion.js
└── README.md
```

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/CDS-hub01/Ember-fashion-website.git
   ```

2. Open the project folder in your code editor.
3. Start a local development server, such as the Live Server extension in Visual Studio Code.
4. Visit the local URL and open `index.html`.

A local server is recommended for consistent browser behaviour. The fonts, icons, and images are loaded from external services, so those assets require an internet connection.

## Product and cart behaviour

The product catalogue is a static JavaScript array in `Fashion.js`. Each product includes its name, category, price, description, available sizes, image URLs, and featured/new flags.

Prices are displayed in Nigerian naira (`₦`). Product detail pages read a product ID from the URL, for example:

```text
product.html?id=3
```

The cart stores product IDs, selected sizes, and quantities in the `ember_cart` localStorage entry. Adding the same product in the same size increases its quantity. The cart page calculates the subtotal from the product data and allows items to be removed.

## Demo limitations and security notes

EMBER demonstrates frontend interactions only. Keep these limitations in mind:

- **No backend or database:** Product data is defined in JavaScript, and cart data stays in the current browser.
- **No customer accounts:** There is no registration, login, or account-based cart.
- **No real checkout:** The checkout button only displays a “coming soon” message. No order is created and no payment is collected.
- **No live inventory or pricing:** Product availability and prices are static demo data.
- **Newsletter is not connected:** The form performs basic email-format validation and displays a confirmation locally. It does not subscribe the address to a mailing list.
- **Local storage is user-controlled:** Visitors can inspect, edit, or clear cart data through their browser. It must not be treated as trusted order data.
- **External assets:** Product and editorial images, fonts, and icons rely on third-party hosting.

A production storefront would need server-side product and inventory data, validated order processing, secure customer authentication if accounts are introduced, a trusted payment provider, and server-side validation of all submitted cart and checkout information.

## What this project demonstrates

- Building a multi-page website with shared JavaScript behaviour.
- Modelling catalogue data with arrays and objects.
- Rendering product cards and detail views from data.
- Using `filter()`, `sort()`, `map()`, `find()`, and `reduce()` for catalogue and cart operations.
- Handling user interactions and form validation.
- Passing state between pages through URL query parameters.
- Persisting simple frontend state with `localStorage`.
- Creating responsive layouts with CSS Grid, Flexbox, and media queries.

## Author

**Christian Sokari (CDS)**

- GitHub: [@CDS-hub01](https://github.com/CDS-hub01)
- LinkedIn: [Christian Sokari](https://www.linkedin.com/in/christian-sokari-53a682281)

---

EMBER is a fictional fashion storefront created for frontend development practice and portfolio demonstration.
