# M1 — Stability & macOS Fidelity

**Status:** commits 1–8 and 11 landed; 9–10 held pending sleep/wake verification
**Branch:** `m01-stability-and-macos-fidelity`
**Base:** `bdf1045` (`feat(wm): add monocle_focus_behaviour to gate monocle cycling`)
**Scope:** 31 files, ~481 insertions / ~229 deletions

## What this milestone is

The fork was "not behaving its best". This milestone is the result of auditing the whole
tree for real defects and then chasing down the two severe runtime failures that surfaced
while testing the audit fixes on real hardware.

Two themes run through all of it, which is where the name comes from:

**Stability** — the daemon could hang outright (a lock/main-queue deadlock on display
switch), could wedge itself permanently (a stuck pause flag after sleep), and could lose
the user's windows (hidden off-screen with nothing left to restore them). These are the
failures that made the fork feel unreliable rather than merely buggy.

**macOS fidelity** — komorebi-for-mac is a port of a Windows window manager, and the port
left seams behind. Widgets still shelled out to `cmd.exe`. A rect helper named `contains`
was implemented as *intersects*. Window ids were truncated to 16 bits for an AppKit call.
The system's own sleep/wake notifications were declared but never subscribed to. Closing
these seams is what makes the fork behave like a macOS application instead of a Windows one
wearing a macOS coat.

> **On the name.** `m01-stability-and-macos-fidelity` describes the theme rather than the
> date or version, which is what makes it useful to search for later. If you prefer a
> different scheme — `m01-2026-05-audit`, `milestone-1-hardening`, or simply `m01` — the
> folder rename is the only change needed; nothing links to it by path except the table in
> [`../README.md`](../README.md).

## The documents

Each document is one planned commit. They are ordered so the low-risk, self-contained
fixes land first and the two invasive runtime fixes land last, which keeps a bisect useful.

| # | Document | Theme |
| --- | --- | --- |
| 01 | [Window manager correctness](01-window-manager-correctness.md) | Logic defects in core WM operations |
| 02 | [Monitor, window and border geometry](02-monitor-window-border-geometry.md) | Coordinate/geometry and border lifecycle bugs |
| 03 | [Configuration and state reporting](03-configuration-and-state-reporting.md) | Config applied asymmetrically; state under-reported |
| 04 | [Status bar defects](04-status-bar-defects.md) | Bar crashes and display errors |
| 05 | [Windows platform leftovers](05-windows-platform-leftovers.md) | `cmd.exe` invocations in a macOS port |
| 06 | [CLI fixes](06-cli-fixes.md) | `start --config` passthrough, new `debug-window` |
| 07 | [Display switch deadlock](07-display-switch-deadlock.md) | **Severe:** daemon hangs on display change |
| 08 | [Sleep, wake and window loss](08-sleep-wake-and-window-loss.md) | **Severe:** breaks after sleep; windows vanish |
| 09 | [Lint and schema hygiene](09-lint-and-schema-hygiene.md) | Clippy, `f32` fallback, generated artefacts |

## Commit plan

Using the repo's existing conventional-commit style. Every landed commit was verified to
build on its own, so the series is bisectable.

| # | Status | Subject | From |
| --- | --- | --- | --- |
| 1 | landed | `fix(wm): correct core window management logic defects` | 01 |
| 2 | landed | `fix(wm): correct monitor, window and border geometry` | 02 |
| 3 | landed | `fix(wm): apply configuration consistently and report full state` | 03 |
| 4 | landed | `fix(bar): correct widget crashes and display defects` | 04 |
| 5 | landed | `fix(bar): replace leftover Windows shell invocations` | 05 |
| 6 | landed | `fix(cli): pass --config through to komorebi correctly` | 06 |
| 7 | landed | `feat(cli): add debug-window subcommand` | 06 |
| 8 | landed | `fix(wm): avoid deadlock between wm lock and main dispatch queue` | 07 |
| 9 | **held** | `fix(wm): pause on display sleep and resync on wake` | 08 |
| 10 | **held** | `fix(wm): restore windows before removing a disconnected monitor` | 08 |
| 11 | landed | `chore: resolve lint warnings and refresh generated artefacts` | 09 |

Commits are identified by subject rather than SHA on purpose: this series is rebased before
it lands, so any hash written down here goes stale immediately. `git log --oneline` is the
source of truth.

Commits 9 and 10 remain **uncommitted in the working tree** — four files
(`notification_center_listener.rs`, `process_event.rs`, `monitor_reconciliator.rs`,
`window.rs`) — until sleep/wake is exercised on hardware. Everything else is committed.

Commits 9 and 10 are split because they fix *different* bugs that happen to share a
trigger: 9 stops the daemon breaking after sleep, 10 stops windows being lost. Either is
useful without the other, and keeping them separate makes a future bisect meaningful.

Documents 01–03 each bundle several independent one-line fixes. If you want finer
granularity, every document's "Changes" table maps one row to one self-contained edit, so
any row can be lifted into its own commit without untangling anything.

## Verification status

Be precise about what has actually been proven, because the groups differ.

**Verified on macOS (whole milestone, 2026-09-14):** `cargo build --workspace` succeeds,
`cargo clippy --workspace` is clean for this repo's crates, and `check_schema_docs.py`
reports 0 missing across both schemas. That run also surfaced three clippy warnings that the
sandbox toolchain (1.97.1) could not see — two were pre-existing lints new in clippy 1.98,
one was ours. All three are fixed; see [document 09](09-lint-and-schema-hygiene.md).

| Group | Build & lint | Real hardware |
| --- | --- | --- |
| Docs 01–06 (audit fixes) | ✅ macOS: build, 91/91 tests, fmt, clippy, schema | ⚠️ Not individually exercised |
| Doc 07 (deadlock) | ✅ macOS: build, clippy, schema | ✅ Confirmed — display switching no longer hangs |
| Docs 08–09 (sleep/wake, lint) | ✅ macOS: build, clippy, schema | ❌ **Not yet verified** — needs a sleep/wake cycle |

**Cleared on macOS (2026-09-14):**

- ✅ `cargo test --workspace` — **91/91 passing** (88 `komorebi` + 3 `komorebi-bar`)
- ✅ `cargo fmt --check` — clean
- ✅ `just jsonschema` — the hand-written schema entries were confirmed against the
  generator. `monocle_focus_behaviour` reproduced byte-identically and `schema.bar.json`
  came back with no diff; only key *ordering* differed in three spots, and the regenerated
  file is what is committed. See [document 09](09-lint-and-schema-hygiene.md).

**Still outstanding — one item:**

- ❌ **Sleep/wake behaviour on hardware.** The only part of this milestone with no
  real-world evidence, and also the most invasive (threading and lifecycle state). Test
  plan is in [document 08](08-sleep-wake-and-window-loss.md). Commits 9 and 10 should be
  held until this passes; commits 1–8 and 11 are unaffected by it.

## Known gaps

Deliberately **not** fixed in this milestone, recorded so they are not rediscovered as new:

- **Append-only rule reloads.** `apply_globals` only adds identifier rules and display
  index preferences on reload; deleting one from `komorebi.json` does not take effect
  until restart. Changing this risks discarding rules added at runtime via `komorebic`,
  so it needs a deliberate decision about precedence rather than a quiet fix.
- **`WindowInfo::validated` rejects `y == 0`.** This conflates "at the global origin" with
  "invalid". It plausibly filters system UI on purpose; changing it risks managing windows
  that should be left alone.
- **Toolchain-dependent lints.** Clippy is clean on 1.97 and 1.98, but newer releases
  introduce new lints — 1.98 surfaced two that 1.97 could not see. Expect occasional
  cleanup on toolchain bumps rather than treating a clean run as permanent.
- **The notification channel is `bounded(20)` with `try_send`.** Under a storm of display
  reconfiguration events, notifications can still be dropped silently. Document 08 makes
  this far less likely to matter (the wake handler forces a resync), but coalescing or
  debouncing the channel would be the durable fix.
