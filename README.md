# laurenleppert.com

Lauren Leppert’s personal site: software quality experience, selected projects, and contact information. The app catalog, support, and privacy pages live at [leppertlabs.com](https://leppertlabs.com/). Built with Eleventy and Nunjucks; hosted on GitHub Pages at [laurenleppert.com](https://laurenleppert.com/).

## Development

```sh
npm ci
npm start
npm run build
```

The development server uses port 8080 by default. To use another port, run `npm start -- --port=8088`. Build output goes to `_site/` and is ignored by Git. The GitHub Actions workflow builds and publishes that directory when changes reach `main`. `CNAME` and `.nojekyll` are included in the artifact.

## Pages and shared source

| Location | Purpose |
| --- | --- |
| `src/index.njk` | Homepage: introduction, capabilities, selected projects linking to Leppert Labs, experience, personal paragraph, contact |
| `src/apps/rooklet/` | Redirect stubs for the overview, support, and privacy paths, which moved to leppertlabs.com |
| `src/apps/rooklet/rooklet.json` | Rooklet’s Leppert Labs URLs, used by the stub footer |
| `src/_includes/layouts/moved.njk` | Moved-page notice: canonical, noindex, redirect, visible link |
| `src/_includes/layouts/base.njk` | Shared HTML, navigation, footer, fonts, canonical and sharing metadata |
| `src/_data/site.json` | Site identity, email, LinkedIn, default sharing image |
| `src/_data/coastory.json` | Coastory website link |
| `css/base.css`, `css/site.css` | Palette, layout, responsive styling, and focus states |
| `js/theme-init.js`, `js/theme.js` | Early theme initialization and optional persisted preference |
| `src/404.njk`, `src/robots.njk`, `src/sitemap.njk` | Error page and search-engine files |

New app pages belong on Leppert Labs, not here. Coastory continues to link to its existing site.

## Content decisions

- The site presents Lauren’s QA experience and her own products. It does not imply she has had paid app or website development clients.
- Keep contact welcoming without advertising availability. IGS Energy is Lauren’s full-time Senior QA role (2025–present; contractor from December 2025, full-time in 2026); omit the recruiting firm. QA consulting is listed as past work without dates. No services pitch.
- Keep detailed achievements and metrics on LinkedIn. Do not add invented case studies, testimonials, or availability banners.
- Leppert Labs is Lauren’s app studio and the home of app support and privacy. The store accounts have not been converted to the company; do not imply they have.

## Assets and launch follow-ups

- `images/apps/coastory-profile-2026-09.jpg` is Lauren’s profile captured on 12 September 2026, used in both homepage placements.
- `images/apps/rooklet-today-2026-09-15.jpg` is the fresh Rooklet 0.3.0 simulator capture with fictional data, used in all three website placements. See `images/apps/README.md` for provenance.
- `images/social-preview-v2.png` is the 1200 × 630 sharing image with the approved “I make better software…” headline; its new URL lets sharing services pick up the revision. `images/favicon.svg` is the small purple L icon. The original `logo.png` remains as a PNG fallback.
- Rooklet’s overview, beta instructions, support, and privacy policy moved to leppertlabs.com in December 2026. The old paths stay as redirect stubs because shipped app builds link to them; keep them working. Each stub keeps the URL hash, so `#ios-beta` and `#android-beta` links still land on the right panel when JavaScript runs.

The homepage shows Coastory as “Available now” and Rooklet as “In beta”, each with one outbound “Explore” link, plus a line pointing to Games for Gramma and the full Leppert Labs collection. The stylesheet URL includes a content hash so returning visitors receive current styles.

## Verification and publishing

Before publishing, run the production build and inspect home, the Rooklet stubs, and 404 at desktop and mobile widths in both themes. Check the theme across navigation, local links, image loading, and sharing metadata. There are no forms or backend services; contact uses email links.

Do not commit or push without Lauren’s explicit request. A push to `main` publishes the site through the existing workflow. `archive/` contains historical site files and is not built.
