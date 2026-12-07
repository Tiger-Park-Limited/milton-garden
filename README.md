# Milton’s Garden

A bilingual English and Bengali website for a private family farmhouse in Vottopur, Sonargaon, Bangladesh.

Live site: https://tiger-park-limited.github.io/milton-garden/

## Files

- `index.html`: page content, search metadata, and Place structured data.
- `assets/css/style.css`: responsive layout, Bengali typography, and reduced-motion support.
- `assets/js/main.js`: English and Bengali translations, language preference, mobile navigation, and accessible photo viewer.
- `assets/img/`: garden photographs and the tree-and-pond logo. `logo.svg` is the editable master; PNG variants serve sharing and app icons.
- `assets/video/pond.mp4`: original pond video, played only on request.

## Preview

Run `python3 -m http.server 8765` in this directory, then open http://localhost:8765. No build or installation is required. The page also opens directly from `index.html`.

## Edit content

Bengali content is included in the HTML for the initial page and for visitors without JavaScript. Each translated element has a `data-i18n` key; update the matching English and Bengali entries in the `translations` object in `assets/js/main.js`, and the Bengali fallback in the HTML. Image descriptions and accessibility labels use `data-i18n-alt`, `data-i18n-title`, and `data-i18n-aria-label`.

Bengali is the default language regardless of browser language. An explicit selection of Bengali or English is remembered when browser storage is available. Earlier automatically saved browser-language values are ignored. Storage restrictions do not prevent language switching.

The address and map coordinates retain the original site’s information. Travel time is not guaranteed. This is a private residence, with visits by invitation only and no commercial booking service.

## Publish

Review the updated site, commit these files, and push to the repository’s publishing branch (`main`). GitHub Pages will publish the changes. 

## Music section

The music section includes a short Bengali excerpt from Tagore’s “Gram Chhara Oi Ranga Matir Path,” attributed to Rabindranath Tagore and linked to Gitabitan, Bichitra 14 on Bengali Wikisource. The Bengali excerpt stays in its original language in both site languages. Song links open the selected performances on YouTube; no audio autoplays.

- Hemanta Mukherjee: https://www.youtube.com/watch?v=WokdY5gYsIU
- Phalguni Mookhopadhayay: https://www.youtube.com/watch?v=aUTLHpT9_Ro

## Bengali typography

Bengali text uses a locally hosted copy of Kalpurush, designed by Tanbin Islam Siyam. The original font is distributed unmodified from https://github.com/potasiyam/Kalpurush/tree/master/release, with its license in `assets/fonts/OFL.txt`. English uses DM Sans and Fraunces; the original Bengali lyric uses Kalpurush in both language modes.
