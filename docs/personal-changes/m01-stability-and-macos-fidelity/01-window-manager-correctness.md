# 01 — Window manager correctness

**Planned commit:** `fix(wm): correct core window management logic defects`
**Crate:** `komorebi`
**Files:** `window_manager.rs`, `workspace.rs`, `process_command.rs`, `process_event.rs`

Seven independent logic defects in core window-management operations, found by auditing the
fork's recent feature work and the code paths around it. Each is self-contained; each row in
the table below can become its own commit if you want finer granularity.

## Changes

| # | Defect | Location |
| --- | --- | --- |
| 1.1 | "Cycle next floating window" moved backwards and could panic | `window_manager.rs :: focus_floating_window_in_cycle_direction` |
| 1.2 | `clear-workspace-rules` deleted unrelated rules | `process_command.rs :: ClearWorkspaceRules`, `ClearNamedWorkspaceRules` |
| 1.3 | Cross-workspace container swap validated the wrong index | `window_manager.rs :: swap_containers` |
| 1.4 | Directional focus/resize ignored inherited layout options | `workspace.rs`, `window_manager.rs` |
| 1.5 | Finder stole focus from monocle/floating-only workspaces | `process_event.rs :: process_event` (Destroy) |
| 1.6 | `stop --ignore-restore` was silently dropped while paused | `process_command.rs :: read_commands_uds` |
| 1.7 | `focused-container-kind` could never report Monocle or Floating | `process_command.rs :: StateQuery::FocusedContainerKind` |

---

### 1.1 — Floating window cycling went the wrong way and could panic

**Symptom.** With three or more floating windows, "cycle focus next" either did nothing
(release builds) or crashed the daemon (debug builds). Mid-list it moved to the *previous*
window instead of the next.

**Root cause.** The `CycleDirection::Next` arm decremented:

```rust
CycleDirection::Next => {
    if idx == len - 1 { target_idx = Some(0) }
    else { target_idx = Some(idx - 1) }   // should be idx + 1
}
```

From index `0`, `0usize - 1` underflows — a panic in debug, and `usize::MAX` in release,
which makes the subsequent `.get()` return `None` so the command silently does nothing. The
sibling `Previous` arm was already correct.

**Fix.** `idx - 1` → `idx + 1`.

**Note.** This is a faithful port of the same bug in upstream komorebi, so it is a genuine
divergence from upstream rather than a fork regression. Worth flagging if these changes are
ever offered upstream.

**Verification.** Put a workspace into the floating layer with 3+ floating windows, focus
the first, and run `komorebic cycle-focus next` repeatedly. Focus should advance forward and
wrap, with no panic.

---

### 1.2 — `clear-workspace-rules` deleted rules it should not have

**Symptom.** Clearing the rules for one workspace also cleared rules belonging to other
monitors and other workspaces.

**Root cause.** An inverted De Morgan. The retain predicate was:

```rust
workspace_rules.retain(|r| {
    r.monitor_index != monitor_idx && r.workspace_index != workspace_idx
});
```

`retain` keeps elements for which the predicate is true, so a rule survived only if *both*
indices differed. Every rule that matched on *either* index alone was deleted.

**Failure scenario.** With rules on `(monitor 0, workspace 0)` for Slack and
`(monitor 1, workspace 0)` for Chrome, running `komorebic clear-workspace-rules 0 0` also
silently deleted the Chrome rule, because it shares the workspace index.

**Fix.** Negate the conjunction so only the exact pair is removed:

```rust
workspace_rules.retain(|r| {
    !(r.monitor_index == monitor_idx && r.workspace_index == workspace_idx)
});
```

Applied identically in `ClearNamedWorkspaceRules`, which had the same predicate.

**Verification.** Add rules for `(0,0)` and `(1,0)`, run `komorebic clear-workspace-rules 0 0`,
confirm via `komorebic state` that the `(1,0)` rule survives.

---

### 1.3 — Cross-workspace swap validated the wrong container index

**Symptom.** Latent. A cross-workspace `swap-container` with explicit indices could either
skip a legitimate swap or panic.

**Root cause.** The target-side guard probed the *origin's* index inside the *target*
workspace:

```rust
let target_container_is_valid = /* ...target workspace... */
    .containers()
    .get(origin_container_idx)   // should be target_container_idx
    .is_some();
```

Two ways this goes wrong. If the target workspace happens to have a container at
`origin_container_idx` but not at `target_container_idx`, the guard passes and the later
`containers_mut().insert(target_container_idx, …)` panics on the `VecDeque`. Conversely, a
legitimate swap is skipped when `target_container_idx` is valid but `origin_container_idx`
is not present in the target.

**Fix.** Validate `target_container_idx`.

**Note.** Also mirrors upstream.

---

### 1.4 — Directional focus and resize ignored inherited layout options

**Symptom.** On workspaces that inherit layout options from the fork's newer
`layout_defaults` / `layout_options_rules` features, directional focus jumped to the wrong
neighbour, or fell through to cross-monitor logic from a non-edge container. Resizing
operated on geometry that did not match what was drawn.

**Root cause.** An asymmetry introduced when `effective_layout_options()` was added.
`Workspace::update()` *renders* using `effective_layout_options()`, which resolves the
threshold rules and the global `layout_defaults` cascade. But three other call sites still
read the raw `layout_options` field, which is `None` for a workspace that only inherits:

- `workspace.rs :: new_idx_for_direction` — directional adjacency
- `window_manager.rs` — the directional-validity check before a move
- `window_manager.rs` — the resize path, including the `layout.calculate` used to derive
  the unaltered geometry

Layout options change directional adjacency (grid edge detection, scrolling columns), so the
window manager was reasoning about a different layout than the one on screen.

**Fix.** Promoted `effective_layout_options` from private to `pub(crate)` and used it at all
four sites, so geometry and navigation always agree.

**Risk.** This deliberately changes navigation behaviour for workspaces that inherit options
— that is the point. Workspaces with explicit per-workspace `layout_options` are unaffected,
because for them `effective_layout_options()` returns the same value as the raw field.

---

### 1.5 — Finder stole focus from monocle and floating-only workspaces

**Symptom.** With a workspace whose only window was in monocle mode (or which held only
floating windows), an unrelated background app closing or hiding a window would yank focus
to Finder.

**Root cause.** The `Destroy` handler decided the workspace was empty with:

```rust
if self.focused_workspace()?.containers().is_empty() { … activate_finder() }
```

`new_monocle_container` moves the container *out* of `containers()`, so a monocled workspace
reports zero containers while very much having a visible window. The same holds for a
workspace with only floating windows.

**Fix.** Use the existing `Workspace::is_empty()` helper, which already accounts for
`containers`, `monocle_container`, `maximized_window` and `floating_windows`.

---

### 1.6 — `stop --ignore-restore` was ignored while paused

**Symptom.** After `komorebic toggle-pause` (or the automatic pause on screen lock), a plain
`komorebic stop` worked but `komorebic stop --ignore-restore` was silently dropped.

**Root cause.** The paused-state allowlist in `read_commands_uds` predates the split of
`StopIgnoreRestore` out of `Stop`, and was never updated:

```rust
SocketMessage::TogglePause | SocketMessage::State
| SocketMessage::GlobalState | SocketMessage::Stop => …
```

**Fix.** Added `SocketMessage::StopIgnoreRestore` to the allowlist.

---

### 1.7 — `focused-container-kind` could never report Monocle or Floating

**Symptom.** `komorebic query focused-container-kind` returned `None`, `Single` or `Stack`
even when a monocle or floating window was focused — so bar widgets and status scripts
consuming it got wrong data.

**Root cause.** The query only inspected `focused_container()`. Because the monocled
container is extracted from `containers()`, the query either reported `None` (apparently
empty workspace) or described whatever *background* container the focus index happened to
point at. `WindowKind::Monocle` exists and monocle state is tracked, so the information was
available but never consulted.

**Fix.** Check monocle first, then whether the foreground window is one of the workspace's
floating windows, then fall back to the existing container logic:

```rust
if workspace.monocle_container.is_some() { "Monocle" }
else if /* foreground window is a floating window */ { "Floating" }
else { /* None | Single | Stack as before */ }
```

**Risk.** This adds two new possible return values to a query that consumers may be matching
on. Anything doing an exhaustive match on the old three values will need updating — which is
the correct outcome, since those consumers were previously being told something false.
