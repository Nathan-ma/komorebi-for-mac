# 07 — Display switch deadlock

**Planned commit:** `fix(wm): avoid deadlock between wm lock and main dispatch queue`
**Crate:** `komorebi`
**Files:** `macos_api.rs`, `monitor_reconciliator.rs`
**Severity:** high — the daemon became completely unresponsive
**Status:** ✅ confirmed fixed on hardware

## Symptom

Switching the active display from the built-in laptop screen to an external display made
komorebi completely unresponsive. Not slow — frozen. `komorebic` commands hung, tiling
stopped, and only killing the daemon recovered it.

Reproducible on essentially every built-in → external transition.

## Root cause

A circular wait between the `WindowManager` mutex and the macOS **main dispatch queue**.

macOS serialises all AppKit and Accessibility work on one main thread. komorebi's daemon runs
a `CFRunLoop` on that thread, and several worker threads dispatch work to it with
`DispatchQueue::main().exec_sync(...)` — a *blocking* call that waits for the main thread to
run the block.

The deadlock needs two ingredients, and the codebase had both:

**Ingredient 1 — a main-queue block that takes the `wm` lock.** The monitor reconciliator
dispatched blocks to the main queue which then locked `wm` inside the closure:

```rust
DispatchQueue::main().exec_sync(|| {
    let mut wm = wm.lock();                      // locking wm ON the main thread
    MacosApi::update_monitor_work_areas(&mut wm)
});
```

The reconciliator was careful to *drop* its own guard before dispatching — but the closure
it handed to the main thread re-acquired the lock. That is the fatal edge: **the main thread
must never be made to wait on `wm`.**

**Ingredient 2 — a thread that holds `wm` while waiting on the main queue.** The event thread
holds `wm.lock()` for the entire duration of `process_event`, and inside that locked region
makes synchronous main-queue calls — `destroy_all_borders()` on a SpaceChange, and
`MacosApi::activate_finder()` on an emptied workspace.

## The deadlock cycle

A display switch fires *both* paths at once — a burst of window/space Accessibility events
**and** a display reconfiguration event — which is exactly why this transition triggered it
so reliably.

1. The user switches displays. macOS fires the reconfiguration callback **on the main
   thread**, which sends a `Resize` notification to the reconciliator.
2. The same switch generates a SpaceChange event. The **event thread** takes `wm.lock()`,
   calls `destroy_all_borders()`, and blocks on `exec_sync` waiting for the main queue.
   *It is now holding `wm` and waiting on the main thread.*
3. The **reconciliator thread** receives `Resize`, drops its guard, and calls `exec_sync`.
   Its block is queued on the main queue and will try to lock `wm`.
4. The **main thread** drains the queue, runs the reconciliator's block, and blocks on
   `wm.lock()` — because the event thread holds it.
5. The event thread's `destroy_all_borders` block can never run, because the main thread is
   now frozen in step 4. So it never releases `wm`.

```
main thread ──waits on──► wm lock ──held by──► event thread
     ▲                                              │
     └──────────────waits on main queue ◄───────────┘
```

Once this closes, every subsequent `exec_sync` from every thread hangs. The whole process is
unresponsive.

## What was ruled out

Worth recording, because these were the obvious suspects:

- **Channel back-pressure.** The notification channel is `bounded(20)`, but
  `send_notification` uses `try_send`, so the main-thread callback drops the notification
  and returns rather than blocking. Not the cause.
- **Infinite recursion.** Repositioning windows and updating work areas does not re-fire
  display reconfiguration. Not the cause.

## Fix

Establish and enforce one invariant:

> **No block dispatched to the main queue may acquire the `wm` lock.**

Only the macOS *queries* genuinely need the main thread — `latest_monitor_information` calls
`NSScreen::screens(MainThreadMarker::new().unwrap())`, which panics off-main. The
`WindowManager` mutation does not need the main thread at all. So the two were split:

**In `macos_api.rs`,** each combined query-and-mutate function was split into a main-thread
query plus an off-main apply:

| Was | Now |
| --- | --- |
| `load_monitor_information(wm)` | `latest_monitor_information()` + `apply_monitor_information(wm, devices)` |
| `update_monitor_work_areas(wm)` | `latest_monitor_information()` + `apply_monitor_work_areas(wm, devices)` |

The original functions remain as thin wrappers that call both, so existing callers (such as
`window_manager.rs`) are unaffected.

**In `monitor_reconciliator.rs`,** both handlers now fetch on the main thread without the
lock, then apply on the reconciliator thread:

```rust
let mut all_devices = vec![];
DispatchQueue::main().exec_sync(|| {
    if let Ok(devices) = MacosApi::latest_monitor_information() {
        all_devices = devices;
    }
});

let mut wm = wm.lock();
MacosApi::apply_monitor_work_areas(&mut wm, all_devices)?;
```

This is the same off-main-thread mutation shape the existing monitor-removal path already
used, so it is consistent with the surrounding code rather than a new pattern.

**Hardening — `activate_finder` is now fire-and-forget.** It is called from the event thread
*while that thread holds `wm`*, and nothing depends on its completion, so it had no reason to
block:

```rust
DispatchQueue::main().exec_async(move || { … });
```

This removes ingredient 2 for that call site, so the deadlock class cannot reappear even if
future code reintroduces a lock-taking main-queue block.

## Risk

The mutation now happens slightly later than the query, so in principle the device list could
be stale by the time it is applied. In practice the reconciliator immediately re-reads state
under the lock and a subsequent reconfiguration event would trigger another pass, so this is
not a regression in correctness — and it is strictly better than deadlocking.

## Verification

Confirmed on hardware: display switching no longer hangs the daemon.

To re-check after any change in this area:

1. `komorebic stop && komorebic start --bar`
2. With windows tiled on the built-in display, switch to external-only (clamshell, or
   System Settings → Displays → make external primary, or mirror/unmirror).
3. Immediately run `komorebic state` — it should return promptly rather than hanging.
4. Repeat in both directions with windows open on the display being changed.

If it ever stalls again, `sample komorebi 5` shows exactly which threads are parked and on
what — a main thread parked in `wm.lock()` is the signature of this bug returning.

## Maintenance note

When touching `monitor_reconciliator.rs` or adding any `exec_sync` call, keep the invariant
in mind: **anything handed to the main queue must not touch `wm`.** Both `exec_sync` blocks
in the reconciliator carry a comment saying so.
