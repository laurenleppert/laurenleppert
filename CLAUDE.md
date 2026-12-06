# laurenleppert.com

**Repository:** https://github.com/laurenleppert/laurenleppert

**Stack:** Eleventy 2 + Nunjucks → GitHub Pages; custom domain via `CNAME`.

## Purpose and approved positioning

Personal site combining established QA experience, a short selected-projects section, and approachable contact information. The full app catalog, app support, and app privacy policies live at **leppertlabs.com** (Leppert Labs, Lauren’s one-person app studio, repo `laurenleppert/leppertlabs`). Coastory links to **coastory.app**. Rooklet and Games for Gramma link to their Leppert Labs pages.

- Lauren has built her own apps and websites, but has not been hired to design them for clients. Do not imply client development work.
- Do not advertise availability or add hiring banners, testimonials, invented case studies, or achievement statistics. LinkedIn holds the detailed résumé.
- **IGS Energy** is Lauren’s full-time Senior QA role, **2025–present**: she joined as a contractor in December 2025 and converted to full-time in 2026. **QA consulting** is past work shown without dates; do not invent an end date. Omit the recruiting firm’s name. No consulting or services pitch.
- Preserve approved personal wording (starts “Most of what I build starts with something I care about…”) and AI workflow wording (starts “I use AI across the QA process…”).
- The approved homepage headline is “I make better software, whether I’m testing it or building it.” Use rounded Fredoka lettering, with a small handwritten “made by me” note beside the app previews and no arrow on that note.
- Do not use em dashes in public site copy, page titles, sharing metadata, or image text. Use ordinary sentences, commas, colons, or a vertical bar for title separators.
- Rooklet’s overview, beta instructions, support, and privacy policy moved to `https://leppertlabs.com/apps/rooklet/` in December 2026. `/apps/rooklet/`, `/apps/rooklet/support/`, and `/apps/rooklet/privacy/` here are **redirect stubs that must keep working**, because shipped Rooklet builds link to them. Each stub has a canonical to its Labs page, `noindex`, a script redirect that keeps the `#ios-beta` / `#android-beta` anchor, a meta refresh fallback, and a visible link. Homepage badges: Coastory “Available now”, Rooklet “In beta”. Do not invent release, platform, or pricing claims.
- Leppert Labs is the customer-facing brand and Leppert Labs LLC the legal name. The Apple and Google store accounts have **not** been converted to the company; do not imply they have. Do not mention employer-related reasons for the company.
- Personal-site contact links use **me@laurenleppert.com**. App contacts live on Leppert Labs and use **lauren@leppertlabs.com**.
- The Rooklet privacy policy text (approved 12 September 2026) now lives in the leppertlabs repo; only its contact address changed.

## Workflow

- **Do not commit or push unless explicitly asked.** A push to `main` publishes via GitHub Actions.
- Preserve existing dependencies and hosting. `_site/` is generated and ignored.
- Build and inspect in a browser before handing off changes. Check desktop/mobile, both themes, local navigation, image loading, and keyboard focus.
- `npm ci` installs, `npm start` serves, `npm run build` builds. An alternate preview port uses `npm start -- --port=8088`.

## Source map

- `src/index.njk`: homepage.
- `src/apps/rooklet/`: redirect stubs to leppertlabs.com, with directory data for the footer.
- `src/_includes/layouts/moved.njk`: moved-page notice used by the stubs.
- `src/_includes/layouts/base.njk`: metadata and shared shell.
- `src/_includes/partials/`: navigation and footer.
- `src/_data/site.json`: contact, identity, default sharing metadata.
- `css/base.css`: shared color tokens and reset. `css/site.css`: all layout and component styling.
- `js/theme-init.js`: pre-paint theme. `js/theme.js`: accessible toggle, safe persistence, system preference changes.
- `images/apps/`: local app icons and screenshots. `images/social-preview-v2.png`: current sharing graphic. `images/favicon.svg`: small icon.
- `archive/`: historical assets, excluded from the build.

## Design and assets

Purple light/dark palettes, Manrope for professional text, Fredoka for the name, homepage headline, and selected personal/product headings. Patrick Hand is used only for the “made by me” note. Preserve compact phone imagery on mobile, readable longform pages, and the quiet contact wording.

Both Coastory previews use **Lauren’s profile**, freshly captured from Coastory 0.9.3 (18) on 12 September 2026. Keep Lauren’s profile for profile screenshots; use the sample data and verified CC0/public-domain photos for other Coastory website and store screenshots. Rooklet’s Today image is a 15 September 2026 simulator capture of 0.3.0 (4), with fictional example tasks and the Today / Plan / Tasks / Notes bar. Coastory is shown as released. Asset provenance lives in `images/apps/README.md`.

The site works as static HTML without JavaScript; only the theme preference is enhanced. Fonts come from Google Fonts as in the previous site. See README for policy-page integration and launch follow-ups.

---

When you require my approval or input, end your message with exactly:
WAITING_FOR_APPROVAL
Do not continue until I respond.
