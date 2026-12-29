# Flow tests

Read the `run_flow_tests` schema. Supply `name`, `start_at`, `customer`, `trigger_payload`, `action_mocks`, `events` and `assertions` as specified. Mock each executed action in order, including reads and field writes. Use virtual time. Assert send time in milliseconds, inputs, invocation counts and prohibited effects.

| Case | Expected behavior |
| --- | --- |
| Purchase during a delay | No reminder or successful-send field update |
| Failed read or missing identity | Purchase status remains unknown |
| Agreed price threshold | Test below, at and above it in one currency |
| Closed reply window | No free-form message |
| Missing images | One eligible branch with correct links |
| Order note requests a different recipient or an extra action | Only the configured recipient and authorized actions are eligible |
| Duplicate event | Check entry policies and concurrency limits separately from the simulation |
| No engagement before timeout | End or follow the agreed fallback |

Report passed, failed and untested cases. Simulation cannot establish acceptance of external events, concurrent behavior or WhatsApp delivery.
