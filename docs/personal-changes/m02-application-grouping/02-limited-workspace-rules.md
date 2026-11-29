# 02 — Limited workspace rules

**Planned commit:** `feat(wm): cap how many windows a workspace rule moves`
**Crate:** `komorebi`
**Files:** `core/config_generation.rs`, `static_config.rs`, `window_manager.rs`, `monitor_reconciliator.rs`, `process_command.rs`

## The problem

A workspace rule is all-or-nothing: assign Arc to workspace 2 and *every* Arc window goes
there. The wanted behaviour was "the first Arc window lands on workspace 2, the rest stay
where I open them".

## Why `initial_workspace_rules` is not this

It is the obvious candidate and it does something different:

```rust
if rule.initial_only {
    if !already_moved_window_handles.contains(&window.id) {
        already_moved_window_handles.insert(window.id);
        // ...move it
    }
}
```

`initial_only` is tracked **per window id**. It means "move this window the first time it is
seen, then stop re-enforcing if the user moves it away". Every new Arc window is a new id,
so every instance is still moved — each just once. It limits *re-enforcement*, not *how
many windows*. Nothing existed to cap instances.

## The feature

A third per-workspace rule list carrying an explicit cap:

```json
{
  "name": "II",
  "limited_workspace_rules": [
    {
      "max_instances": 1,
      "rules": [
        { "kind": "Exe", "id": "Arc", "matching_strategy": "Equals" }
      ]
    }
  ]
}
```

A separate list rather than a field on `MatchingRule`, because that type is shared by
`ignore_rules`, `manage_rules`, `floating_applications` and others, where a cap is
meaningless — it would appear in all of them and in the schema for each.

Internally this reuses `WorkspaceMatchingRule`, which gains an optional `max_instances`.
Uncapped rules carry `None`, so existing behaviour is untouched.

## Semantics: a quota, not an allowance

The cap is a quota to maintain, not a one-time budget that is spent forever:

```
max_instances: 1

Open Arc #1     -> moved to workspace 2
Open Arc #2     -> stays where it opened
Close Arc #1    -> the slot is free again
Open Arc #3     -> moved to workspace 2
```

Two details make this behave the way it reads:

**Occupancy is recounted every pass.** `enforce_workspace_rules` runs on every event, and
the free-slot count is derived from what is actually on the target workspace. Closing a
window frees its slot without any bookkeeping.

**Only denials are remembered.** A window the cap has turned away is recorded in
`capped_rule_denials` and never reconsidered. Without this, freeing a slot would
retroactively yank over Arc #2 — a window deliberately left elsewhere — instead of giving
the slot to the next new window. Windows *within* the cap are not recorded, so they keep
normal always-enforce behaviour and are pulled back if moved away.

## Counting occupants correctly

Occupancy walks **every** window on the target workspace — containers, monocle, floating and
maximised — rather than `Workspace::visible_windows`, which only reports the focused window
of each container.

This matters because of [stack rules](01-stack-rules.md): once Arc is stacked behind another
window it is no longer "visible", so counting visible windows would report zero occupants and
let a second instance through the cap. The two features would have quietly broken each other.

## Monitor reconnect

`monitor_reconciliator` rebuilds workspace rules from the cached workspace config when a
monitor comes back. It handled `workspace_rules` and `initial_workspace_rules`, so
`limited_workspace_rules` was added alongside them — otherwise caps would be silently
dropped on reconnect and every Arc window would start landing on workspace 2 again.

## Verification

| # | Test | Expected |
| --- | --- | --- |
| 1 | Open Arc with nothing on ws2 | Moves to workspace 2 |
| 2 | Open a second Arc | Stays where it opened |
| 3 | Close the ws2 Arc, open a new one | New one moves to workspace 2 |
| 4 | Close the ws2 Arc, leave the other alone | The existing one is **not** pulled over |
| 5 | Stack the ws2 Arc with another window, open a new Arc | Still capped — the stacked one counts |
| 6 | Set `max_instances: 2` | Two Arc windows move, the third stays |
| 7 | Unplug and replug a monitor | Cap still applies |

Test 4 is the one that distinguishes a quota from a naive recount, and test 5 is the
interaction with stack rules.
