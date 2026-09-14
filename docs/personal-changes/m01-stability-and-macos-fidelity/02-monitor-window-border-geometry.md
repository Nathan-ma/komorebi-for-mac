# 02 — Monitor, window and border geometry

**Planned commit:** `fix(wm): correct monitor, window and border geometry`
**Crate:** `komorebi`
**Files:** `core_graphics/mod.rs`, `border_manager/mod.rs`, `border_manager/ns_window.rs`, `monitor_reconciliator.rs`

Four defects in the layer that maps macOS geometry and display topology onto komorebi's
model. All four are porting seams rather than design problems.

## Changes

| # | Defect | Location |
| --- | --- | --- |
| 2.1 | `contains` was implemented as *intersects*, so straddling windows were managed twice | `core_graphics/mod.rs :: contains_rect` |
| 2.2 | Floating window borders were destroyed every cycle, or never drawn | `border_manager/mod.rs :: handle_notifications` |
| 2.3 | Window ids were truncated to 16 bits when ordering borders | `border_manager/ns_window.rs :: NsWindow::new` |
| 2.4 | Workspace rules pointed at the wrong monitor after a disconnect | `monitor_reconciliator.rs :: handle_notifications` |

---

### 2.1 — `contains_rect` tested intersection, not containment

**Symptom.** A window straddling the boundary between two displays was picked up by *both*
monitors and managed twice, producing contradictory tiling.

**Root cause.** The helper is named for containment and is documented as containment, but
called the intersection primitive:

```rust
pub fn contains_rect(smaller: CGRect, bigger: CGRect) -> bool {
    CGRectIntersectsRect(smaller, bigger)
}
```

This backs `RectExt::contains`, which `MacosApi::load_workspace_information` uses to decide
which monitor owns a window (`monitor_size.contains(&window_rect)`). Intersection is true for
any overlap, so a window overlapping two displays satisfied both.

**Fix.** Use `CGRectContainsRect`, minding its argument order — it takes
`(container, contained)`, the reverse of this helper's `(smaller, bigger)` signature:

```rust
pub fn contains_rect(smaller: CGRect, bigger: CGRect) -> bool {
    CGRectContainsRect(bigger, smaller)
}
```

**Risk.** This is a genuine behaviour change at display boundaries. A window that overlaps
two displays without being fully inside either is now owned by *neither* via this path,
rather than by both. Single-monitor setups are unaffected.

---

### 2.2 — Floating window borders flickered or never appeared

**Symptom.** Two related failures. On a workspace with only floating windows and no tiled
containers, the focused floating window had no border at all. On a mixed workspace, floating
borders visibly flickered.

**Root cause.** Two separate mistakes in the same function.

*The retain list was incomplete.* The variable is named
`container_and_floating_window_ids`, but it was built from `ws.containers()` only. Container
borders are keyed by container id; floating borders are keyed by the window id (see
`handle_floating_borders`). So the subsequent `remove_borders` call — which removes every
border on the monitor whose id is not in that list — always deleted the floating borders,
each with a 10 ms synchronous teardown. They were then recreated, producing the flicker.

*The rebuild was in the wrong scope.* `handle_floating_borders` was invoked *inside* the
`for (idx, c) in ws.containers()` loop. On a workspace with zero tiled containers that loop
never runs, so floating borders were removed and never recreated.

**Fix.** Extend the retain list with the floating window ids, and hoist
`handle_floating_borders` out of the container loop so it runs once per workspace,
independently of whether any tiled containers exist.

---

### 2.3 — Border z-ordering truncated the window id

**Symptom.** Borders ordered incorrectly relative to their tracked window once window
numbers grew past 32767 — routine on a machine that has been up for a while.

**Root cause.** A `u32` `CGWindowID` was cast through `i16`:

```rust
window.orderWindow_relativeTo(NSWindowOrderingMode::Below, NSInteger::from(target_window_id as i16));
```

That keeps only the low 16 bits and may produce a negative number, so
`orderWindow:relativeTo:` received a meaningless window reference.

**Fix.** Cast directly to `NSInteger`, which is 64-bit on Apple Silicon and holds the full id:

```rust
window.orderWindow_relativeTo(NSWindowOrderingMode::Below, target_window_id as NSInteger);
```

---

### 2.4 — Workspace rules pointed at the wrong monitor after a disconnect

**Symptom.** After unplugging a monitor, workspace rules began sending windows to the wrong
display.

**Root cause.** When a monitor is removed, rules whose `monitor_index` matches the removed
monitor are deleted, and then `wm.monitors_mut().retain(...)` drops the monitor from state.
That retain shifts the index of every surviving monitor that came *after* the removed one
down by one — but the rules belonging to those survivors were never reindexed.
`rule.monitor_index` is consumed as a positional index, so it now addressed a different
monitor (or ran off the end).

**Failure scenario.** A rule targets the monitor at index 2. The monitor at index 1 is
disconnected. The target monitor is now at index 1, but its rule still says 2.

**Fix.** Record the original indices of the removed monitors, then after the retain,
decrement each surviving rule's `monitor_index` by the number of removed monitors that sat
before it:

```rust
let shift = removed_monitor_indices
    .iter()
    .filter(|&&removed| removed < rule.monitor_index)
    .count();
rule.monitor_index -= shift;
```

Rules for the removed monitors themselves were already deleted earlier in the same block, so
this only ever adjusts survivors.

**Related.** The same removal path also strands windows off-screen; that is a distinct bug
with a distinct fix, covered in
[08 — Sleep, wake and window loss](08-sleep-wake-and-window-loss.md).
