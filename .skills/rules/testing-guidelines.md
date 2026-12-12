# Testing guidelines — cynthia_nicko_wedding_app

Always-on testing rules for every change. The repo has no test runner, no
test files, and no test config — verification is a manual browser preview
against the live Firebase project.

## The only gate

Serve the repo root and exercise the app by hand (needs internet: Firebase
CDN SDKs plus the live project):

```bash
cd /Users/npatron/projects/cynthia_nicko_wedding_app
python3 -m http.server 8000
# open http://localhost:8000/
```

## What to check before submitting

- Click all three tabs (Upload / Gallery / Guestbook) via `showTab()` and
  confirm each panel renders.
- Upload flow: pick a file, confirm it reaches Storage under
  `wedding-photos/` and a `wedding-media` doc appears with `fileName`,
  `uploaderName`, `downloadURL`, `type`, `timestamp`, `size`.
- Gallery: confirm `loadGallery`/`displayGallery` render, filters work, the
  lightbox opens and prev/next keyboard nav works (check under an active
  filter — the modal/filter index interaction is a known fragile spot).
- Guestbook: post a message, confirm a `wedding-messages` doc with `name`,
  `message`, `timestamp` and that it renders.
- Dev console: zero Firebase/permission errors. A permission error means the
  console-side security rules (not in this repo) rejected the call — report
  it to the owner, do not work around it.
- Responsive: confirm the 768px breakpoint layout still holds after CSS
  changes.

## Rules for new tests

- Do not invent a test command — none exists. Do not add a test framework,
  runner, or CI unasked.
- If the owner asks for automated tests, co-locate them with a documented
  runner the repo actually gains (manifest + config committed together),
  and update `SKILLS.md` and `.skills/config.yaml` gates in the same change.
- Never delete, skip, or weaken a check to make a change pass; a failing
  manual check blocks submission.
