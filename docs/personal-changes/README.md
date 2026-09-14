# Personal Changes

This directory documents the changes made in this fork
([`Nathan-ma/komorebi-for-mac`](https://github.com/Nathan-ma/komorebi-for-mac)) on top of
upstream [`LGUG2Z/komorebi-for-mac`](https://github.com/LGUG2Z/komorebi-for-mac).

It exists because a fork accumulates context that the diff alone does not carry: *why* a
change was made, what the user-visible symptom was, what the root cause turned out to be,
and how to tell whether the fix actually worked. Reading `git log` a year from now will
tell you what changed; these documents tell you why it needed to change.

## How this is organised

Work is grouped into **milestones**. A milestone is a batch of related work that was
developed and verified together, and that lands as one coherent set of commits.

| Milestone | Folder | Status |
| --- | --- | --- |
| M1 — Stability & macOS Fidelity | [`m01-stability-and-macos-fidelity/`](m01-stability-and-macos-fidelity/) | Complete — 11 commits, verified on hardware |
| M2 — Application Grouping | [`m02-application-grouping/`](m02-application-grouping/) | In progress |

Each milestone folder contains:

- a `README.md` — the milestone overview, the commit plan, and verification status;
- one numbered document per planned commit, each covering a single theme.

## Document conventions

Every change document follows the same shape so they stay comparable:

- **Symptom** — what a user actually observes. If there was no observable symptom (e.g.
  a latent bug found by audit), that is stated explicitly.
- **Root cause** — the specific defect, referenced by file and function.
- **Fix** — what was changed and why that approach was chosen.
- **Risk / blast radius** — what else could be affected.
- **Verification** — how to confirm the fix, by hand or by test.

Code is referenced as `file.rs :: function_name` rather than by line number, because line
numbers rot as soon as anything above them shifts.

## Relationship to the upstream docs

Everything under `docs/` other than this directory is upstream documentation that feeds the
MkDocs site. This directory is **fork-local** and deliberately excluded from the site: the
`nav:` block in `mkdocs.yml` is an explicit list, so these files are never published. If you
ever run `mkdocs build --strict`, expect "not included in the nav" warnings for this tree —
that is intended, not a misconfiguration.
