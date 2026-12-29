# Competing journeys

Adjust these defaults to the merchant's policy.

1. Record the sign-in event time and wait the agreed interval. Recheck newer orders, an active cart and eligible browsing. Prioritize cart, then browse, then welcome. Abandonment events may arrive late. Inspect the underlying activity before a welcome message. If unavailable, suggest changing the delay or consolidating the decision in one flow.
2. For browsing, exclude purchases within the agreed window and newer carts. Clarify whether “three days” means 72 rolling hours or calendar days. Avoid guessing new-visitor status from 0 or 1.
3. After waiting, refresh cart and purchase state. Leave optional pagination fields blank by default in store actions. Do not require a total page count of one. Check coverage before inferring absence of orders.
4. Respect blocks and opt-outs. If journeys share a marketing cap, check it before each send and record the last eligible send only after documented step success. Flag race conditions if the check and update are separate. Treat channel reply windows separately. Cover both open and closed paths or use a suitable eligible template for both.
5. Keep order notifications independent of marketing caps. Use the supported event and actual code for each requested status. Deduplicate each transition. Link to the order's review page only after verified delivery.
