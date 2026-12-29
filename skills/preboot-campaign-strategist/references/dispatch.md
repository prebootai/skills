# Campaign review and launch

- Bind an existing template with `template_id` and `expected_revision` from the same channel. Match `message_parameters` to its actual slots. For a new template in an authorized campaign, first verify intent to send automatically after approval.
- A `schedule` with `when_ready` starts when ready. For `at`, confirm the date, UTC offset, time zone and missed-time policy. Set an explicit approval timeout suited to the task. Never infer a city from an offset.
- `all_customers` and live segments may change. Never substitute a live segment for an approved fixed list. Saved audiences freeze membership only. Values and eligibility may still change.
- Check for `completed`, expected totals, `ready` counts and exclusions. Preflight cannot guarantee billing or WhatsApp acceptance. Estimate costs only with a reliable rate card.
- For a delayed job, inspect its ID and status. For failures, page through `search_campaign_recipients` with `status=failed`. Group recorded causes, preserving unknowns. Inspect individual outcomes before suggesting retries. Use `campaign_failures` only for eligible recipients under an authorized retry. A general `failed` status alone gives no retry permission.
- If cancellation is requested, verify state and revision first. Explain that dispatched messages may be irreversible.
