# Site overview

The Barber Spot is a demo site for a fictional barbershop, made by DFW Software Consulting to show prospective clients. It has no framework, no build step, no dependencies and no backend. See [README.md](../../README.md) for the pitch and the live-demo note.

## Layout

- `index.html`: the whole site as one page (hero, service marquee, services, pricing, barbers, gallery, reviews, call-to-action band, booking form, contact, plus a mobile quick-action bar).
- `assets/css/style.css`: design tokens as CSS custom properties in `:root` (for example `--ink`, `--cream`, `--brass`) plus all styles.
- `assets/css/flaticon.min.css` and `assets/fonts/flaticon.ttf`: the icon font. Treat as vendor files.
- `assets/js/script.js`: all behaviour, one file, no modules.
- `assets/images/`: photos used by the page.

## Behaviour in `assets/js/script.js`

Sections are commented blocks, in order: mobile nav toggle (Escape closes it, and it closes when the viewport grows to desktop width), header and back-to-top on scroll, mobile quick-action bar, nav scroll-spy, scroll-reveal on `.reveal` elements, pricing filter (`[data-filter-btn]` / `[data-filter]`), "Book with <barber>" preselect, form validation, open-now status, and the hero stats count-up.

- Hooks are `data-*` attributes (`data-navbar`, `data-nav-toggler`, `data-header`, `data-filter`, `data-open-status`, `data-action-bar`, `data-book-barber`, `data-count`). Renaming one in the HTML means renaming it in the script.
- `data-open-status` can be on several elements (contact card, hero pill, CTA band pill). The script fills all of them and toggles `is-open` / `is-closed` on each (the CSS dot and pulse key off that). Elements with `data-open-short` get a short label ("Open now" / "Closed right now"); only the contact card copy carries `aria-live`, so keep it that way to avoid repeated announcements.
- Mobile action bar (`data-action-bar`, below 768px): an IntersectionObserver shows it once `#home` has scrolled above the viewport and hides it while `#appointment` is in view or the mobile nav is open. It sets `bar-on` on `<body>`, which lifts the back-to-top button above it.
- `data-book-barber="Rico|Dre|Eli"` on the team-card links sets `#b-barber` to that name before the page scrolls to `#appointment`. The names must match the select's option values.
- `data-count` / `data-suffix` / `data-decimals` on the hero stats drive the count-up; the markup text is the final value and is restored exactly at the end. Skipped under `prefers-reduced-motion`.
- The today row also gets `aria-current="date"`.
- Form validation is shared via `wireForm`. The booking form (`#booking-form`) and newsletter form (`#newsletter-form`) only validate and show a success message. Nothing is sent anywhere.
- Opening hours live in the `hours` object in the script (day number to `[open, close]`, `null` for closed). The hours table in `index.html` carries matching `data-day` rows. Change both together.
- Motion respects `prefers-reduced-motion`: CSS keyframes (hero load-in, Ken Burns, marquee, pulse, price filter fade) live in a `prefers-reduced-motion: no-preference` block, and the script's `reduceMotion` flag skips reveal and count-up.
- Decorative extras (marquee, noise texture, CTA band) are CSS and inline SVG only. The only added external resource is the Playfair Display italic weights in the existing Google Fonts link (pull quote, review quotes, one tagline).

## Running and deploying

- Open `index.html` or run a static server from the repo root (`python3 -m http.server 8000`).
- All asset paths are relative so the site also works under a repository sub-path.
- It is published as a static site by GitHub Pages. There is no CI and no lint or test config in the repo.

## Conventions

- All business details, prices and reviews are placeholders. Do not add real personal data.
- Branch work goes through pull requests into `main`.
