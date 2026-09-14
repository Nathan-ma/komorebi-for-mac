# 06 — CLI fixes

**Planned commits:**
`fix(cli): pass --config through to komorebi correctly`
`feat(cli): add debug-window subcommand`

**Crate:** `komorebic`
**File:** `src/main.rs`

One broken flag and one missing command. Two separate commits — the first is a bug fix, the
second adds a capability.

## Changes

| # | Change | Kind |
| --- | --- | --- |
| 6.1 | `komorebic start --config <path>` could never start with the requested config | fix |
| 6.2 | Added `komorebic debug-window <id>` | feat |

---

### 6.1 — `start --config` passed a mangled argument

**Symptom.** `komorebic start --config ~/my-komorebi.json` never started komorebi with that
config. After three retry attempts it printed a "detailed error output" fallback that failed
the same way.

**Root cause.** PowerShell-style quoting carried over from the Windows original:

```rust
command.args(["--config", &format!("'--config=\"{}\"'", config.display())])
```

There is no shell involved — `Command::args` passes arguments directly to `execve`, so the
quotes are literal characters. The daemon, which parses a plain `--config <PathBuf>` with
clap, received the literal string `'--config="/Users/…/my-komorebi.json"'` as its config
path. `StaticConfig::preload` then failed on a nonexistent file and komorebi exited.

The retry-and-report fallback repeated the same mangled form as a single argument, so the
diagnostic output was equally useless.

**Fix.** Pass the path as a plain argument at both sites:

```rust
command.args(["--config", &config.display().to_string()])
```

**Contrast.** `enable-autostart` builds its plist arguments correctly, which is why
autostart-with-config worked while `start --config` did not — a useful signal when
diagnosing this kind of divergence.

**Verification.**

```bash
komorebic stop
komorebic start --config /path/to/komorebi.json
komorebic state | head   # should reflect the specified config
```

---

### 6.2 — Added `debug-window`

**Gap.** `SocketMessage::DebugWindow(u32)` existed and had a full handler in
`process_command.rs` that reports, as JSON, why a window is or is not managed (the
`RuleDebug` output). But nothing could send it: there was no `komorebic` subcommand and no
in-repo caller. Upstream komorebi exposes this as `debug-window`; the macOS port had the
handler but not the entry point, leaving a genuinely useful diagnostic unreachable.

**Change.** Added the args struct, the `SubCommand` variant and the dispatch arm, following
the existing pattern for reply-returning commands (`print_query`, as used by `query`,
`visible-windows` and `monitor-information`):

```rust
#[derive(Parser)]
struct DebugWindow {
    /// Window id (CGWindowID) of the window to debug
    id: u32,
}
```

```rust
SubCommand::DebugWindow(args) => {
    print_query(&SocketMessage::DebugWindow(args.id));
}
```

**Usage.**

```bash
komorebic visible-windows          # find the window id
komorebic debug-window 12345       # print the rule-match debug JSON
```

This is the fastest way to answer "why is komorebi not tiling this window?" — the output
shows which identifier rules matched and which validity checks passed or failed.
