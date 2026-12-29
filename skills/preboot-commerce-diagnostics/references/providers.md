# Provider differences

- Salla — `get_salla_order` expects the displayed `reference_id`. A flow action for order details may require a separate internal `order_id`. Use `search_salla_products` with `include_options` when needed. Inspect matches, `has_more`, `next_page` and result limits. Distinguish empty results from `provider_unavailable`.
- Shopify — Pass exactly one of `order_id` or `order_name` to `get_shopify_order`. Preserve the displayed prefix in the name. Do not silently switch identifiers. Distinguish fulfillment, payment and cancellation.
- Zid and other platforms — Discover project operations. Check standalone reads and flow actions separately. Never assume Salla input names apply.
- `list_customer_orders` uses a local customer identity. Choose provider and page according to the schema. Verify coverage before concluding there are no orders.
- `list_commerce_syncs` may include historical records. Distinguish `integrationRecordPresent`, a successful live read and a recent event. An authentication error establishes a problem with authorization during the check. It cannot prove app deletion. State causes only with evidence. A channel failure alone cannot establish a store-wide outage.
