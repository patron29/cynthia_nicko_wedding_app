# Bug analysis prompt — cynthia_nicko_wedding_app

Diagnose a bug in the single-file app. Fill the variables, then run the
steps in order.

## Variables

- `SYMPTOM`: what the user sees, in one paragraph (which tab, what action).
- `CONSOLE`: the dev-console output during the failure, pasted verbatim.
- `SUSPECT`: the function or region believed responsible, if known.

## Steps

1. Read `SKILLS.md`, the rules in `.skills/rules/`, and the `index.html`
   regions for the failing tab (tabs: `showTab` lines 604–628; upload
   630–740; gallery 742–887; guestbook 888–961) before hypothesizing.
2. Reproduce via the manual preview (`python3 -m http.server`, open `/`,
   click the failing tab) and capture the console output into `CONSOLE`.
3. Classify the failure: (a) JS/DOM bug in `index.html`, (b) Firebase
   permission error from console-side rules, (c) network/CDN failure
   loading the compat SDKs, or (d) data-shape drift in `wedding-media` /
   `wedding-messages` docs. For (b), report the evidence and stop — rules
   are the owner's call.
4. Check the known fragile spots first: `innerHTML` rendering of guest
   strings, missing upload type/size validation, the single try/catch
   upload loop, modal/filter index ordering under an active filter, and
   implicit-global-`event` handlers.
5. State the root cause with file + line evidence, then propose the
   smallest fix that satisfies the rules.
6. Re-run the manual preview for the failing tab plus the other two tabs
   and report the console result.

## Output format

Return:

1. `Classification`: (a), (b), (c), or (d) with one-line justification.
2. `Root cause`: file + line evidence.
3. `Fix`: the smallest change, with before/after line spans.
4. `Verification`: preview steps re-run and console result.
