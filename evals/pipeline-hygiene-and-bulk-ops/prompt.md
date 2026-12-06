---
name: pipeline-hygiene-and-bulk-ops
description: Pipeline hygiene using prepare_bulk_lead_action for >5 leads, record_lead_close for won sale, and archive_lead without deleting messages.
tags: [pipeline, bulk-ops]
runs: 2
max_turns: 12
allowed_tools: [Skill]
---

Necesito limpiar el embudo Ventas:
1) Etiqueta con "Seguimiento Q4" a los 12 leads inactivos del embudo Ventas.
2) Registra a Laura Cierre como venta ganada por 18500 MXN.
3) Archiva a Bot Spam Demo sin borrar sus mensajes.
