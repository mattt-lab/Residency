# desertvillasoftware.com

Website for Desert Villa Software LLC, served by GitHub Pages from `main` (custom domain in `CNAME`;
`.nojekyll` serves every folder as is, including ones starting with `_`).

- `/` (`index.html`): the company page, with a card per app.
- `/residency/`: Residency's home, support, privacy policy and terms.
- `/support.html`, `/privacy.html`, `/terms.html`: redirects to `/residency/...`. App Store Connect
  and the app still link to these old addresses, so keep them.
- `/404.html`: page not found.
- `/_app-template/`: starting pages for the next app (marked noindex).

## How to add a new app

1. Copy `/_app-template/` to `/<slug>/`. The slug must be lowercase (URLs are case-sensitive on
   GitHub Pages): `/sunsets/`, not `/Sunsets/`.
2. In the copy, replace every `{{APP_NAME}}`, `{{APP_SLUG}}` and `{{APP_STORE_URL}}`, resolve every
   TODO (the privacy policy must match the App Privacy answers in App Store Connect), and remove the
   `noindex` line from each page.
3. Add the app's icons next to its pages (or keep the shared ones) and update the icon links.
4. Add a card for the app to `/index.html`.
5. Add the app to the links in `/404.html`.
