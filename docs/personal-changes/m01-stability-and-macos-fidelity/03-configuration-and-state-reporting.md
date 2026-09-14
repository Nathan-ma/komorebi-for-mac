# 03 — Configuration and state reporting

**Planned commit:** `fix(wm): apply configuration consistently and report full state`
**Crate:** `komorebi`
**Files:** `state.rs`, `static_config.rs`

Four defects where configuration was applied asymmetrically, or where runtime state that
subscribers depend on was not reported. Found by walking every field in `StaticConfig` and
checking where it is consumed, then comparing the `WindowManager` fields against what
`State` serialises.

## Changes

| # | Defect | Location |
| --- | --- | --- |
| 3.1 | `resize_delta` changes never notified subscribers | `state.rs :: State::has_been_modified` |
| 3.2 | `cross_boundary_behaviour` was absent from reported state | `state.rs :: State` |
| 3.3 | `floating_window_aspect_ratio` had two conflicting defaults | `static_config.rs :: apply_globals` |
| 3.4 | Monitor `work_area_offset` edits were ignored on reload | `static_config.rs :: reload` |

---

### 3.1 — `resize_delta` changes were invisible to subscribers

**Symptom.** A subscriber registered with `filter_state_changes: true` (for example a status
bar) never learned that the resize delta had changed, so it kept displaying a stale value.

**Root cause.** `resize_delta` is a serialised `State` field and is mutable at runtime via
`SocketMessage::ResizeDelta`, but `has_been_modified` — the diff that decides whether to
notify filtered subscribers — never compared it. Every other mutable field in the struct was
compared.

**Fix.** Added the missing comparison.

---

### 3.2 — `cross_boundary_behaviour` was not reported

**Symptom.** `komorebic state` and subscribers could not observe `cross_boundary_behaviour`,
even though it is config-settable and affects behaviour.

**Root cause.** Simple omission. Its sibling `cross_monitor_move_behaviour` is serialised in
`State`; this one was never added.

**Fix.** Added the field to `State`, populated it in `From<&WindowManager>`, and added the
corresponding comparison in `has_been_modified` so changes propagate to filtered subscribers.

**Risk.** This adds a field to the `State` JSON. Consumers that deserialise `State` into a
strict struct with `deny_unknown_fields` would need updating; the shipped client does not.

---

### 3.3 — `floating_window_aspect_ratio` had two conflicting defaults

**Symptom.** A user with no `floating_window_aspect_ratio` in `komorebi.json` got 16:9
sizing before configuration was applied and 4:3 afterwards — so toggle-float behaviour
changed after every load or reload.

**Root cause.** The static initialiser and the apply path disagreed:

- `lib.rs` initialises `FLOATING_WINDOW_TOGGLE_ASPECT_RATIO` to
  `PredefinedAspectRatio::Widescreen` (16:9).
- `apply_globals` unconditionally overwrote it with
  `.unwrap_or(PredefinedAspectRatio::Standard)` (4:3) when the field was absent.

One of the two had to be wrong.

**Fix.** Aligned the fallback in `apply_globals` to `Widescreen`, matching both the static
initialiser and `docs/komorebi.example.json`, which presents `"Widescreen"` as the canonical
value.

**Risk.** Behaviour change for users who omit the field and had come to rely on the
post-load 4:3 sizing. Setting `"floating_window_aspect_ratio": "Standard"` restores it
explicitly.

---

### 3.4 — Monitor `work_area_offset` edits were ignored on reload

**Symptom.** Editing `monitors[N].work_area_offset` in `komorebi.json` and saving had no
effect. The new value only applied after a full daemon restart, even though every sibling
field on the same monitor updated immediately.

**Root cause.** The reload path guarded the assignment:

```rust
if monitor.work_area_offset.is_none() {
    monitor.work_area_offset = monitor_config.work_area_offset;
}
```

while the initial-load path (`postload`) assigns unconditionally. After the first load the
field is always `Some`, so the guard was permanently false and the config value could never
win again.

**Investigation note.** The guard plausibly existed to preserve an offset set at runtime via
`SocketMessage::MonitorWorkAreaOffset`. That was checked: it traces back to a bulk
`feat(config): migrate most of static config` commit rather than a deliberate decision, and
it is the only monitor field treated this way — `window_based_work_area_offset`, paddings,
`window_hiding_position` and the rest are all overwritten unconditionally on the same
reload.

**Fix.** Assign unconditionally, matching the initial-load path and every sibling field.

**Risk.** An offset set at runtime via `komorebic` is now overwritten by the config value on
the next reload. This is consistent with how every other monitor field already behaves — a
config reload means the file wins.

---

## Related

`monocle_focus_behaviour` was added to `StaticConfig` in the fork without regenerating the
JSON schema or the nix module, so the option could not be validated by editors or set by nix
users at all. That is a generated-artefact gap and is covered in
[09 — Lint and schema hygiene](09-lint-and-schema-hygiene.md).
