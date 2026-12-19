# Contributing to Wedding Photos & Messages

These rules apply to everyone who changes this repository, people and AI
assistants alike. Assistants also follow the numbered rules in
[`.skills/rules/`](.skills/rules); this page is the short version for a
change from start to finish.

## Before you start

- Read [README.md](README.md).
- Check whether a decision record in [docs/adr/](docs/adr/README.md)
  already covers what you plan to change.
- Check `protected` in [.skills/config.yaml](.skills/config.yaml). Some
  files may only be changed under a stated condition.

## Making a change

1. **Branch** from the default branch. Name it for the change:
   `fix/...`, `feat/...`, `docs/...`, `chore/...`. Do not commit to the
   default branch directly.
2. **Keep it small.** One logical change per pull request. Leave unrelated
   clean-ups out; note them instead.
3. **Look at it in a browser.** There are no automated tests; follow TG-19 in
   [testing-guidelines.md](.skills/rules/testing-guidelines.md).
4. **Update the documents** your change makes untrue, in the same change,
   and add a line under `## [Unreleased]` in [CHANGELOG.md](CHANGELOG.md)
   for anything a user or operator could notice.
5. **Record significant decisions** as a decision record. See
   [docs/adr/README.md](docs/adr/README.md).

## Commit messages

- A short subject in the imperative, saying what the change does:
  `fix: release the hold when checkout is abandoned`.
- An optional conventional prefix: `feat:`, `fix:`, `docs:`, `test:`,
  `refactor:`, `chore:`.
- A body that says why, when the reason is not obvious from the subject.

## Before you submit

Every gate passes. Run them all, every time:

```bash
python3 .skills/scripts/validate.py
```

Then check:

- [ ] The changed pages were looked at on a phone-sized and a wide screen.
- [ ] No secret, credential or environment value is in the diff. New
      environment variables are added to `.env.example` by NAME only.
- [ ] Documents and the changelog are updated.
- [ ] The diff contains only this change.

If a gate was already failing before your change, say so in the pull
request and show that it fails without your change. Do not hide it and do
not fix it in the same pull request unless that is the task.

## Review and merge

- Describe what changed, why, and how you verified it. Say plainly what you
  did not verify.
- A change to `index.html` or `firebase-rules-proposal/` needs the owner's
  review before it merges.
- Merging to the default branch and deploying need the owner's go-ahead.

## Reporting a security problem

Do not open a public issue. Tell the repository owner privately, with where the
problem is and how it can be reached, and without including any secret
value. See [.skills/rules/security-rules.md](.skills/rules/security-rules.md).
