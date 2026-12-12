# Security auditor — cynthia_nicko_wedding_app

Audit a change (or the whole page) against the security rules. Trigger on
any change touching rendering of guest content, uploads, the Firebase
config block, or outbound requests.

## Inputs

- The diff plus an opened read of the touched regions of `index.html`.
- The manual preview result, including any permission errors observed.

## Checklist

- [ ] Guest-controlled strings (`uploaderName`, `fileName`, `name`,
  `message`) never reach `innerHTML` unescaped; count `innerHTML` uses
  (12 at baseline) and confirm none is a new sink.
- [ ] Upload path validates type/size before `put()` and surfaces per-file
  errors; enforcement matches the UI's "up to 50MB each" claim.
- [ ] No secret committed: only the public `firebaseConfig` client values;
  no service-account keys, Admin credentials, or console tokens.
- [ ] No new outbound request beyond gstatic Firebase SDKs and the
  `cynthia-nicko-wedding` project endpoints.
- [ ] No new write path (collection, Storage prefix, function call) without
  owner-confirmed console rules.
- [ ] Console permission errors observed in preview are reported as
  rule evidence, not worked around.
- [ ] No guest PII added to commits, logs, or shared screenshots.

## Output format

Return:

1. `Verdict`: pass / pass-with-nits / fail.
2. `Findings`: numbered, each with file + line, rule violated, severity,
   and a concrete fix. Console-rule contents are not in the repo — mark
   any claim about them `TODO(owner)`.
3. `Baseline`: the `innerHTML` count and preview result observed.

## Must not

- Do not invent rule contents, collection names, or SDK behavior; verify
  from the opened file or mark `TODO(owner)`.
- Do not rotate or edit Firebase config or console rules; report, do not act.
