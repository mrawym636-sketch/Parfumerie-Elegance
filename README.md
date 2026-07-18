# Parfumerie Elegance — Static Perfume Shop Template

A small, static HTML/CSS template for a perfume / beauty shop demo. This repository contains the site pages, images and stylesheet needed to preview or reuse the theme for a simple storefront or landing page.

## Features
- Static pages: home, products, about, contact, review and small site shell files
- Styles: single `site.css` for theme and layout customization
- Bundled image assets used in the demo (`image1.jpg`, `image2.jpg`, …, `haweta 1.jpg`)
- Lightweight: no server-side code required — just HTML/CSS (and optionally serve via a static server)

## Important files
```
home.html        ← homepage demo
site.html        ← template / wrapper page
products.html    ← product listing page
about.html       ← about / info page
contact.html     ← contact form page
review.html      ← reviews/testimonials page
site.css         ← main stylesheet for the template
image*.jpg       ← demo images used by pages
"haweta 1.jpg"   ← another image asset (note: filename contains a space)
```

## Quick start — preview locally
Some features (e.g., forms/XHR) may benefit from being served over HTTP. Quick preview commands:

```bash
# Clone repository
git clone https://github.com/mrawym636-sketch/Parfumerie-Elegance.git
cd Parfumerie-Elegance

# Serve with Python 3 (recommended)
python -m http.server 8000
# then open http://localhost:8000/home.html  (or site.html / products.html)
```

Or simply open `home.html` (or `site.html`) in your browser for a file:// preview.

## How to customize (examples)

- Change colors and layout in `site.css`. Example: to change the primary accent color, edit the variable or rule at the top of `site.css` (search for `--primary` or `.accent`).

- Add or edit products in `products.html`. Example product card snippet you can reuse inside the product grid:

```html
<!-- product-card.html (example snippet) -->
<article class="product-card">
  <img src="image3.jpg" alt="Eau de Parfum" class="product-img">
  <h3 class="product-title">Eau de Parfum — Floral</h3>
  <p class="product-price">$49.00</p>
  <p class="product-desc">A warm floral blend with rose and jasmine.</p>
  <a class="btn" href="contact.html">Buy / Enquire</a>
</article>
```

- Basic CSS tweak (add to `site.css` or a new custom file loaded after it):

```css
/* Make product images slightly larger and rounded */
.product-img { 
  border-radius: 8px;
  width: 100%;
  max-height: 300px;
  object-fit: cover;
}
.product-card { 
  padding: 1rem;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 6px 18px rgba(0,0,0,0.06);
}
```

## Notes / recommendations
- Filenames with spaces (like `haweta 1.jpg`) work in browsers but are harder to manage — consider renaming to `haweta-1.jpg` if you plan to publish or process assets.
- This repo is static and includes only front-end assets. If you plan to build a production storefront, integrate with a back-end or headless CMS and add form handling/security.
- When publishing, audit the images for size and compress them to improve page load.

## License & attribution
No license file found in the repository. Before publishing or redistributing, add a LICENSE and confirm that any bundled assets (images or third‑party content) are allowed for your intended use.

---

If you want, I can:
- Produce a trimmed `assets/` folder and rename assets with consistent names.
- Create a minimal `index.html` that loads only the home and products pages.
- Generate a short CONTRIBUTING.md and a permissive LICENSE (MIT) template to add to the repo.
