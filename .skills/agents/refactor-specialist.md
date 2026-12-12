# Refactor specialist — cynthia_nicko_wedding_app

Perform safe cleanups inside the single-file app. Trigger on duplication,
fragile handlers, or readability work in `index.html`.

## Inputs

- The smell to fix, with file + line evidence from an opened read of
  `index.html`.
- The manual preview result before the change (baseline behavior).

## Checklist

- [ ] Behavior preserved: upload doc shapes, gallery/filter/modal order,
  guestbook doc shapes, and the 768px breakpoint all unchanged.
- [ ] Known-good targets preferred: replace implicit-global-`event`
  handlers with explicit button args; replace `innerHTML` guest-string
  injection with escaping/`textContent`; split the single try/catch upload
  loop into per-file status.
- [ ] No region move without a reason: CSS stays lines 7–453, markup
  455–575, Firebase config 577–597, tab/upload/gallery/guestbook JS in
  their existing functions.
- [ ] No framework, module system, bundler, or SDK major change smuggled
  in; compat 9.22.1 stays unless the task is the SDK migration.
- [ ] Firebase config values byte-identical unless the task required a
  change (owner's call).
- [ ] Manual preview re-run after the change; behavior diff explicitly
  reported as none.

## Output format

Return:

1. `Change`: what moved/renamed/split, with before/after line spans.
2. `Behavior proof`: the preview steps re-run and their results.
3. `Left alone`: nearby smells deliberately not touched, with one-line
   reasons.

## Must not

- Do not re-architect (no file split, no build step, no backend) unasked.
- Do not "fix" the Firebase config or console-side rules; those are the
  owner's call.
