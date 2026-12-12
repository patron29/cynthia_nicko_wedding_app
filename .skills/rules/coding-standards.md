# Coding standards — cynthia_nicko_wedding_app

Always-on rules for every change. The whole app is one self-contained
`index.html` (990 lines): inline CSS + vanilla JS, no framework, no
modules, no build step.

## Language and strictness

- Vanilla JS (script tags in `index.html`) + inline CSS. No compiler, no
  bundler, no lint gate — keep it that way; do not add a build step unasked.
- Change only the lines the task needs. The file has clear regions (CSS
  lines 7–453, markup 455–575, Firebase config 577–597, tab/upload/gallery/
  guestbook JS 604–961); keep edits inside the relevant region.
- Never weaken what little structure exists: keep tab switching in
  `showTab()`, uploads in `handleFiles`/`uploadFiles`, gallery rendering in
  `loadGallery`/`displayGallery`, guestbook in `sendMessage`/`loadMessages`.

## Imports and module layout

- No modules or imports beyond the three Firebase compat SDK 9.22.1 CDN
  scripts (`firebase-app-compat`, `firebase-storage-compat`,
  `firebase-firestore-compat` from gstatic). Do not add a framework, a
  second SDK major, or an npm manifest unasked.
- Client/backend boundary: the browser page is the only client; the backend
  is the live Firebase project `cynthia-nicko-wedding` (Storage uploads
  under `wedding-photos/`, Firestore collections `wedding-media` and
  `wedding-messages`). Firestore/Storage security rules live in the
  Firebase console, not in this repo — never assume what they allow, and
  never commit rule edits without the owner.

## Domain conventions

- **Uploads:** one Firestore `wedding-media` doc per file with `fileName`,
  `uploaderName`, `downloadURL`, `type`, `timestamp`, `size`. The UI claims
  "up to 50MB each" — any size/type guard added must match that claim.
- **Guestbook:** one `wedding-messages` doc per message with `name`,
  `message`, `timestamp`.
- **Rendering user content:** never inject `uploaderName`, `fileName`,
  `name`, or `message` via `innerHTML` — escape or build nodes with
  `textContent` (`displayGallery` and `loadMessages` have known XSS holes
  here; do not repeat the pattern).
- **Event handlers:** pass the button explicitly instead of relying on the
  implicit global `event` (`showTab`/`filterGallery` currently rely on it;
  new handlers must not).
- **Logging:** no `console.*` left in shipped code beyond genuine error
  reporting; never log the Firebase config values or guest PII beyond what
  the UI already displays.

## Third-party usage limits

- Only the Firebase compat SDKs 9.22.1 via gstatic CDN may load. Do not add
  analytics, trackers, or additional CDNs unasked.
- No asset/remote-source allowlist exists in-repo; every remote fetch is a
  Firebase CDN or Firebase project call.
