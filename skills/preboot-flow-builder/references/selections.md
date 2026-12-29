# Order selections and internal notes

For Salla, inspect order creation and order detail outputs. Look for checkout selections in `order_options[]`, line selections in `items[].options[]` and notes in `items[].notes`. Verify the actual fields. Preserve `0012`, `false` and zero. A surcharge cannot establish that a service was selected or paid for.

Match name and value within one option row on the same product line. Use verified IDs or exact matches specific to the service. “No installation requested” contains “installation requested”. Test acceptance, refusal, conflict and missing values. Preserve explicit refusals despite prices or partial matches.

Use `some` for existence and `collection` for transformations when supported. Before promising one summary from `iteration`, check the available `return` type and aggregation semantics. Never put a raw expression in a note. Explain unsupported aggregation and propose a testable alternative.

Show order-level options once, then one row per item with quantity and selections. When requested, add the note and assign the team once outside the loop. An internal note alone never authorizes customer contact.
