# RouteBoss Jamaica — CodeMage JA

Static website for RouteBoss, published with GitHub Pages.

## GitHub Pages configuration

In **Settings → Pages**, select:
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/ (root)`

The published site root must contain `index.html`. If the root URL displays the repository README while `/index.html` works, verify that Pages is publishing the repository root on the intended branch, then allow the Pages deployment/cache to refresh.

## Site contents

- `index.html` — landing page and game screenshot
- `privacy-policy/index.html` — privacy policy draft
- `terms/index.html` — terms and conditions draft
- `support/index.html` — support page
- `assets/` — supplied RouteBoss screenshot and official CodeMage JA logo
- `favicon.svg`, `robots.txt`, `sitemap.xml`, `404.html` — site metadata and navigation support

## Required before Google Play release

1. Add a real support email address to the Support page and Play Console.
2. Finalize the privacy policy against the exact AdMob SDK, consent flow, Google Play Games and cloud-save configuration actually shipped.
3. Confirm the game's audience/age declaration and advertising configuration in Play Console.
4. Have the Terms & Conditions reviewed for the release markets.
5. Add the Google Play listing URL after publication.

The legal pages are drafts until the final SDK configuration and operator contact details are confirmed. Do not submit them as final store disclosures before that review.

No build tooling, analytics scripts, cookies or third-party JavaScript are used by this static site.
