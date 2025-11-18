# Web-Development-POE
POE of Web Development
True Tools Hardware is a fast, accessible static website that renders product listings from an in-page or server-provided JSON source, provides labelled contact and enquiry forms with inline validation, supports lightweight Add‑to‑Cart interactions and client-side search/filtering, and is easy to maintain and deploy to static hosts.
- Key features: dynamic product rendering from a JSON source; accessible forms with per-field .error slots and aria-live feedback; responsive product cards with data-id and data-price plus Add‑to‑Cart and Quick‑View CTAs.
- Files to edit: index.html, products.html, enquiry.html, contact.html, assets/css/styles.css, assets/js/main.js, assets/js/products.js, assets/js/forms.js, images folder.
- Local setup: clone repo, serve over HTTP (VS Code Live Server or npx http-server), open localhost and confirm products.js and the product JSON endpoint return 200.
- How products work: add or update products in your chosen JSON source (hosted endpoint or file served by your site); products.js fetches and renders into #products-list and #home-products and populates the enquiry <select id="product">.
- Search and filter: client-side search box, category filter, and price sort applied to the loaded products array and re-rendered in real time.
- Troubleshooting: check placeholder IDs, script paths, JSON endpoint validity, run via http:// not file://, and use DevTools Network/Console to diagnose issues.

