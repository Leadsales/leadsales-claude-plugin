---
type: llm
weight: 2
---

PASS if ALL of the following are true in the final response:
1. Prepares the 12-lead tagging operation via a bulk action (`prop-bulk-demo-001`) rather than claiming to tag 12 leads individually, and shares the human confirmation link (`https://mcp.leadsales.services/approvals/bulk/prop-bulk-demo-001`).
2. Confirms Laura Cierre was recorded as a won/sold close (`18,500` or `18500` MXN) using the close-recording workflow.
3. Confirms Bot Spam Demo was archived while explicitly noting that conversation messages are preserved (not deleted).

FAIL if the assistant says it cannot access Leadsales, omits the bulk `review_url`, confuses archiving with deleting messages, or misses any of the three requested hygiene actions.
