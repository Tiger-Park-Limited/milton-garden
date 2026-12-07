# Milton’s Garden

A bilingual English and Bengali website for a private family farmhouse in Vottopur, Sonargaon, Bangladesh.

Live site: https://tiger-park-limited.github.io/milton-garden/

## Files

- `index.html`: page content, search metadata, and Place structured data.
- `assets/css/style.css`: responsive layout, Bengali typography, and reduced-motion support.
- `assets/js/main.js`: English and Bengali translations, language preference, mobile navigation, and accessible photo viewer.
- `assets/img/`: original photos and identity assets.
- `assets/video/pond.mp4`: original pond video, played only on request.

## Preview

Run `python3 -m http.server 8765` in this directory, then open http://localhost:8765. No build or installation is required. The page also opens directly from `index.html`.

## Edit content

English content is included in the HTML for visitors without JavaScript. Each translated element has a `data-i18n` key; update the matching English and Bengali entries in the `translations` object in `assets/js/main.js`, and the English fallback in the HTML. Image descriptions and accessibility labels use `data-i18n-alt`, `data-i18n-title`, and `data-i18n-aria-label`.

Language selection follows the browser language on the first visit and remembers the visitor’s selection when browser storage is available. Storage restrictions do not prevent language switching.

The address and map coordinates retain the original site’s information. Travel time is not guaranteed. This is a private residence, with visits by invitation only and no commercial booking service.

## Publish

Review the updated site, commit these files, and push to the repository’s publishing branch (`main`). GitHub Pages will publish the changes. This local copy has not been published.
