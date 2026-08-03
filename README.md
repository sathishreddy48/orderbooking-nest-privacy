# orderbooking-nest-privacy

Public legal and data pages for **Order Booking App** by NEST Logistics, served
with GitHub Pages. Google Play checks two of these URLs during review, so they
must stay publicly reachable over https with **no login**.

Live at <https://sathishreddy48.github.io/orderbooking-nest-privacy/>

| Page | Play Console field |
|---|---|
| `privacy-policy.html` | App content &rarr; **Privacy policy** |
| `delete-account.html` | App content &rarr; **Data deletion** |
| `terms.html` | — (linked from the site; not required by Play) |
| `data-safety.html` | — (public mirror of the **Data safety** form answers) |
| `index.html` | Store listing &rarr; **Contact website** |

`style.css` is the only asset the pages load. There is no JavaScript, no CDN, no
web font and no analytics — deliberately, since these pages are read by Play
reviewers and by users deciding whether to trust the app.

`.nojekyll` must stay: without it GitHub Pages runs Jekyll, which drops files
whose names begin with an underscore.

## Publishing

Settings &rarr; Pages &rarr; **Deploy from a branch** &rarr; `main` / `/ (root)`.
After a push, confirm both Play URLs load in a private window while signed out of
GitHub — Play rejects a policy URL that 404s or asks for a login.

## Editing

The source of truth for these pages is the `site/` directory of the private
`OrderBookingApp` repository. Edit there and copy across, so the app's three
privacy-policy copies (`PRIVACY_POLICY.md`, `screens/PrivacyPolicyScreen.js` and
`site/privacy-policy.html`) stay in step — a Data Safety declaration that
disagrees with the published policy is a compliance problem, not just an
inconsistency. Bump the "last updated" date on every page you touch.

&copy; 2026 NEST Logistics. All rights reserved.
