# 01 — Stack rules

**Planned commit:** `feat(wm): stack configured applications together`
**Crate:** `komorebi`
**Files:** `lib.rs`, `static_config.rs`, `window_manager.rs`, `process_event.rs`, `process_command.rs`
**Status:** ✅ confirmed working on hardware

## The problem

Assigning Slack and Discord to workspace 1 with `workspace_rules` got them onto the right
workspace, but they arrived as two separate containers side by side. Stacking them into one
container had to be done by hand, every session.

## Why it happened

Workspace rules control *placement*, not *arrangement*. The final step of
`enforce_workspace_rules` always creates a fresh container per window:

```rust
//TODO(alex-ds13): should this take into account the target workspace
//`window_container_behaviour`?
target_workspace.new_container_for_window(window)?;
```

The TODO was already there — the gap was known, just unfilled.

## Why `window_container_behaviour: "Append"` is not the answer

It is the closest existing knob, and it is the wrong shape. `Append` is a mode, not a rule:
it appends **every** new window to the focused container. You would get Slack and Discord
stacked, plus your editor, terminal and browser piled in with them. Nothing about it is
application-aware.

## The feature

A top-level `stack_rules` map. Windows matching the same group share a container whenever
they are on the same workspace.

```json
"stack_rules": {
  "chat": [
    { "kind": "Exe", "id": "Slack",   "matching_strategy": "Equals" },
    { "kind": "Exe", "id": "Discord", "matching_strategy": "Equals" }
  ]
}
```

It reuses the existing `MatchingRule` type, so `Exe` / `Title` / `Class` / `Path` matching,
regex strategies and composite rules all work exactly as they do in the other rule lists.

> On macOS `Exe` resolves to the application's **AX title** (its display name), not a binary
> path — a naming carry-over from Windows. `komorebic debug-window <id>` prints the exact
> `exe_name`, `title`, `role`, `subrole` and `path` a window presents, which are precisely
> the five fields the matcher uses.

## How it works

The key decision was **not** to patch the two places windows get placed (workspace-rule
enforcement, and newly managed windows). Instead `enforce_stack_rules()` is a sibling of
`enforce_workspace_rules()`, called at the same four sites.

That matters because it is idempotent: it simply re-establishes the invariant whenever it
runs. One mechanism therefore covers windows discovered at **startup**, applications
launched **later**, and **config reloads**, instead of three separately-maintained hooks.
Workspace rules run first, so windows have already reached their target workspace by the
time stacking is considered.

### Design decisions

**Separation of concerns.** `workspace_rules` decides *where*; `stack_rules` decides
*arrangement once there*. If Slack is on workspace 1 and Discord on workspace 2, they simply
do not stack — no surprise cross-workspace moves. Both rule sets are needed for the intended
setup, and they are independent.

**`BTreeMap`, not `HashMap`.** If a window matches two groups, the lowest group name wins,
deterministically. With a `HashMap` the winner would vary between runs depending on hash
order — a genuinely confusing bug to chase later.

**The first container of a group is kept.** Merging absorbs later containers into the
group's leftmost one, so stacking never reorders the workspace.

**Locked containers and monocle are skipped.** Both represent explicit user intent that
automatic merging should not fight. A locked container is a deliberate decision; while a
monocle is active the layout is intentionally collapsed and merging would fight the restore
when it is toggled off.

**Removals take effect on reload.** `STACK_RULES` is replaced wholesale on every config
application rather than appended to, so deleting a group works without restarting the
daemon. This is deliberately *not* the append-only behaviour recorded as a known gap for the
older identifier rule lists in M1.

### Focus behaviour

Merging moves windows with `Workspace::remove_window`, which focuses the remaining window
when a source container does not empty. In the common case — each application in its own
container — the single removal empties the container and takes the
`remove_container_by_idx` path, so no AX focus call happens at all. Focus churn is only
possible when merging an existing multi-window stack into another.

## Testing

The merge-ordering logic is the part most likely to harbour an off-by-one or ordering bug,
so it was extracted into a pure function, `plan_stack_merges`, which takes the group each
container belongs to in container order and returns which container keeps each group and
which merge into it. Five unit tests cover: a group spread over containers, an
already-stacked group, multiple interleaved groups, entirely ungrouped containers, and that
the first container keeps its position.

## Verification

Confirmed working on hardware. To re-check after changes:

| # | Test | Expected |
| --- | --- | --- |
| 1 | Both apps open, restart komorebi | They come up stacked in one container |
| 2 | Quit one, relaunch it | Rejoins the stack |
| 3 | Manually unstack one | Re-stacked on the next event ("always enforce" semantics) |
| 4 | Open an unrelated app on the same workspace | Tiles beside the stack, **not** absorbed |
| 5 | Put the two apps on different workspaces | They do not stack, and neither moves |
| 6 | Delete the group and reload | Stacking stops without a restart |

Test 4 is what distinguishes this from `window_container_behaviour: "Append"`, which would
have swallowed the unrelated window.

Debugging a rule that is not matching:

```bash
RUST_LOG=debug komorebic start --bar   # look for "stacking N window(s) on monitor X, workspace Y"
komorebic debug-window <id>            # compare exe_name against the rule verbatim
```
