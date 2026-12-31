# SmashPro — Badminton Racket Store

A responsive, single-page eCommerce storefront prototype built with vanilla HTML, CSS and JavaScript. No build step or dependencies required.

## Run locally

1. Extract the ZIP file.
2. Open `index.html` in a modern browser, or serve the folder with a local static server.

## Included

- Premium responsive storefront and hero section
- 10 sample badminton rackets with BDT prices and illustrative specifications
- Search, brand/price filters and sorting
- Product detail modal
- Shopping cart with quantity controls and local persistence
- Demo checkout with Cash on Delivery / manual mobile-wallet options
- Demo admin panel to add/edit products, view/update demo orders, and export JSON

## Important before launch

This is a front-end prototype, not a production commerce backend. Data is stored in the visitor's browser using localStorage. Orders are not transmitted to the store owner. There is no secure admin authentication, inventory service, transactional database, payment gateway, shipping integration, or server-side validation. Connect a secure backend (e.g. Supabase or a custom API), authenticated admin, and a payment provider before accepting real orders. Verify product model names, specs, authenticity, stock, prices and images with suppliers before publishing.
