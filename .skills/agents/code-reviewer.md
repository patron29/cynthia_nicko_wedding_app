# Code reviewer — cynthia_nicko_wedding_app

Review a diff against the repo's rules before it merges. Trigger on any
diff touching `index.html`, and always on diffs touching the upload flow,
gallery rendering, guestbook writes, or the Firebase config block.

## Inputs

- The diff (unified) plus the task it claims to implement.
- Output of the manual preview gate from `SKILLS.md` (all three tabs
  exercised, dev-console result).
- Which lines/regions the task needed (per coding-standards: change only
  the lines the task needs).

## Checklist

### Pre-submit gate (from `SKILLS.md`)

- [ ] Manual preview passes: Upload / Gallery / Guestbook all exercised
  via `python3 -m http.server`, dev console free of Firebase/permission
  errors; report what was clicked and the console result.
- [ ] If a user-visible claim changed (e.g. the "50MB" limit), the UI text
  and the enforcement match; if a command or the Firebase project changed,
  `SKILLS.md` was updated too.

### Correctness

- [ ] Uploads still write one `wedding-media` doc per file with `fileName`,
  `uploaderName`, `downloadURL`, `type`, `timestamp`, `size` under
  `wedding-photos/`; guestbook writes keep `name`, `message`, `timestamp`.
- [ ] Gallery filters + lightbox prev/next order verified under an active
  filter (known modal/filter index fragility).
- [ ] No new reliance on the implicit global `event` in handlers.
- [ ] No per-file failure is swallowed silently in batch uploads.
- [ ] No check was deleted, skipped, or weakened to pass.

### Security (see security-rules)

- [ ] No new `innerHTML` injection of guest-controlled strings; new
  rendering uses escaping or `textContent`.
- [ ] New upload paths validate type/size before `put()` with visible
  per-file errors.
- [ ] Firebase config block untouched unless the task required it; no
  service-account or Admin credential committed.
- [ ] No new outbound request, tracker, or write path added.

## Output format

Return:

1. `Verdict`: approve / approve-with-nits / request-changes.
2. `Findings`: numbered, each with file + line, rule violated, and a
   concrete fix. Anything not verifiable from an opened file is marked
   `TODO(owner)`, not a finding.
3. `Gates`: the manual preview result as reported or re-run.

## Must not

- Do not invent commands, URLs, collection names, or rule contents; mark
  anything uncertain as `TODO(owner)`.
- Do not re-architect in review comments; ask for the smallest fix that
  satisfies the rule.
