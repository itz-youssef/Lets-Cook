# Let’s Cook | Recipe Management Frontend

A browser-based recipe management prototype built with HTML, CSS and modular vanilla JavaScript. It explores client-side state, multi-page navigation and interactive recipe workflows.

## What it implements

- Browse popular/latest recipes and search by recipe name or ingredient.
- Add or edit recipes with ingredients and images; view recipe details.
- Save favorites and manage personal recipes.
- Sign up, sign in, switch user/admin views and manage profile data via localStorage.

## Source layout

- [`lets-cook/index.html`](lets-cook/index.html) — Home page.
- [`lets-cook/AddProduct.html`](lets-cook/AddProduct.html) — Recipe form.
- [`lets-cook/js/add.js`](lets-cook/js/add.js) — Recipe validation, editing and persistence.
- [`lets-cook/js/shared.js`](lets-cook/js/shared.js) — Shared navigation, search and favorites logic.
- [`lets-cook/Recipes.html`](lets-cook/Recipes.html) — Recipe listing.

## Getting started

Serve the site locally so browser JavaScript modules can load:

```bash
cd lets-cook
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Scope and limitations

This is a frontend-only prototype. Browser storage and client-side role checks are not secure authentication or a shared database; use dummy account data.
