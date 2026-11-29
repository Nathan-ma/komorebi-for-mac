# M2 — Application Grouping

**Status:** in progress
**Base:** M1 (`m01-stability-and-macos-fidelity`)

## What this milestone is

M1 was about making the fork behave correctly. M2 is about making it arrange windows the
way you actually want them without manual fiddling every session.

The theme is **grouping**: komorebi already knows how to decide *where* a window goes
(`workspace_rules`), but says nothing about how windows are *arranged* once they get there,
or how to treat different instances of the same application differently. Everything in this
milestone fills in that second half.

## The documents

| # | Document | Theme |
| --- | --- | --- |
| 01 | [Stack rules](01-stack-rules.md) | Always stack configured applications together |
| 02 | [Limited workspace rules](02-limited-workspace-rules.md) | Cap how many windows a workspace rule moves |

## Commit plan

| # | Status | Subject | From |
| --- | --- | --- | --- |
| 1 | landed | `feat(wm): stack configured applications together` | 01 |
| 2 | **pending** | `feat(wm): cap how many windows a workspace rule moves` | 02 |

As in M1, commits are identified by subject rather than SHA, since the series is rebased
before it lands.

## Verification status

| Change | Build & lint | Real hardware |
| --- | --- | --- |
| Doc 01 (stack rules) | ✅ builds, tests type-check, fmt clean | ✅ Confirmed working |
| Doc 02 (limited rules) | ✅ builds, tests type-check, fmt clean | ❌ **Not yet tested** |

## Generated artefacts

`stack_rules` adds a config field, so both generated files need refreshing:

```bash
just jsonschema   # schema.json
just nixgen       # nix/komorebi-options.nix — see note below
```

`stack_rules` was regenerated into `schema.json`; `limited_workspace_rules` and the
`max_instances` field on `WorkspaceMatchingRule` still need a fresh run.

`schema.json` was regenerated properly. The nix option was added **by hand**, because
`just nixgen` needs `nix` and `schemars-nixgen` available. It mirrors the existing
`ignore_rules` shape (`attrsOf (listOf matchingRule)` rather than `listOf matchingRule`,
since stack rules are a named map). **Worth confirming with a real `just nixgen` run** — the
same hand-edit in M1 turned out to be correct in content but differed in key ordering.
