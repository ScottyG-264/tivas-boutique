# Tiva's Boutique

A Caribbean-inspired fashion storefront for Tiva's Boutique, built as a lightweight static site and hosted from the existing GitHub repository.

## Pages
- `index.html` — editorial storefront homepage
- `shop.html` — sample catalogue with category filter, search and sorting
- `product.html` — sample product detail page
- `cart.html` — browser-based demonstration shopping bag
- `checkout.html` — non-transactional checkout preview
- `account.html` — customer account UI placeholder
- `admin.html` — dashboard concept only; not secured
- `about.html`, `contact.html`, `shipping.html`, `returns.html`, `privacy.html` — content drafts

## Current implementation
- Responsive static HTML/CSS/JavaScript; no build step or framework required.
- Caribbean glamour homepage direction based on the supplied reference: vivid hot pink, blush pink, white, black and gold; crown ornaments; bold fashion campaign layout; four collection tiles; new-arrival cards; Instagram ribbon; and black-and-gold footer. Responsive layouts and reduced-motion support are included.
- Sample product cards, category selection, search, sorting and a localStorage shopping bag.
- Checkout and contact forms explicitly identify themselves as previews and do not submit real orders or payments.

## Important production limitations
This repository is currently a **front-end prototype**, not a production commerce platform. It does not yet include:
- Google Drive inventory synchronisation or a product database.
- Secure server-side price, stock or order validation.
- Real order submission, order confirmation or customer notifications.
- Payment processing, bank-transfer verification or private receipt storage.
- Configured delivery fees or a verified delivery network.
- Secure customer or administrator authentication.
- A working newsletter/email service.

The admin page is an unprotected design concept. Do not enter customer or business-sensitive information there, and do not treat it as a live management system.

## Brand and content notes
The current wordmark is a styled text treatment, not the original approved logo artwork. Fashion images are editorial placeholders and do not represent actual inventory. Replace them with Tiva-approved campaign and product photography before commercial launch. The four homepage sample prices are visual placeholders, not verified live prices or stock. Demonstration products and prices in `app.js` must also be replaced with verified stock information.

## Next development stages
1. Confirm and install the boutique's approved logo and campaign imagery.
2. Connect a secure backend and structured product/order store.
3. Implement Google Drive folder and filename synchronisation with safe validation and image processing.
4. Build secure owner authentication and order management.
5. Implement checkout, verified delivery rules, bank-transfer workflow and WhatsApp order handoff.
6. Add private receipt storage, privacy controls and audit logs.
7. Test the full shopping/order lifecycle, accessibility, mobile performance and security before commercial launch.

Keep credentials and private customer data out of this public repository. Use hosting-provider secrets and least-privilege service accounts for future integrations.
