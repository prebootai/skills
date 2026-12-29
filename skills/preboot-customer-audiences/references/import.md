# CSV import

Use `get_customer_csv` for a ready file in the project. Confirm delimiter, header, column order, phone encoding, existing-record policy and tag mapping. Displayed rows are a sample. `preview_customer_import` saves a review. Only run it when the request covers that write. A comparison alone stays read-only. Check `get_customer_import` until validation finishes and inspect conflicts and excluded rows.

Require authorization for both the import and the excluded-row policy before `import_customers`. Copy `import_id` and the approved plan revision. Set `allow_excluded_rows` according to that decision. Starting the job leaves completion unconfirmed. Read back the final result and reconcile the number set, fields and tags. Never upload a private list to a public URL.
