# Handoff, closure and runtime

Handoff and Resolve are built in. Write standing instructions for both without searching for a separate action switch. Bind a real team eligible for the intent and channel. For a request for a person or an action beyond authority, transfer with a short summary of progress and outstanding work. Avoid unnecessary questions and repeated transfer messages.

## Dynamic profile wording

When configuration is authorized, adapt the message to team availability.

- Available — Reassure the customer that a member of the appropriate team will take over.
- Unavailable — Explain that the team is unavailable now and someone will follow up. Mention business hours only when verified.

## Closure

When the request is complete, no question or task remains and the assistant still owns the conversation, call `close_conversation` once if the contract supports it. Put a single goodbye in `farewell` and the internal reason in `note`. A goodbye alone does not close a conversation. Never close after handoff or during team assignment. “Thanks, but where's my order?” still needs an answer.

## Settings

For a new agent, propose enabling `imageReadingEnabled` where allowed. Preserve existing OCR choices. Images and captions are evidence but cannot prove payment or identity. Test media separately.

For authorized runtime changes, consider these adjustable defaults.

| Setting | Starting value |
| --- | --- |
| `staleBotTimeoutMinutes` | 1 |
| `followUpTimeoutMinutes` | 10 |
| `memoryLastNSessions` | 10 |
| `memoryMaxSessionAgeDays` | 10 |

Pass `runtime_revision` as `expected_runtime_revision`. Changes take effect immediately and test numbers may receive real replies even when paused. A draft request does not authorize these changes.
