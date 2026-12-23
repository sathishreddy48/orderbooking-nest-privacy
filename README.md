# Public policy site

The pages published for Google Play. The first two are the ones Play *requires*
to be publicly reachable over https; the rest round out the site.

| File | Play Console field |
|---|---|
| `privacy-policy.html` | App content → **Privacy policy** |
| `delete-account.html` | App content → **Data deletion** |
| `index.html` | Store listing → **Contact website** |
| `about.html` | — (what the app does today vs what is only planned) |
| `user-guide.html` + `images/user-guide/` | — (**generated** from `docs/06_userGuide/userGuide.md` by `npm run docs:html -- userGuide`; never edit here) |
| `sample-csv.html` + `samples/` | — (one sample CSV per import list, 5 made-up records each; linked from the app's import screens, `SAMPLE_CSV_URL`. `__tests__/sampleCsvFiles.test.js` runs each file through the real importer) |
| `terms.html` | — (linked from the site; not required by Play) |
| `data-safety.html` | — (public mirror of the **Data safety** form answers) |

All are plain static HTML with one shared stylesheet (the user guide carries its own). No JavaScript, no fonts,
no CDN, no analytics — Play reviewers and users read these pages, so they load
nothing third-party.

Every page ends with the same footer row — Home · About the app · User guide · Sample CSV files · Privacy policy ·
Delete account · Terms of service · Data safety, each page omitting itself — so
any page reaches every other. A new page has to be added to all of them.

Every page except the two `verify-*` pages has a side menu, written by hand: a new or renamed `<h2>` needs an `id`, its line
in `<nav class="rail">` and a "Back to top" link before the next one. The look matches the generated docs
(`scripts/docs/template/base.css`): change both together.

`.nojekyll` is required: GitHub Pages runs Jekyll by default, which silently
drops files and folders whose names begin with an underscore. Keep it, and avoid
underscore-prefixed filenames here.

---

## Why this is not served from this repository

GitHub Pages' branch deploy can only serve the repository root or `/docs`.
Neither works here:

- **`OrderBookingApp` is a private repository.** Pages on a private repo needs a
  paid GitHub plan.
- **Publishing it would leak internal material.** `docs/` contains
  `security/Security_Audit_Report.md`, and `license/licenseUtils.js` /
  `utils/backupCrypto.js` carry the obfuscated signing and backup key arrays.

So this folder is the *source*; it gets published from a separate, deliberately
empty public repository that contains nothing else.

---

## Setup

The public repo is **`sathishreddy48/orderbooking-nest-privacy`**, cloned locally
at `~/NEST/MobileApp/orderbooking-nest-privacy`. It holds these pages at its **root** and
nothing else — no licence file (an open-source licence would contradict the
"all rights reserved" footers) and no `.gitignore`.

1. Copy the pages across and push:

   ```bash
   R=~/NEST/MobileApp/orderbooking-nest-privacy; cp site/*.html site/style.css site/.nojekyll $R/ && { [ ! -d site/images ] || cp -R site/images $R/; } && cp -R site/samples $R/ && git -C $R add -A && git -C $R commit -m "Update site pages" && git -C $R push
   ```

   (`site/README.md` is *not* copied — that repo keeps its own.)

2. In that repo: **Settings → Pages → Source: Deploy from a branch → Branch:
   `main`, folder `/ (root)`** → Save. The site is live in a minute or two at:

   ```
   https://sathishreddy48.github.io/orderbooking-nest-privacy/
   ```

3. Confirm the pages load in a private browser window, signed out of GitHub.
   Play rejects a policy URL that 404s or requires a login.

4. If the repo is ever renamed, update `SITE_BASE_URL` in
   [`constants/urls.js`](../constants/urls.js) to match. That single constant
   feeds the in-app links, and the absolute URLs in `PRIVACY_POLICY.md` and this
   README must be changed alongside it.

---

## Updating

`PRIVACY_POLICY.md` (repo root), `screens/PrivacyPolicyScreen.js` and
`privacy-policy.html` say the same thing in three formats and **must be edited
together** — a Data Safety declaration that disagrees with the published policy
is a compliance problem, not just an inconsistency. `data-safety.html` must also
agree with the Data Safety answers in `docs/BUILD/PLAY_STORE_LISTING.md` §9.

Bump the "last updated" date in all three, then re-push this folder (step 1).
This folder is the source; the public repo is a mirror — never edit there first.
