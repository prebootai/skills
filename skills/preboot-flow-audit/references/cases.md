# Investigation checklist

| Symptom | Evidence to inspect |
| --- | --- |
| Similar messages | Message identity, source, timestamps, re-entry, an older published flow or a campaign |
| Missing message | Trigger acceptance, eligibility, timeout path, exit conditions, template and channel |
| Incorrect personalization | Customer and line item, index, browsing limit and link accuracy |
| Apparently complete canvas | Required inputs, success and failure branches, bindings and `validate_flow` output |
| Recent publication | Check whether the run started on an older version. Do not assume retroactive changes. |

Summarize redacted evidence, confidence, impact, smallest correction and a regression scenario. Never replay a real incident against live recipients.
