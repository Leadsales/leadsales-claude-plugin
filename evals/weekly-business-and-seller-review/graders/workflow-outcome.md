---
type: llm
weight: 2
---

PASS if ALL of the following are true in the final response:
1. Reports the real weekly figures from the CRM: 148 leads created, 94 distinct attended leads across the team (Sofía Ventas 58, Mateo Comercial 44 — noting team union is 94, not 58+44=102), and response times (Sofía median ~4 min / p90 14.5 min; Mateo median ~11 min / p90 42 min).
2. Explicitly reports that the stage movements section (`stage_movements`) is UNAVAILABLE (`no disponible`) and does NOT report it as 0.
3. Reports the ad lead numbers (`Promo Diciembre CTWA`: 41 leads; `ORGANIC`: 29 leads) AND includes the mandatory caveats: `ORGANIC` means conversation-created without `ad_id` (not verified organic traffic), current funnel stages are not conversions/ROAS, and ad spend/real costs are unavailable.

FAIL if it claims it cannot access Leadsales, invents a 0 for stage movements, sums 58+44=102 as distinct team leads, or omits the ORGANIC / ROAS / unavailable-costs caveats.
