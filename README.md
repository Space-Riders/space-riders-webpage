# Space Riders website

The page for Space Riders, a game in development: a landing page, a support
page with the feedback form, and their stylesheet. Static HTML, no build
step.

## Published at

GitHub Pages serves `main` from the repo root:
<https://space-riders.github.io/space-riders-webpage/>

| Page | Address | Used as |
|---|---|---|
| `index.html` | `…/space-riders-webpage/` | The store's Marketing URL |
| `support.html` | `…/space-riders-webpage/support.html` | The store's Support URL, and the game's support link |

If a page is renamed or the site moves, change the game's links in the same
release, and keep the old address answering until the builds that use it
are gone.

## Editing

- `index.html` is the landing page, the **Launch Bay**: the game's hangar
  art full screen, then how it plays, the power-ups, the fourteen worlds,
  collecting, online races and support. `style.css` styles both pages.
  Preview with `python3 -m http.server` in this folder, then
  <http://127.0.0.1:8000/>; check a laptop's and a phone's width, with the
  console free of errors.
- **Name only what the game really does.** Until it is on a store the page
  says "In development" and "Coming soon"; when it ships, replace the badge
  with the store's official badge linking to its listing.
- The look is the game's own **Ice & Violet** theme (its loading screen and
  menus): dark navy, angled frosted-glass panels with clipped corners, thin
  ice-blue and violet edges, Barlow Condensed italic. Like the game it is
  **dark only**; the palette is the `:root` block in `style.css`. If the
  game's theme changes, change it here too.
- The fonts are the game's Barlow and Barlow Condensed (Open Font License),
  copied from its `vendor/fonts` into `fonts/`, so no request goes to a font
  service and the privacy policy needs no entry for one. Only the four weights
  the site uses are here.
- `support.html` holds the questions people ask most, the contact email and
  the feedback form. The form posts to the same endpoint and contract the
  game will use, documented in
  [space-riders-feedback](https://github.com/Space-Riders/space-riders-feedback),
  and the report becomes an issue in the game's private repo. It sends the
  version as `? via website`. The function only answers browsers from this
  site's origin (`https://space-riders.github.io`), so the form fails from a
  local preview or if the site moves to another domain: add the new origin
  to `ALLOWED_ORIGINS` in the function first.
- The icons are the game's (`assets/icon-512.png` in the game repo):
  `icon-512.png`, `apple-touch-icon.png` (180 px) and `favicon.png` (64 px),
  linked in both pages' heads. If the game's icon changes, export them again.
- Images go in `images/` as WebP at quality 86 (`cwebp -q 86`, or a browser
  canvas's `toDataURL('image/webp', 0.86)` where cwebp is missing), made from
  the same sample data as the store's screenshots and the master design
  canvas, never from someone else's work. `bay-*` is the game's loading-screen
  art, `world-*` its world pictures (`assets/portal`), `power-*` its power-up
  icons, and `race-*` frames of the game driving itself (`?auto=1`) on sample
  data. `og.jpg` (1200 × 630) is the link preview for social sites, and stays
  a JPEG because some of them do not show WebP.
- The footer links to the Impressum, privacy policy and terms of use in the
  public
  [space-riders-legal-docs](https://github.com/Space-Riders/space-riders-legal-docs)
  repo. If those pages move, update the links here too.
- `.nojekyll` makes Pages serve the files exactly as committed.
