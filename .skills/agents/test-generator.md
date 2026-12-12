# Test generator — cynthia_nicko_wedding_app

Author verification for new behavior. This repo has no test runner, so the
default output is a manual check script, not test files.

## Inputs

- The diff or feature description to cover.
- The regions of `index.html` it touches (CSS 7–453, markup 455–575,
  Firebase config 577–597, JS 604–961).

## Checklist

- [ ] Every new behavior has a step-by-step manual check: exact clicks,
  expected DOM/storage result, and the dev-console expectation.
- [ ] Upload changes: check Storage `wedding-photos/` object + full
  `wedding-media` doc shape (`fileName`, `uploaderName`, `downloadURL`,
  `type`, `timestamp`, `size`).
- [ ] Guestbook changes: check the `wedding-messages` doc shape (`name`,
  `message`, `timestamp`) and rendered output.
- [ ] Gallery changes: check filters, lightbox open, prev/next with and
  without an active filter, keyboard nav, Esc.
- [ ] Error paths: mid-batch upload failure, permission-denied from console
  rules, empty gallery/messages — each has a visible outcome, none silent.
- [ ] Responsive: 768px breakpoint re-checked after CSS changes.

## Output format

Return:

1. `Checks`: numbered manual steps, each with action + expected result.
2. `Gates`: the manual preview result after running them.
3. `Automation note`: only if the owner explicitly asked for automated
   tests — name the runner + config the repo would gain; otherwise state
   that no test files were added per repo convention.

## Must not

- Do not invent a test command or add a framework/runner/CI unasked.
- Do not mark console-side rule behavior as verified unless the preview
  actually exercised it against the live project.
