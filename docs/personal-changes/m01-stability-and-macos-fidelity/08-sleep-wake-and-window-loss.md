# 08 — Sleep, wake and window loss

**Planned commits:**
`fix(wm): pause on display sleep and resync on wake`
`fix(wm): restore windows before removing a disconnected monitor`

**Crate:** `komorebi`
**Files:** `notification_center_listener.rs`, `process_event.rs`, `monitor_reconciliator.rs`, `window.rs`
**Severity:** high — required a restart to recover; lost user windows
**Status:** ❌ not yet verified on hardware

## Symptoms

Two reported problems that turned out to share a trigger:

1. **After the screen slept, komorebi malfunctioned until restarted.** Not a crash — it just
   stopped behaving, permanently, until a manual reset.
2. **Windows sometimes disappeared, and ⌘-Tab would not bring them back.** The application
   was still running; the window was simply gone.

Symptom 2 is the giveaway for the mechanism. ⌘-Tab *can* restore a minimised window, so a
window that ⌘-Tab cannot reach is not minimised — it is somewhere unreachable on the desktop.

## Background: how komorebi hides windows

macOS has no "hide this window" API, so komorebi does what Aerospace does: it **moves the
window off-screen**, parking it past a corner of the display with only a one-pixel sliver
left in bounds (`hidden_frame_bottom_left` / `hidden_frame_bottom_right` in `lib.rs`), and
records the window's real position in a global side-table, `WINDOW_RESTORE_POSITIONS`, keyed
by window id.

`Window::restore` is the inverse — it looks the window up in that map, moves it back, and
removes the entry. Crucially, `restore` is a **no-op if there is no map entry**, and the only
code that ever consults the map is `hide`/`restore` on a `Window` value.

This creates an asymmetry that is the root of symptom 2:

- **Hiding** is driven per-window through a global side-table.
- **Restoring** is driven structurally, by walking tracked monitors → workspaces →
  containers → windows.

So any code path that removes a window from that structure *while the window is hidden*
strands it off-screen permanently. Nothing is left to restore it, and because it is
off-screen rather than minimised, ⌘-Tab cannot recover it.

---

## Part A — Screen sleep left komorebi broken

### A.1 — Sleep never paused the window manager

`ScreenLock` and `ScreenUnlock` are not real macOS events. They are *inferred* in
`notification_center_listener.rs` from the `loginwindow` process activating or deactivating:

```rust
Ok(AppKitWorkspaceNotification::NSWorkspaceDidActivateApplicationNotification) => {
    match app.name().unwrap_or_default().as_str() {
        "loginwindow" => { /* emit ScreenLock */ }
```

Display *idle sleep* does not activate `loginwindow`. So on a plain screen sleep komorebi was
never paused and kept processing window and display events with the displays powered off.

Worse, the notifications that would have told it — `NSWorkspaceScreensDidSleepNotification`,
`NSWorkspaceScreensDidWakeNotification`, `NSWorkspaceWillSleepNotification` — were all
**declared in the enum but never subscribed to**. `NSWorkspaceDidWakeNotification` *was*
subscribed, but it carries no `NSWorkspaceApplicationKey`, so it fell into the `process_id ==
None` branch, which only handled `ActiveSpaceDidChange` — making wake a silent no-op.

### A.2 — The reconciliator ignored the pause state entirely

`process_event.rs` and `reaper.rs` both check `is_paused`. The monitor reconciliator did not
— there was no `is_paused` check in the file at all.

When displays power off during sleep they can report as disconnected. The reconciliator
treated that as a genuine monitor removal: caching the monitor, stripping its windows from
`known_window_ids`, removing it from state, resetting the focused monitor index, and
retiling the survivors. On wake, re-adding depends on the notification actually arriving and
on the serial number matching the cache — both unreliable during a power transition, and the
channel drops notifications silently when full.

**This is also what fed symptom 2:** every monitor torn down this way orphaned the hidden
windows on its inactive workspaces.

### A.3 — `is_paused` could get stuck `true` forever

If "require password after sleep" is enabled, sleep *does* activate `loginwindow`, so
`ScreenLock` fires and `is_paused = true`. Recovery then depends on `ScreenUnlock`:

```rust
if matches!(event, WindowManagerEvent::ScreenUnlock(_, _)) {
    let application = self.application(event.process_id())?;   // ← the problem
    if application.name().unwrap_or_default() == "loginwindow" {
        self.is_paused = false;
    }
}
```

The `?` propagates before `is_paused` is cleared. If `Application::new(pid)` fails during the
wake transition — entirely plausible while the system is still coming back — `process_event`
returns `Err`, the event thread just logs it, and the unlock is lost.

`is_paused` then stays `true` forever: all events are dropped, the reaper is skipped, borders
are torn down, and only `TogglePause`/`State`/`GlobalState`/`Stop` are honoured. The daemon
looks completely dead. **This is the "broken until I hit a reset" symptom exactly.**

### Fixes for Part A

**Register and handle the sleep/wake notifications** (`notification_center_listener.rs`). The
`process_id == None` branch became a `match` that maps sleep → `ScreenLock` (pause) and wake
→ `ScreenUnlock` (unpause), and the three missing notifications were added to the
subscription list.

Reusing the existing `ScreenLock`/`ScreenUnlock` events rather than inventing new ones means
the pause plumbing, the paused-command allowlist and the border behaviour all work unchanged.

> Note: `ScreensDidSleep` fires when **all** screens sleep, so clamshell-to-external does not
> trip this — that path stays on the display-reconfiguration route from document 07.

**Make unpausing fail-safe** (`process_event.rs`). These events are *already* filtered to
`loginwindow` at the source, so re-fetching the application was redundant as well as
dangerous. The lookup was removed:

```rust
if matches!(event, WindowManagerEvent::ScreenUnlock(_, _)) {
    self.is_paused = false;
    …
}
```

There is now no fallible operation between receiving an unlock and clearing the pause flag.

**Gate the reconciliator on the pause state** (`monitor_reconciliator.rs`). The handler now
reads `is_paused` alongside the initial state and skips reconciliation entirely while paused,
so display power transitions during sleep no longer tear down monitors.

**Resync on wake** (`process_event.rs`). Because reconciliation was skipped while asleep,
something must reconcile on the way back. The unlock path now forces a display-topology
re-query, retiles, and refreshes borders:

```rust
crate::monitor_reconciliator::send_notification(
    crate::monitor_reconciliator::MonitorNotification::DisplayConnectionChange(0),
);
if let Err(error) = self.retile_all(false) { tracing::warn!(…); }
border_manager::send_notification(None, None, false);
```

---

## Part B — Windows stranded off-screen

### B.1 — Monitor removal orphaned every hidden window on that monitor

When a display is removed, the reconciliator caches the monitor, strips its window ids from
`known_window_ids`, and drops it from state — **without ever restoring its windows**.

Windows on that monitor's *inactive* workspaces were already hidden off-screen by the normal
workspace mechanism. macOS relocates a disconnected display's windows onto a surviving
display, but komorebi never repositions them, and they are no longer tracked. They return
only if the exact same `serial_number_id` reconnects *and* the user navigates to that
specific workspace. Otherwise they are gone for good.

**Fix.** Before dropping the removed monitors from state, walk each one and restore every
window it holds — tiled containers, floating windows, the monocle container and the maximised
window:

```rust
for monitor in wm.monitors_mut() {
    if !newly_removed_displays.iter().any(|id| monitor.serial_number_id.eq(id)) { continue; }
    for workspace in monitor.workspaces_mut() {
        for container in workspace.containers_mut() {
            for window in container.windows_mut() { window.restore()?; }
        }
        for window in workspace.floating_windows_mut() { window.restore()?; }
        if let Some(container) = workspace.monocle_container.as_mut() { … }
        if let Some(window) = workspace.maximized_window.as_mut() { … }
    }
}
```

This both moves the windows back on-screen and consumes their `WINDOW_RESTORE_POSITIONS`
entries. Failures are logged rather than propagated — one unrestorable window must not abort
the rest of the sweep.

### B.2 — `restore` could put a window back onto a display that no longer exists

Even with B.1, restoring to the *saved* position is wrong when that position was on a display
that has since been removed: the window goes straight back to an unreachable coordinate.

**Fix** (`window.rs :: Window::restore`). Validate the saved origin against the current
display layout, and fall back to the main display when it no longer lands anywhere:

```rust
let origin = if CoreGraphicsApi::display_bounds_for_window_rect(*cg_rect).is_some() {
    cg_rect.origin
} else {
    CoreGraphicsApi::display_bounds(CGMainDisplayID()).origin
};
```

This makes **every** restore path safe, not just the monitor-removal one — a useful property
given how many call sites reach `restore`.

---

## Known remaining gaps

Identified during investigation, deliberately not fixed here:

- **`remove_window` and the reaper** can still detach a live hidden window from tracking
  without restoring it. The durable fix is an invariant — any window leaving tracking while
  not destroyed gets restored first — which is a broader refactor than this milestone should
  carry. B.2 limits the damage but does not eliminate the path.
- **The first `hide` wins the restore position.** `hide` only inserts into
  `WINDOW_RESTORE_POSITIONS` when the entry is vacant, so if the first hide happens while the
  window is already off-screen, that bad position is stored permanently. B.2 now catches this
  at restore time, but validating at capture time would be better.
- **`WINDOW_RESTORE_POSITIONS` is never garbage-collected** when a window id is permanently
  dropped.

## Verification

Not yet verified on hardware. When testing:

**Sleep**

1. Let the display sleep, wait, wake it. komorebi should keep working — `komorebic state`
   responds, tiling reacts, borders reappear. The log should show
   `pausing while screen is locked` on sleep and `unpausing and resyncing on screen unlock`
   on wake.
2. Lock (⌃⌘Q) and unlock repeatedly — it must never get stuck ignoring input.
3. Sleep with an external display attached; unplug and replug during sleep. On wake the
   monitors should reappear and windows retile.

**Window loss**

4. Spread windows across several workspaces on an external monitor, then unplug it. Windows
   from the *inactive* workspaces should reappear on-screen on the built-in display rather
   than vanishing.
5. Repeat across a sleep/wake cycle with windows on inactive workspaces.

If something still misbehaves, note **which** transition triggered it — display sleep, system
sleep and lock are now distinct code paths — and capture `sample komorebi 5` while it is
wrong.
