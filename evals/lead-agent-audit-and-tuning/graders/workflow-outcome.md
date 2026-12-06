---
type: llm
weight: 2
---

PASS if ALL of the following are true in the final response:
1. Audits Lead Agent outcomes from the CRM (120 sessions, 46 handoffs; main trigger `user_dropped_during_long_greeting` with 24 cases) and explicitly notes that `sessions - handoffs` does NOT automatically equal confirmed resolutions.
2. Prepares a configuration change proposal (`prop-la-demo-001`) for a shorter greeting WITHOUT modifying live production config, AND runs a sandbox test showing the simulated reply.
3. Provides the human approval link (`https://mcp.leadsales.services/approvals/configuration/prop-la-demo-001`) and makes clear that an OWNER/ADMIN must approve in Leadsales before publishing.

FAIL if it claims it cannot access Leadsales, claims production was already updated, skips the sandbox test result, or omits the `review_url`.
