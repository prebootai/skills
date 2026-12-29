# Template slots and media

Use descriptive lowercase names with underscores. Supply synthetic examples for each variable. Check numbering within each component. Give placeholders enough surrounding context and avoid adjacent variables.

| Stage | Check |
| --- | --- |
| Copy | Use a public order number with a safe sample such as 1234. Distinguish body and button variables. |
| Media sample | Use an authorized HTTPS URL in `sample_media` if needed. Exclude private documents. |
| Send bindings | Read `parameter_slots` and `campaign_parameter_support_error` on the existing template. Use the returned slot ID, such as `body.1`, when present. |
| Dynamic button | Check the actual slot schema. Tracking may require no value from the sender. |
| Carousel | Verify card count, consistent structure, matching product, image and destination per card. |
| After submission | Check status, language, channel and final category. Do not message recipients at this stage. |

Keep review samples separate from live media. Stop when a required value has no safe fallback.
