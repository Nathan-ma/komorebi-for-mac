# 09 — Lint and schema hygiene

**Planned commit:** `chore: resolve lint warnings and refresh generated artefacts`
**Crates:** `komorebi`, `komorebi-bar`
**Files:** `window.rs`, `window_manager.rs`, `monitor.rs`, `static_config.rs`, `animation/mod.rs`, several bar widgets, `schema.json`, `schema.bar.json`, `nix/komorebi-options.nix`

No behaviour changes in this document — except the schema and nix additions, which close a
real configuration gap. Everything else is warning cleanup, verified to be semantically
identical.

## Changes

| # | Change | Kind |
| --- | --- | --- |
| 9.1 | `monocle_focus_behaviour` added to the JSON schema and the nix module | gap |
| 9.2 | Missing schema docstrings added | hygiene |
| 9.3 | Clippy warnings resolved | hygiene |
| 9.4 | `float_literal_f32_fallback` warnings resolved | hygiene |

---

### 9.1 — `monocle_focus_behaviour` was missing from the schema and nix module

**Gap.** The fork added `StaticConfig.monocle_focus_behaviour` in commit `bdf1045` without
regenerating the derived artefacts. Consequences:

- Anyone using the documented `"$schema"` URL got a validation error in their editor for a
  perfectly valid field.
- nix module users could not set the option **at all** — every other WM-level field, such as
  `cross_boundary_behaviour`, is present.

**Fix.** Added the property and its `$defs` entry to `schema.json`, and the corresponding
`lib.mkOption` to `nix/komorebi-options.nix`, both matching the shape of the existing
`cross_boundary_behaviour` entries (`anyOf` + `$ref` + `default`, and a
`nullOr (enum [...])` respectively).

> **These edits were originally made by hand** — the generator (`just jsonschema`) runs
> `komorebic static-config-schema`, and `komorebic` transitively depends on the macOS-only
> `komorebi` crate, so it cannot run off macOS.
>
> **✅ Confirmed against the generator on macOS.** `just jsonschema` reproduced the
> `monocle_focus_behaviour` property and its `$defs` entry byte-identically, and
> `schema.bar.json` came back with no diff at all. The only discrepancy was key *ordering*
> in the three `PerAnimationPrefixConfig` copies: schemars emits `title` before
> `description`, whereas the hand edit placed `description` first. JSON object key order
> carries no meaning, but the committed file is a generated artefact and must match
> generator output exactly, or every future `just jsonschema` yields a spurious diff — so
> the regenerated file is what is committed.

---

### 9.2 — Missing schema docstrings

The repo ships its own consistency checker, `check_schema_docs.py`, which was reporting two
missing entries. Both are now fixed at the Rust source (the durable fix) *and* mirrored into
the committed schema JSON:

- **`StorageDisplayName`** (`komorebi-bar/src/widgets/storage.rs`) — the enum had documented
  variants but no type-level docstring. Added `/// Display name format for storage disks`.
- **`PerAnimationPrefixConfig::Prefix`** (`komorebi/src/animation/mod.rs`) — an untagged enum
  whose object variant had no title, which schema-aware editors need in order to display it.
  Added `#[cfg_attr(feature = "schemars", schemars(title = "Prefix"))]`.

`python3 check_schema_docs.py` now reports **0 missing** across both schemas and exits 0.

---

### 9.3 — Clippy warnings

All pre-existing, all in `#![warn(clippy::all)]` scope. Each was checked to be behaviour-
preserving before applying:

| Location | Lint | Change |
| --- | --- | --- |
| `window.rs :: From<&CFDictionary> for WindowInfo` | `manual_filter` | `.and_then(\|s\| if s.is_empty() { None } else { Some(s) })` → `.filter(\|s\| !s.is_empty())` |
| `window_manager.rs` (layout rules) | `unnecessary_sort_by` | `sort_by(\|a, b\| a.0.cmp(&b.0))` → `sort_by_key(\|a\| a.0)` |
| `monitor.rs` (×2, directional container insert) | `collapsible_match` | `if/else` inside a match arm → match guard |
| `static_config.rs` (ASC loading) | `collapsible_match` | `match path.extension()` + inner `if` → `if let … && …` let-chain |
| `komorebi-bar/src/widgets/storage.rs` | `collapsible_if` | nested `if` → `&& let Err(error) = …`, matching the pattern already used in `cpu.rs` and `battery.rs` |
| `monitor_reconciliator.rs` (maximised-window restore) | `collapsible_if` | nested `if` → `&& let Err(error) = …` — **lands with commit 10**, since it is inside code that commit introduces |
| `monitor.rs :: remove_workspaces` | `drain_collect` | `self.workspaces_mut().drain(..).collect()` → `std::mem::take(self.workspaces_mut())` |
| `window_manager.rs :: retile_all` | `manual_slice_fill` | `for resize in &mut … { *resize = None; }` → `resize_dimensions.fill(None)` |

The `monitor.rs` guards deserve a note: each `else` branch did exactly what the `_` arm
already did, which is what makes collapsing into a guard safe. That was verified by reading
both arms rather than trusting the lint.

Two entries here were introduced by this milestone: the `storage.rs` one (removing the old
label-parsing lines in [document 04](04-status-bar-defects.md) left a nestable `if`) and the
`monitor_reconciliator.rs` one (the restore sweep added in
[document 08](08-sleep-wake-and-window-loss.md)).

**On `drain_collect` and `manual_slice_fill`.** Both are pre-existing and were *not* visible
during development — they are newer lints that only exist in clippy 1.98, while the sandbox
toolchain is 1.97.1. They surfaced on the first macOS verification run. Worth remembering
that a clean local clippy does not guarantee a clean one on a newer toolchain.

`std::mem::take` is equivalent to `drain(..).collect()` for correctness — both leave the
source empty and return every element. The difference is only that `take` hands back the
original allocation instead of building a second one, which is the point of the lint.

**Result.** `cargo clippy --workspace` is now clean for this repo's own crates on both 1.97
and 1.98.

---

### 9.4 — `float_literal_f32_fallback` warnings

Rust is phasing out the `f32` fallback for float literals in this position; it currently
warns and will eventually be a hard error. Ten occurrences in `komorebi-bar`, all the stroke
width argument to `Stroke::new`:

`selected_frame.rs` (×4), `widgets/applications.rs`, `widgets/komorebi.rs` (×3),
`widgets/komorebi_layout.rs`, `widgets/time.rs`

Fix in every case was the compiler's own suggestion — `1.0` → `1.0_f32`. Identical generated
code; this is purely about surviving a future Rust release.

---

## Verification

```bash
cargo clippy --workspace        # no warnings from our code
cargo fmt --check               # clean
python3 check_schema_docs.py    # 0 missing, exit 0
just jsonschema && git diff schema.json schema.bar.json   # confirm the hand edits
```
