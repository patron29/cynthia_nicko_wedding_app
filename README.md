# Cynthia & Nicko's Wedding — Photos & Messages

Single-file static web app (`index.html`) for guests to upload photos and
videos and leave guestbook messages. Uses the Firebase client SDKs
(Storage + Firestore, 9.22.1 compat builds from the gstatic CDN) directly
from the browser. There is no build step, bundler, or server code.

## Requirements

- A modern web browser.
- Python 3 (for the local static server below) or any other static file
  server. No packages to install — there is no `package.json` or lockfile.

## Run locally

Serve the repo root as static files and open the page:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser. The app loads
`index.html` and connects to Firebase from the client. That is the real
project: the gallery and guestbook show real guest data, and anything you send
is saved there.

No install or build command is needed: `index.html` is the production
artifact as-is.

## Configuration

The Firebase web config is inline in `index.html` (the `firebaseConfig`
object next to the "REPLACE THIS WITH YOUR FIREBASE CONFIG" comment).
That config is the public Firebase web config — it identifies the
Firebase project and is safe to serve to browsers by design. It is not
a private server secret. Real access control lives in the Firebase
console under Firestore Rules and Storage Rules for the
`cynthia-nicko-wedding` project; keep those rules restrictive. A
proposal is in `firebase-rules-proposal/`; it is not active.

No `.env` file is read by the app. `.env` files are gitignored; see
`.env.example` for the note above. Do not commit server secrets here.

## Deploy

This is a static site: deploy the repo root (containing `index.html`)
with no build command. GitHub Pages publishes `main` at
https://patron29.github.io/cynthia_nicko_wedding_app/, so merging to `main`
is the release. A second copy is on Vercel at
https://cynthia-nicko-wedding-app.vercel.app; check both after a release.

## Checks

AI coding assistants start at [SKILLS.md](SKILLS.md); changes follow
[CONTRIBUTING.md](CONTRIBUTING.md).

There is no test or lint command configured in this repo. Production
verification is: the static serve above returns `index.html` with
HTTP 200 and the page renders the Upload / Gallery / Guestbook tabs.
Firebase Storage/Firestore reachability depends on the live Firebase
project and its security rules.
