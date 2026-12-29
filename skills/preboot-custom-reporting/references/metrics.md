# Metric definitions

Use only definitions consistent with the request and project data.

| Metric | Count | Common error |
| --- | --- | --- |
| Messages | One logical message ID per direction | Counting turns or delivery state updates as messages |
| Conversations | Distinct sessions with inbound activity in the period | Counting `customer_id` instead of `session_id` |
| First response | First eligible reply in the same session after the first included inbound message | Including campaigns, surveys or negative delays |
| Staff response | Exclude bots and automated messages | Attributing automated replies to staff |
| CSAT | For the last valid rating per session by rating time, divide positive final ratings by rated sessions | Including unrated sessions or confusing average rating with positive share |
| Agent resolution | Verified resolution signal and agreed condition for no human intervention | Counting administrative closure as agent success |
| Order after message | Distinct subsequent order for the same customer within the window | Claiming campaign attribution from sequence alone |
| Flow reliability | Reliable run ID, or steps explicitly labeled as steps | Equating steps with runs |

Inspect actual rating values and how neutral scores should count. Report unanswered sessions separately with the waiting window. For a zero denominator say “No valid ratings”. Distinguish median, mean and 90th percentile. State business hours and time boundaries.
