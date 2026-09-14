# 05 — Windows platform leftovers

**Planned commit:** `fix(bar): replace leftover Windows shell invocations`
**Crate:** `komorebi-bar`
**Files:** `widgets/applications.rs`, `widgets/cpu.rs`, `widgets/battery.rs`

Three bar widgets still shelled out to Windows binaries that do not exist on macOS, so their
click actions were dead. Pure porting oversights carried over from upstream komorebi.

## Changes

| # | Widget | Was | Now |
| --- | --- | --- | --- |
| 5.1 | Applications | `cmd /C <command>` | `sh -c <command>` |
| 5.2 | CPU | `cmd.exe /C taskmgr.exe` | `open -a "Activity Monitor"` |
| 5.3 | Battery | `cmd.exe /C start ms-settings:batterysaver` | `open x-apple.systempreferences:com.apple.preference.battery` |

---

### Why these were silent failures

None of these crashed. `Command::spawn` simply returned an error because the binary was not
found, and each call site logged it and moved on:

```rust
if let Err(e) = Command::new("cmd").args(["/C", &command_string]).spawn() {
    tracing::error!("Failed to launch command '{}': {}", command_string, e);
}
```

So the button appeared to work and did nothing. The failure was only visible to someone
reading the log at the right verbosity.

### 5.1 — Applications widget

The widget's whole purpose is running a user-supplied command string, which needs a shell to
interpret it (arguments, quoting, pipelines). `sh -c` is the macOS equivalent of `cmd /C` and
preserves the existing config semantics — the `command` field in `komorebi.bar.json` keeps
working exactly as documented, it just now runs.

### 5.2 — CPU widget

`taskmgr.exe` has no direct macOS counterpart; Activity Monitor is the natural equivalent and
is what a user clicking a CPU meter expects. Launched with `open -a`, matching how the rest
of this crate already opens macOS applications.

### 5.3 — Battery widget

`ms-settings:batterysaver` is a Windows settings URI. The macOS equivalent is the
`x-apple.systempreferences:` URL scheme with the battery preference pane identifier, opened
via `open`.

---

## Consistency note

Other widgets in this crate already used the correct macOS idiom — `storage.rs` and
`network.rs` both shell out to `open`. These three were simply missed during the port, which
is why the fix follows the pattern already established in the same directory rather than
introducing a new abstraction.

## Verification

Click each of the three widgets in a running bar:

- Applications — the configured command launches.
- CPU — Activity Monitor opens.
- Battery — the battery pane of System Settings opens.
