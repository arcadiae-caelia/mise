# Mise — Pantry & Meal Prep Dashboard

**Live demo: https://arcadiae-caelia.github.io/mise/**

A self-contained, offline-capable dashboard for planning vegetarian meals around what is already in your pantry.

Open `index.html` in any modern browser, or use the live demo above. All state is stored in that browser's `localStorage` — nothing is sent anywhere. Use **Reset demo data** in the sidebar to restore the starter pantry.

## What's included

- **Kitchen overview** — live pantry counts, items expiring within three days, tonight's ready-to-cook dinner suggestions, and a seven-day meal summary.
- **Pantry** — 45 seeded staples with quantities and expiry dates; add, edit, delete, search, filter by category and sort. Low-stock and expiry states are computed, not hardcoded.
- **Recipes** — 15 practical vegetarian recipes with ingredient quantities, numbered methods, tags, time and servings. Each recipe is matched live against the pantry and shows what's missing.
- **Meal plan** — seven days × breakfast/lunch/dinner. Changes save automatically; recipes can also be assigned from a recipe's detail view.
- **Shopping list** — generated from ingredient shortfalls across planned meals, plus manual entries. Checked items can be moved straight into the pantry.

Cook action deducts ingredient quantities from the pantry after confirmation. View deep-links: `?view=pantry`, `?view=recipes`, `?view=plan`, `?view=shopping`.

## Verification

- JavaScript syntax checked with `node --check`.
- 33 DOM smoke assertions passed (navigation, filters, recipe dialogs, cooking deductions, meal-plan persistence, shopping-list generation and pantry transfer, localStorage reload).
- Visually checked at 1440px and at a true 390px viewport; no horizontal overflow or console errors.
