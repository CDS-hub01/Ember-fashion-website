# EMBER — Luxury Fashion E-Commerce Website

A multi-page luxury fashion e-commerce website built with HTML, CSS and vanilla JavaScript. EMBER is a frontend portfolio project that demonstrates product browsing, product details and shopping-cart interactions without a backend or JavaScript framework.

## Overview

EMBER is a fictional luxury fashion storefront with an editorial-inspired design. Visitors can explore the collection, view individual products, choose available options and manage a shopping cart.

## Features

- **Product catalogue:** Products are rendered dynamically from JavaScript data.
- **Product filtering and sorting:** Browse products by category and sort by price.
- **Product details:** View product information and image galleries, select a size and adjust quantity.
- **Shopping cart:** Add products, remove items and update quantities.
- **Cart persistence:** Cart contents are saved in the browser using `localStorage`.
- **Responsive navigation:** Mobile-friendly hamburger navigation.
- **Lookbook and brand pages:** Separate pages for editorial content and the brand story.
- **Newsletter form interaction:** Email validation with an on-page confirmation message.
- **Toast notifications:** Feedback for shopping-cart interactions.

## Pages

| File | Description |
|---|---|
| `index.html` | Homepage and featured content |
| `shop.html` | Product collection with category filters and sorting |
| `product.html` | Product details, gallery and purchase options |
| `cart.html` | Shopping cart and order summary |
| `lookbook.html` | Editorial lookbook |
| `about.html` | Brand story |

## Built With

- **HTML5** — page structure
- **CSS3** — styling, responsive layouts, Grid and Flexbox
- **Vanilla JavaScript (ES6+)** — product data, rendering and interactions
- **localStorage** — browser-based cart persistence
- **URLSearchParams** — reading product information from URL parameters
- **Font Awesome and Google Fonts** — icons and typography

## Project Structure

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

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/CDS-hub01/Ember-fashion-website.git
   ```

2. Open the project folder in your code editor.
3. Launch `index.html` with a local development server, such as the **Live Server** extension in Visual Studio Code.

No package installation or build step is required.

## How the Cart Works

Product and cart interactions are handled in the browser with JavaScript. Cart information is stored in `localStorage`, so it remains available when the visitor reloads the site in the same browser. This is a frontend demonstration and does not create a server-side order.

## Current Limitations

- There is no backend, database or user authentication system.
- Checkout is a demonstration only; no order is submitted.
- No real payment provider is connected.
- The newsletter form validates the entered email and displays a confirmation message, but does not subscribe the visitor to a mailing list.
- Cart data is stored locally in the visitor's browser and is not synchronised across devices.

## Learning Objectives

This project demonstrates practical use of:

- Structuring a multi-page website with HTML
- Building responsive layouts with CSS
- Rendering and updating interface content with JavaScript
- Working with arrays, objects, and array methods
- Handling user events and form validation
- Passing page data through URL parameters
- Persisting frontend state with `localStorage`

## Author

**Christian Sokari (CDS)**

[LinkedIn](https://www.linkedin.com/in/christian-sokari-53a682281)

---

This project was created for frontend development practice and portfolio demonstration.
