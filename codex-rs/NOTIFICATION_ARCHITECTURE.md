# Codex-rs Notification Architecture Investigation

## Overview

There are **two independent notification systems** in codex-rs:

1. **TUI desktop notifications** (OSC9/BEL) — fires on both `agent-turn-complete` and `approval-requested`
2. **Legacy notify hook** (external command) — fires only on `agent-turn-complete`

These systems are architecturally separated: TUI notifications live in the TUI layer, hooks live in the core layer.

---

## Q1: Does the notify hook fire on `approval-requested`?

**No. Only on `agent-turn-complete`.**

The hook system has two event variants (`hooks/src/types.rs:145-156`):
- `HookEvent::AfterAgent`
- `HookEvent::AfterToolUse`

There is no approval event. The legacy notify hook is registered exclusively in the `after_agent` slot (`hooks/src/registry.rs:28-38`). The payload builder (`hooks/src/user_notification.rs:31-45`) explicitly rejects non-AfterAgent events.

## Q2: Does `tui.notifications` filter or is it boolean?

**Both.** It's a union type (`core/src/config/types.rs:552-557`):

```rust
#[serde(untagged)]
pub enum Notifications {
    Enabled(bool),          // notifications = true
    Custom(Vec<String>),    // notifications = ["agent-turn-complete"]
}
```

When `Custom`, filtering checks `type_name()` against the allowed list (`tui/src/chatwidget.rs:7202-7206`). Valid filter keys: `"agent-turn-complete"`, `"approval-requested"`.

## Q3: What's the OSC9 payload format?

Plain text: `\x1b]9;<MESSAGE>\x07` (`tui/src/notifications/osc9.rs:22-24`).

No JSON encoding. Messages are human-readable strings like "Agent turn complete" or "Approval requested: <command>".

## Q4: What events trigger OSC9/BEL?

Four `Notification` variants (`tui/src/chatwidget.rs:7159-7164`), mapped to two filter keys:

| Variant | Filter key (`type_name()`) | Trigger site |
|---|---|---|
| `AgentTurnComplete` | `agent-turn-complete` | `chatwidget.rs:1370` |
| `ExecApprovalRequested` | `approval-requested` | `chatwidget.rs:2392` |
| `EditApprovalRequested` | `approval-requested` | `chatwidget.rs:2418` |
| `ElicitationRequested` | `approval-requested` | `chatwidget.rs:2427` |

All suppressed when terminal is focused (`tui/src/tui.rs:363-364`).

---

## Architectural Constraints for Extending Hooks to Approval Events

### The core problem

Hook dispatch lives in the **core layer**, not the TUI:
- `core/src/codex.rs:4521` — `AfterAgent` dispatch
- `core/src/tools/registry.rs:358` — `AfterToolUse` dispatch

The TUI's `ChatWidget` has **no access** to the hooks dispatcher. It communicates with core only via channels (`UnboundedSender<Op>` outbound, `async_channel<Event>` inbound). The `hooks()` method is `pub(crate)` on the session.

### What would be required (Option A: core-side dispatch)

Add hook dispatch in core at the approval request sites (`codex.rs:2232`, `2261`):

1. New `HookEvent::BeforeApproval { ... }` variant in `hooks/src/types.rs`
2. New `HookEventBeforeApproval` struct
3. New slot in `Hooks` struct (`hooks/src/registry.rs`)
4. Update exhaustive match in `hooks_for_event()` (`registry.rs:41-46`)
5. New `legacy_notify_json` match arm or separate payload builder
6. Config plumbing to register hooks against this event

### What would be required (Option B: expose hooks to TUI)

Pass a `Hooks` handle into `ChatWidget`. Breaks the current separation where TUI is a pure event consumer.

### Graceful degradation note

`legacy_notify_json()` returns `Err` for non-AfterAgent events, but the caller handles it gracefully — the command still spawns, just without the JSON arg (`user_notification.rs:59-61`). No crash, but no payload either.

---

## Key files

| File | Role |
|---|---|
| `hooks/src/types.rs` | `HookEvent`, `HookPayload` definitions |
| `hooks/src/registry.rs` | `Hooks` struct, `dispatch()`, `hooks_for_event()` |
| `hooks/src/user_notification.rs` | Legacy notify hook, `legacy_notify_json()` |
| `core/src/codex.rs:4517-4534` | AfterAgent hook dispatch site |
| `core/src/codex.rs:2190-2234` | `request_command_approval()` — potential dispatch site |
| `core/src/codex.rs:2236-2270` | `request_patch_approval()` — potential dispatch site |
| `core/src/tools/registry.rs:349-379` | AfterToolUse hook dispatch |
| `tui/src/chatwidget.rs:4246-4258` | TUI `notify()` + `maybe_post_pending_notification()` |
| `tui/src/chatwidget.rs:7159-7207` | `Notification` enum, `display()`, `type_name()`, `allowed_for()` |
| `tui/src/notifications/osc9.rs` | OSC9 escape sequence emission |
| `tui/src/tui.rs:360-385` | Terminal focus gate + backend dispatch |
| `core/src/config/types.rs:552-596` | `Notifications` enum, `NotificationMethod`, `Tui` config |
