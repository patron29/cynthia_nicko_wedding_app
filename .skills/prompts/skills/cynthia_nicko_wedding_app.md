# cynthia_nicko_wedding_app — project skill playbook

Working playbook for an agent opening the wedding guest photo-share app
repo. Prime sources: `.muse/skills/cynthia_nicko_wedding_app/SKILL.md`
(agent playbook) and `SKILLS.md` (this system's index).

## What it is

Single-page guest app for Cynthia & Nicko's wedding (August 29, 2025):
guests upload photos/videos, browse a shared gallery, and leave guestbook
messages. Repo `patron29/cynthia_nicko_wedding_app`, branch `main`. The
entire app is one self-contained `index.html` (990 lines); the backend is
the live Firebase project `cynthia-nicko-wedding`, config hard-coded in
the page. No README, no manifest, no build step, no tests.

## Stack

- One HTML file: inline CSS + vanilla JS, no framework, no modules.
- Firebase compat SDKs 9.22.1 via gstatic CDN (`firebase-app-compat`,
  `firebase-storage-compat`, `firebase-firestore-compat`).
- Firebase Storage (uploads under `wedding-photos/`) + Firestore
  collections `wedding-media` and `wedding-messages`.
- Firestore/Storage security rules live in the Firebase console, not here.

## Exact commands

None — no install, build, test, or lint commands. Local preview only:

```bash
cd /Users/npatron/projects/cynthia_nicko_wedding_app
python3 -m http.server 8000
# open http://localhost:8000/ and click Upload / Gallery / Guestbook
```

## Where things live

- `index.html` lines 7–453: inline CSS (responsive breakpoint at 768px).
- `index.html` lines 455–575: markup — header, tab buttons, panels, modal.
- `index.html` lines 577–597: Firebase CDN scripts + `firebaseConfig`.
- `index.html` lines 604–628: `showTab()` tab switching.
- `index.html` lines 630–740: upload flow (`handleFiles`, `uploadFiles`).
- `index.html` lines 742–887: gallery + lightbox.
- `index.html` lines 888–961: guestbook (`sendMessage`, `loadMessages`).

## Playbook

1. Confirm `main` and a clean tree; read `index.html` end to end.
2. Note the Firebase project id and the two collections; never assume what
   the console rules allow.
3. Serve and click all three tabs; watch the console for
   Firebase/permission errors.
4. Before any edit, decide whether the change needs the live Firebase
   project and say so in the plan.

## What NOT to do

- Do not invent build/test/lint commands — none exist.
- Do not push to GitHub unless explicitly asked.
- Do not rotate or "fix" the Firebase config unasked; backend changes are
  the owner's call.
