# laurenleppert.com

**Repository:** https://github.com/laurenleppert/laurenleppert

**Stack:** Eleventy 2 + Nunjucks → GitHub Pages; custom domain via `CNAME`.

## Purpose and approved positioning

One-page calling card (6 December 2026): who Lauren is, her current role (Senior QA Analyst at IGS Energy), what she works on, a brief experience list, a “What I build” showcase of Coastory (app building is a big part of who she is) with only a small “See more of what I make at Leppert Labs” link under it pointing to **leppertlabs.com**. Do not mention Games for Gramma here: Lauren sees it as a footnote, not a showcase (Leppert Labs, her one-person app studio, repo at `/Users/velocicoder/Repos/leppertlabs`) and contact. Keep it light and easy to grow later; Lauren may expand it. It is not a portfolio and must not read as available for hire. Coastory links to **coastory.app**. New app pages belong on Leppert Labs, not here.

- Lauren has built her own apps and websites, but has not been hired to design them for clients. Do not imply client development work.
- Do not advertise availability or add hiring banners, testimonials, invented case studies, or achievement statistics. LinkedIn holds the detailed résumé.
- **IGS Energy**, **2025–present**, **Senior QA Analyst** (full-time since 1 November 2026). Do not mention the earlier contracting arrangement or the recruiting firm. **QA consulting is removed entirely**; do not add it back.
- Preserve approved personal wording (starts “Most of what I build starts with something I care about…”) and AI workflow wording (starts “I use AI across the QA process…”).
- The approved homepage headline is “I make better software, whether I’m testing it or building it.” Use rounded Fredoka lettering. The hero shows Lauren’s photo (`images/profile.jpg`) beside the text; without it the first-person copy feels like the site talking. The phone art and the “made by me” note were dropped in the calling-card rework.
- Do not use em dashes in public site copy, page titles, sharing metadata, or image text. Use ordinary sentences, commas, colons, or a vertical bar for title separators.
- Rooklet’s **Android beta** links were approved for publication on 13 September 2026. The overview’s Android button leads to `#android-beta`: join the Google Group, opt into the test, then install from Google Play using the same account. The verified links live in `androidBeta` in its directory data. The **iOS beta** TestFlight link was approved for publication and verified on 15 September 2026. The overview’s matching iOS and Android buttons lead to their respective instruction panels. The URL lives in `iosBeta.joinUrl` in the same directory data; `src/_data/rooklet.js` also exposes that data globally. Keep both platforms described as beta. The homepage no longer shows Rooklet; Coastory shows “Available now”. Keep beta buttons and joining instructions on each app’s page; Coastory’s beta access lives on `https://coastory.app/`. Rooklet’s overview has matching iOS and Android instruction panels, with `#ios-beta` and the preserved `#android-beta` anchors. Source-grounded product copy and privacy facts were obtained from Claude on 11 September 2026. Current public scope includes rough week/month planning and optional habits, meals, and movement. Do not equate a visible habit card with mandatory participation, or promise lossless changes or device-exclusive storage when platform backup can apply. Do not invent release, platform, or pricing claims. All modules, including habits, remain optional to use.
- Leppert Labs is the customer-facing brand and Leppert Labs LLC the legal name. The Apple and Google store accounts have **not** been converted to the company. Do not advertise services, and do not mention employer-related reasons for the company.
- **Rooklet** (6 December 2026): Lauren does not want to advertise it. It is off the homepage and off Leppert Labs, but `/apps/rooklet/`, `/apps/rooklet/support/` and `/apps/rooklet/privacy/` stay published here, unchanged, because shipped builds and the Play Console link to them.
- Personal-site contact links use **me@laurenleppert.com**. Rooklet contact, support, and policy pages use **lauren@velocicoder.dev**, supplied by `appEmail` in its directory data. Do not replace the global site email for an app-specific change.
- Rooklet privacy policy and publication were explicitly approved on 12 September 2026 for `/apps/rooklet/privacy/`, using the existing app contact. The page and Rooklet footer link are present. Terms and LLC operator details still need approved content; do not invent them.

## Workflow

- **Do not commit or push unless explicitly asked.** A push to `main` publishes via GitHub Actions.
- Preserve existing dependencies and hosting. `_site/` is generated and ignored.
- Build and inspect in a browser before handing off changes. Check desktop/mobile, both themes, local navigation, image loading, and keyboard focus.
- `npm ci` installs, `npm start` serves, `npm run build` builds. An alternate preview port uses `npm start -- --port=8088`.

## Source map

- `src/index.njk`: homepage.
- `src/apps/rooklet/`: overview, inherited app data, and support.
- `src/_includes/layouts/base.njk`: metadata and shared shell.
- `src/_includes/layouts/app-information.njk`: support and future approved policy documents.
- `src/_includes/partials/`: navigation and footer.
- `src/_data/site.json`: contact, identity, default sharing metadata.
- `css/base.css`: shared color tokens and reset. `css/site.css`: all layout and component styling.
- `js/theme-init.js`: pre-paint theme. `js/theme.js`: accessible toggle, safe persistence, system preference changes.
- `images/apps/`: local app icons and screenshots. `images/social-preview-v2.png`: current sharing graphic. `images/favicon.svg`: small icon.
- `archive/`: historical assets, excluded from the build.

## Design and assets

Purple light/dark palettes, Manrope for professional text, Fredoka for the name, homepage headline, and selected personal/product headings. Patrick Hand is no longer used on the homepage. Preserve compact phone imagery on mobile, readable longform pages, and the quiet contact wording.

Both Coastory previews use **Lauren’s profile**, freshly captured from Coastory 0.9.3 (18) on 12 September 2026. Keep Lauren’s profile for profile screenshots; use the sample data and verified CC0/public-domain photos for other Coastory website and store screenshots. Rooklet’s Today image is a 15 September 2026 simulator capture of 0.3.0 (4), with fictional example tasks and the Today / Plan / Tasks / Notes bar. Asset provenance lives in `images/apps/README.md`.

The site works as static HTML without JavaScript; only the theme preference is enhanced. Fonts come from Google Fonts as in the previous site. See README for policy-page integration and launch follow-ups.

---

When you require my approval or input, end your message with exactly:
WAITING_FOR_APPROVAL
Do not continue until I respond.
