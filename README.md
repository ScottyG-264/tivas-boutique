# Tiva's Boutique — storefront prototype

A premium Caribbean-inspired fashion storefront concept using the boutique's supplied visual direction: magenta, black and yellow identity, blush pink and champagne-gold supporting palette, and Caribbean representation.

## Pages
- `index.html` — homepage
- `shop.html` — product catalogue with category filter, search and sorting
- `product.html` — product detail page (query string `?id=t001`)
- `cart.html` — local demo shopping bag
- `checkout.html` — checkout form preview
- `account.html` — customer account UI placeholder
- `admin.html` — owner dashboard UI concept
- `about.html`, `contact.html`, `shipping.html`, `returns.html`, `privacy.html` — content page drafts

## Preview
Open `index.html` in a browser or serve this directory using a static web server.

## Current functionality
The product catalogue is sample data in `app.js`. The demo cart uses browser localStorage. Category selection, search, sorting, add-to-cart, quantity changes and remove-from-cart are front-end interactions.

## Not production-ready
No backend, database, real inventory, secure customer authentication, order processing, payment gateway, shipping-rate calculation, email delivery, newsletter service, or protected administrator access is connected. Checkout and contact forms explicitly display preview notices and do not transmit information. The admin page is a non-secured design prototype and must not be treated as a live admin system.

Before launch, replace all demo products/images/prices with boutique-approved material; obtain approval for brand assets and image rights; configure hosting/domain; choose a Jamaica-eligible payment provider; implement server-side order, stock, delivery and COD workflows; secure admin/customer accounts; confirm shipping, returns and privacy policies; and test the full order lifecycle.

## Brand asset note
The visual identity is represented with a temporary text mark. Add the boutique's supplied original logo file and replace the text mark when the owner provides a high-resolution approved asset. Fashion imagery currently uses remote Unsplash placeholder photographs and does not represent actual Tiva's inventory or guaranteed Caribbean model casting.
