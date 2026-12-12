# Security rules — cynthia_nicko_wedding_app

Always-on security rules for every change. Access control lives entirely
in Firebase console rules, which are not in this repo.

## Secrets and config

- The committed `firebaseConfig` in `index.html` (lines 577–597: apiKey,
  authDomain, projectId, storageBucket, messagingSenderId, appId,
  measurementId) is ordinary public Firebase client config — expected to be
  in the page, not a leak.
- Never commit service-account keys, Admin SDK credentials, or console
  session tokens. Never rotate or "fix" the Firebase config unasked.
- Never weaken or share Firestore/Storage rule edits without the owner.

## Input handling

- Escape or `textContent`-render all guest-controlled strings (`uploaderName`,
  `fileName`, `name`, `message`) — `displayGallery` and `loadMessages`
  currently inject several of these via `innerHTML` (12 `innerHTML` uses in
  the file), which is a real XSS hole. New code must not add more.
- Validate uploads client-side before `put()`: the UI claims "up to 50MB
  each" but nothing enforces type or size. Any new upload path must check
  both and reject with a visible per-file error.

## Backend trust

- Assume the console-side rules are the only enforcement: the page is fully
  public, so any write the page can make, anyone can make. Do not rely on
  client-side checks for protection — they are UX, not security.
- Do not assume what the rules allow; a permission error in the console is
  evidence about the rules, to be reported, not worked around.
- No new unauthenticated write path (new collection, new Storage prefix,
  new Cloud Function call) without the owner confirming the console rules
  cover it.

## Privacy

- Guest photos, names, and messages are real people's data. Do not add
  analytics, trackers, or extra outbound requests that would exfiltrate
  them. Do not copy production guest content into commits, issues, or
  screenshots shared outside the owner.
