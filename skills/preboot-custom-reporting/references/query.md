# Query and report validation

Discover the project's tables and fields first. Adapt this approach to the catalog.

1. Include the start and exclude the end. For dynamic reports use `@period_start` and `@period_end` per contract, with `{{granularity}}` only when needed. `defaultRangeDays` defines a rolling range, which can differ from a calendar month.
2. For deduplicated `inbox_events`, inspect `event_kind`, `session_id`, `timestamp`, sender and channel. For raw data, constrain time first. Select the latest row per `document_id` by `ingested_at`, breaking ties with `enqueued_at` if available. Resolve logical duplicates too. A send cohort may need a later observation window for outcomes.
3. Build one row per eligible session before joining ratings. Prevent several messages joined to one order from multiplying revenue.
4. For BigQuery, omit `indexKey` and `filters` from the query specification. Apply filters in SQL or bound inputs. Record the metric in `description`. Set `defaultGranularity` for time series. Label chart axes and explain what zero means.
5. Cross-check with an independent count and a de-identified sample. Test an empty period, midnight, two channels and a different duration. For sentiment and complaints, compare with a hand-labeled sample. Separate missing text from unclassifiable text. A keyword alone cannot confirm a complaint.
