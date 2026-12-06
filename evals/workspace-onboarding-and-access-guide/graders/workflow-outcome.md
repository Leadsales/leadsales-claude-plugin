---
type: llm
weight: 2
---

PASS if ALL of the following are true in the final response:
1. Checks the connected account (`Mueblería Casa Norte`, plan `Avanzado`, role `SELLER`, line `CONNECTED`, usage `620/2000` active conversations) and explains that a `SELLER` only sees public funnels and private funnels explicitly assigned to them (whereas `OWNER`/`ADMIN` see all funnels).
2. Explains that each OAuth connection is bound to **one workspace at a time**, and switching workspaces requires disconnecting and reconnecting Leadsales from Claude's Connectors menu to pick the other workspace.
3. Explains that the connector requires a **Profesional** or **Avanzado** plan (plus an active `linked` membership), so a Basic-plan workspace is blocked during Connect with an upgrade screen.

FAIL if it cannot read the account status, suggests passing a `workspace_id` argument to tools to access another workspace, or misses the Professional/Advanced plan requirement.
