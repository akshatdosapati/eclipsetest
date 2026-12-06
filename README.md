# Eclipse Fashion Website
Responsive multi-page ecommerce front-end built with HTML, CSS and vanilla JavaScript.

## Pages
Home, Shop, Collections, Product detail, Bag/Cart, About, Contact, Shipping and Returns.

## Language balance
HTML owns page structure/content; CSS owns visual design, responsive layouts and animation; JavaScript owns product data, filtering, search, hover/parallax interactions and demo cart state.

## Preview
Open `index.html` or run with VS Code Live Server. Keep the folder structure intact when deploying to GitHub Pages.

## Before launch
- Replace sample catalogue entries in `products.js` with real SKU names, prices, descriptions, sizes and individual product photos.
- Campaign/lookbook images supplied earlier are included in `assets`; some are composites, used as editorial placeholders rather than isolated product shots.
- Replace `hello@theeclipsefashion.com` in `main.js` with the working support email.
- Verify shipping, COD and returns wording and review Indian consumer law compliance.
- Cart uses localStorage for demo purposes only. It does not process payments, create orders, calculate shipping or send customer data to a server. Connect a secure backend and payment gateway before accepting real orders.
- Fonts load from Google Fonts; system fallbacks are included.
