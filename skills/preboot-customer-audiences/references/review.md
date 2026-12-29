# Match records and review differences

Preserve the original source identity. Normalize phone numbers to international format with a known country code. Separate invalid and shared numbers. Prefer a trusted ID, followed by a complete unambiguous number. Give a redacted exceptions list.

- For small tag changes read the tag revision before `change_customer_tag_membership`. For larger changes use the fixed audience revision, `change_audience_tag_membership` and `get_audience_tag_change` until the result settles.
- Compare field values and revisions. Update only requested fields. A shared external identity may violate a uniqueness constraint.
- For `analytics_query`, return internal `customer_id` from permitted project tables. Avoid improvised ID lists and partial previews. Check that activity conditions do not exclude new customers unintentionally. If no supported source exists, suggest an authorized file or verifiable segment.
- Reconcile both directions after writing and report failures. Mask phone numbers in shared summaries.
