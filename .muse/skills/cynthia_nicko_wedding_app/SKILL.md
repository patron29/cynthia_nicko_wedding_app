# cynthia_nicko_wedding_app — agent skill

Working playbook for an agent opening the wedding guest photo-share app repo.
There is no `README.md`, `AGENTS.md`, or `CONTRIBUTING.md`; this skill is the
only written guide.

## What it is

Single-page guest app for Cynthia & Nicko's wedding (August 29, 2025):
guests upload photos/videos, browse a shared gallery, and leave guestbook
messages. Repo: `patron29/cynthia_nicko_wedding_app`, branch `main`
(HEAD `e4587c5`, a merge of two web-edit PRs). The entire app is one
self-contained `index.html` (990 lines); the backend is a live Firebase
project (`cynthia-nicko-wedding`, config hard-coded in the page).

## Stack

- One HTML file: inline CSS + vanilla JS, no framework, no modules.
- Firebase compat SDKs 9.22.1 via gstatic CDN (`firebase-app-compat`,
  `firebase-storage-compat`, `firebase-firestore-compat`).
- Firebase Storage (uploads under `wedding-photos/`) + Firestore
  collections `wedding-media` and `wedding-messages`.
- No `package.json`, no manifest, no build step, no tests, no backend code
  in the repo. Firestore/Storage security rules live in the Firebase
  console, not here.

## Exact commands

None — the repo has no install, build, test, or lint commands.

Local preview only (needs internet: Firebase CDN SDKs plus the live
Firebase project):

```bash
cd /Users/npatron/projects/cynthia_nicko_wedding_app
python3 -m http.server 8000
# open http://localhost:8000/ and click Upload / Gallery / Guestbook
```

## Where things live

- `index.html` — the whole app:
  - Lines 7–453: inline CSS (tabs, upload area, gallery grid, message
    cards, modal, responsive breakpoint at 768px).
  - Lines 455–575: markup — header, three tab buttons, upload/gallery/
    messages tab panels, media modal.
  - Lines 577–597: Firebase CDN scripts + `firebaseConfig` (apiKey,
    authDomain, projectId, storageBucket, messagingSenderId, appId,
    measurementId — normal client-side Firebase config, committed).
  - Lines 604–628: `showTab()` tab switching (lazy-loads gallery/messages).
  - Lines 630–740: upload flow (`handleFiles`, `uploadFiles`) — Storage
    `put()` then a `wedding-media` Firestore doc per file (`fileName`,
    `uploaderName`, `downloadURL`, `type`, `timestamp`, `size`).
  - Lines 742–887: gallery (`loadGallery`, `displayGallery`,
    `filterGallery`, stats, `openModal`/`navigateModal` lightbox with
    keyboard nav).
  - Lines 888–961: guestbook (`sendMessage`, `loadMessages`) on the
    `wedding-messages` collection (`name`, `message`, `timestamp`).

## Bootstrap (agent run steps)

1. `ls -la`, `git status`, `git log --oneline -5` — confirm `main` at
   `e4587c5` and a clean tree.
2. Read `index.html` end to end (990 lines, single file — no skimming via
   grep alone).
3. Note the Firebase project id (`cynthia-nicko-wedding`) and the two
   Firestore collections; rules are not in the repo, so do not assume
   what they allow.
4. Serve with `python3 -m http.server` and open `/`; click all three tabs
   and watch the dev console for Firebase/permission errors.
5. Before any edit, decide whether the change needs the live Firebase
   project (uploads, gallery, messages all do) and say so in the plan.

## Buff up (concrete improvements from inspection)

- **XSS holes (real):** `displayGallery` and `loadMessages` inject
  `uploaderName`, `fileName`, `name`, and `message` via `innerHTML`.
  Escape them or build those nodes with `textContent`.
- **No upload validation:** the UI claims "up to 50MB each" but nothing
  checks type or size client-side; add a size/type guard before `put()`.
- **No upload progress or per-file errors:** one `await` loop with a
  single try/catch — a mid-batch failure is silent per file. Add progress
  and per-file status.
- **Modal/filter index bug:** `openModal(index)` takes an index into the
  filtered list but `navigateModal` re-derives the list and calls
  `openModal(currentModalIndex)` positionally — verify prev/next order
  under an active filter.
- **Fragile tab/filter handlers:** `showTab`/`filterGallery` rely on the
  implicit global `event`; pass the button explicitly instead.
- **Aging Firebase SDKs:** compat 9.22.1 from CDN — migrate to the modular
  v10+ SDKs (or at least a pinned newer compat) when touching the JS.
- **Missing repo hygiene:** add `README.md` (what/where/Firebase project),
  `AGENTS.md`, `.gitignore`, and document the Firestore/Storage rules
  (export and commit them, or record that they live only in console).
- **Secrets note:** the committed `apiKey` is ordinary public Firebase
  client config, but access control lives entirely in console rules —
  never weaken or share rule edits without the owner, and never commit
  service-account keys.

## What NOT to do

- Do not invent build/test/lint commands — none exist.
- Do not push to GitHub unless explicitly asked.
- Do not rotate or "fix" the Firebase config unasked; backend changes are
  the owner's call.
