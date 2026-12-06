---
name: pipeline-hygiene-and-bulk-ops
description: Limpieza de embudos, etiquetado masivo, registro de cierres de venta (vendido/perdido/resuelto) y archivado seguro de leads en Leadsales. Úsalo cuando el usuario pida limpiar embudos, actualizar muchos leads a la vez, registrar una venta ganada/perdida o archivar leads en Leadsales.
---

# Higiene de embudos y operaciones masivas (Leadsales)

Sigue este flujo cuando el usuario pida limpiar embudos, mover o etiquetar múltiples leads, registrar cierres o archivar conversaciones en Leadsales.

## 1. Descubre IDs autorizados antes de actuar

1. Llama a `list_pipelines` para resolver el `funnel_id` y `stage_id` exactos, y a `list_tags` para los `tag_id` existentes. Nunca inventes IDs ni pidas `workspace_id`.
2. Usa `find_leads` con filtros acotados (embudo, etapa, etiqueta o inactividad) para identificar los leads afectados y confirmar el volumen exacto.

## 2. Regla del umbral masivo (> 5 leads)

- Si una acción de etiquetado, cambio de etapa o asignación afecta a **más de 5 leads**, **NO hagas un bucle llamando `tag_lead`, `move_lead` o `assign_lead` uno por uno**.
- Usa **`prepare_bulk_lead_action`** para preparar una sola operación masiva revisable.
- Comparte siempre el `proposal_id`, el conteo exacto de leads afectados (`matched_count`) y el enlace `review_url` para que la persona apruebe la operación masiva en el navegador de Leadsales. Nunca afirmes que el cambio masivo ya se aplicó antes de la confirmación.

## 3. Cierres de venta vs. archivado

- **Registrar venta ganada, perdida o caso resuelto:** usa **`record_lead_close`** (indicando `type: "sold" | "lost" | "resolved"`, y en ventas ganadas incluye `amount` y `currency`, por ejemplo `MXN`). No uses solo `move_lead` cuando el usuario pidió registrar el cierre comercial con monto.
- **Archivar leads (spam, duplicados, conversaciones concluidas):** usa **`archive_lead`**. Aclara siempre al usuario que **archivar conserva intactos los mensajes e historial de la conversación** (no borra datos) y que puede revertirse con `unarchive_lead`.
- Si una llamada directa devuelve `status: "repeated"`, infórmalo sin repetirla salvo que el usuario confirme explícitamente repetir.

## 4. Reporte final

Resume en tres bloques claros:
1. Cambios directos aplicados (con `result_uuid` o `lead_id` afectado).
2. Operaciones masivas preparadas pendientes de aprobación humana, con su `review_url` completo.
3. Confirmación de que ningún mensaje ni dato histórico fue eliminado.
