# 04 — Status bar defects

**Planned commit:** `fix(bar): correct widget crashes and display defects`
**Crate:** `komorebi-bar`
**Files:** `bar.rs`, `main.rs`, `widgets/widget.rs`, `widgets/storage.rs`, `widgets/network.rs`, `widgets/time.rs`

Two startup crashes and several display errors. The two crashes are the important ones —
both are reachable from an ordinary configuration.

## Changes

| # | Defect | Location |
| --- | --- | --- |
| 4.1 | Disabling any widget could panic the bar or scramble widget order | `bar.rs :: apply_config`, `widgets/widget.rs :: WidgetConfig::enabled` |
| 4.2 | Bar panicked at launch if its configured monitor was not attached | `main.rs :: main` |
| 4.3 | Storage widget could divide by zero; click opened the wrong path | `widgets/storage.rs` |
| 4.4 | Network totals were labelled as per-second rates | `widgets/network.rs` |
| 4.5 | Binary clock digits misaligned with a text prefix | `widgets/time.rs` |

---

### 4.1 — Disabling a widget could panic the bar

**Symptom.** With a disabled widget positioned before a Komorebi widget, the bar panicked
with an index-out-of-bounds at startup and on every config reload. In other arrangements it
did not crash but silently rendered the wrong widget in the wrong slot.

**Root cause.** Two interacting mistakes.

*Index desync.* Komorebi widgets were collected in one pass that recorded each widget's
index in the **unfiltered** config list:

```rust
for (idx, widget_config) in self.config.left_widgets.iter().enumerate() {
    if let WidgetConfig::Komorebi(config) = widget_config {
        komorebi_widgets.push((Komorebi::from(config), idx, Alignment::Left));
    }
}
```

The rendered lists were then built with `.filter(|config| config.enabled())`, and the
Komorebi widgets were assigned back by the **unfiltered** index:

```rust
Alignment::Left => left_widgets[idx] = boxed,
```

Any disabled widget shortens the filtered vector, so the recorded index either overruns it
(panic) or addresses a different widget (silent clobber).

*Incomplete `enabled()`.* `WidgetConfig::enabled()` for the Komorebi variant only checked
`workspaces`, `layout`, `focused_container` and `configuration_switcher`. A Komorebi widget
configured with only `workspace_layer` or `locked_container` enabled was therefore reported
as disabled and filtered out — while the collection loop above (which had no `enabled()`
check) still recorded it and force-assigned it by index. A config of
`left_widgets: [{"Komorebi": {"locked_container": {"enable": true}}}]` produced an empty
filtered vector and an assignment to index 0.

**Fix.** Two parts:

- Rewrote the builder as a single ordered pass — `build_side` constructs Komorebi widgets
  inline rather than assigning them back by index, so filtering can no longer desync
  positions. All Komorebi widgets across the three sides still share one `MonitorInfo`,
  seeded from the first one encountered, preserving the original behaviour.
- Added `workspace_layer` and `locked_container` to `WidgetConfig::enabled()`.

**Verification.** Configure a bar with a disabled widget before a Komorebi widget, and
separately a Komorebi widget with only `locked_container` enabled. Both should start without
panicking and render the expected widgets in the expected order.

---

### 4.2 — Bar panicked at launch on a detached monitor

**Symptom.** With `"monitor": 1` configured and only one display attached, the bar panicked
at launch.

**Root cause.** The user monitor index was mapped through `monitor_usr_idx_map`, falling
back to the raw index when absent, and then used to index directly:

```rust
let monitor_index = state.monitor_usr_idx_map.get(&usr_monitor_index)
    .map_or(usr_monitor_index, |i| *i);
MONITOR_RIGHT.store(state.monitors.elements()[monitor_index].size.right, …);
```

`state.monitors.elements()[monitor_index]` is an unchecked index, repeated at several sites.
Notably `bar.rs` already handles the same situation gracefully at runtime by disabling the
bar; only the startup path panicked.

**Fix.** Check the index once, warn and fall back to monitor 0 when the configured monitor is
not attached, then resolve the monitor's size a single time via `.get()` with a clear error
if no monitors exist at all. The repeated unchecked indexing was replaced with that one
resolved value.

---

### 4.3 — Storage widget: divide-by-zero and wrong click target

**Symptom.** Three issues. The bar could crash with "attempt to divide by zero". Clicking a
disk opened the wrong path — or nothing — depending on configuration. And the
`MountAndName` / `NameAndMount` labels ran the two parts together.

**Root causes.**

*Divide by zero.* `let percentage = ((used * 100) / total) as u8;` had no guard on
`total == 0`. macOS mounts pseudo-filesystems (autofs maps such as
`/System/Volumes/Data/home`) that report zero total space via `statfs`, and `sysinfo`
includes them. The preceding `total - available` would also underflow.

*Wrong click target.* The click handler reconstructed the path by stripping the trailing
percentage token off the **rendered label**:

```rust
let parts: Vec<&str> = output.label.split(' ').collect();
let path = parts[..parts.len() - 1].join(" ");
```

This was already fragile — with `label_prefix` of `None` or `Icon` the label is just `"42%"`,
so the derived path was empty. The fork's newer `storage_display_name` option broke it
outright: with `Name` the derived "path" becomes something like `Macintosh HD`, which is not
a path at all.

*Missing separator.* `mount.to_string_lossy() + name.to_string_lossy()` concatenates with no
space, yielding `/Macintosh HD`, while the enum's own docstrings promise `/ Macintosh HD`.

**Fix.** Skip disks reporting zero capacity; use `saturating_sub` for `used`; carry the real
mount point on `StorageDisk` as a dedicated `path` field and use it directly on click
instead of re-parsing the label; and format the combined labels with an explicit space.

---

### 4.4 — Network totals were labelled as rates

**Symptom.** With `NetworkReadingFormat::Total` and a text label prefix, cumulative byte
counts were displayed as `∑DOWN: 1.2 GB/s`.

**Root cause.** The `Total` branch of the `Text | IconAndText` arm appended `/s` even though
`total_received()` / `total_transmitted()` are cumulative counters, not speeds. The
`None | Icon` arm rendered the same readings correctly without `/s` — so changing only the
label prefix changed the apparent unit of the same number.

**Fix.** Dropped `/s` from the `Total` branch.

---

### 4.5 — Binary clock digits misaligned with a text prefix

**Symptom.** With `format: BinaryCircle` or `BinaryRectangle` plus `label_prefix: Text` or
`IconAndText`, the binary clock drew an extra dot in the hour position that could never
light up.

**Root cause.** `output.label.insert_str(0, "TIME: ")` ran unconditionally. For binary
formats the label is never rendered as text — it is split on `:` and used to paint digits.
Prefixing it turned the sections from `["12", "34", "56"]` into
`["TIME", " 12", "34", "56"]`, so the hour section was no longer at `section_index == 0` and
its digits fell through the `max_power` match to the default of 4.

**Fix.** Only apply the prefix on the text-rendering path, guarded by the same
`use_binary_circle`/`use_binary_rectangle` flags that already gate the text append.

---

## Checked and deliberately not changed

`WorkspacesBar`'s `icon_size` and `text_size` constructor values are swapped relative to
their doc comments, but both are overwritten every frame in `render_workspaces` before use,
so there is no user-visible effect. Left alone to keep this commit to real defects.
