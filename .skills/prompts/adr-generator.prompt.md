# ADR generator prompt — cynthia_nicko_wedding_app

Draft a new Architecture Decision Record from a proposal. Fill the
variables, then run the steps in order. Note: this repo has no `docs/adr/`
tree yet — the first ADR creates it.

## Variables

- `PROPOSAL`: the decision to record, in one paragraph.
- `STATUS`: `Proposed` (flip to `Accepted` when agreed).
- `DATE`: today's date, YYYY-MM-DD.
- `NUMBER`: next free ADR number (see step 2).

## Steps

1. Read `SKILLS.md`, `.skills/config.yaml`, the rules in
   `.skills/rules/`, `.muse/skills/cynthia_nicko_wedding_app/SKILL.md`,
   and `index.html` before drafting. Every path, collection name, line
   span, SDK version, and command in the ADR must come from those files
   or from source you open — never invent; mark anything uncertain as
   TODO(owner). Console-side Firebase rules are not in the repo and must
   never be stated as fact.
2. Pick the next free ADR number: highest `NNNN` in the `docs/adr/` index
   plus one, zero-padded to 4 digits (`0001` if the tree does not exist
   yet — create `docs/adr/README.md` as the index in the same change).
3. Draft the ADR with exactly these sections:
   `Status / Date / Context / Decision / Consequences / Alternatives
   considered`. Status starts as `STATUS`.
4. In Context, describe the forces using real evidence: cite the
   `index.html` regions, collections (`wedding-media`, `wedding-messages`),
   Storage prefix (`wedding-photos/`), and SDK version involved.
5. In Decision, state the concrete mechanism: which lines, functions,
   collections, or Firebase project settings change.
6. In Consequences, include operational follow-through: preview steps,
   console-rule updates the owner must confirm, and doc updates the
   decision requires.
7. In Alternatives, record at least one rejected option with the reason it
   lost. Do not propose architectures the repo has rejected (check
   existing ADRs first).
8. Add the ADR row to the index in `docs/adr/README.md` and report the
   new file path.
