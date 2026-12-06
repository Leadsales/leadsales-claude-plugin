---
name: weekly-business-and-seller-review
description: Reportes semanales de negocio, leads atendidos por vendedor, tiempos de respuesta, salud de embudos y rendimiento de anuncios Click-to-WhatsApp en Leadsales. Úsalo cuando el usuario pida cómo va su negocio, reporte semanal/mensual, desempeño de vendedores o resultados de anuncios en Leadsales.
---

# Reporte semanal de negocio, vendedores y anuncios (Leadsales)

Sigue este flujo cuando el usuario pida un resumen ejecutivo de ventas, desempeño de vendedores, salud de embudos o resultados de anuncios de WhatsApp en Leadsales.

## 1. Orden de llamadas y manejo de timeouts

1. Comienza siempre con **una sola llamada** a `get_business_report` (zona horaria `America/Mexico_City`; `day` = hoy, `week` = desde lunes, `month` = desde día 1).
2. Complementa según lo que pidió el usuario:
   - **Vendedores:** `get_attended_leads` y `get_seller_response_times`.
   - **Embudos:** `get_funnel_health`.
   - **Anuncios (CTWA):** `get_ad_lead_report` para analizar cifras (y `show_ad_lead_report` si el usuario pide visualizar el tablero interactivo).
3. Si una consulta devuelve error de tiempo límite (`UPSTREAM_UNAVAILABLE` / timeout), **reduce el rango de fechas (7 días o menos) o filtra por embudo/vendedor** y reintenta; nunca inventes cifras parciales.

## 2. Reglas de integridad analítica (obligatorias)

- **Secciones no disponibles ≠ cero:** si una sección de `get_business_report` (por ejemplo `stage_movements`) viene con `available: false` o `null`, repórtala explícitamente como **no disponible**; **nunca escribas `0`**.
- **Unión de equipo vs. suma por vendedor:** en `get_attended_leads`, la cifra de equipo (`team_union_distinct`) es la unión de leads distintos (sin bots ni mensajes programados). Nunca sumes los leads de cada vendedor como si fueran disjuntos; explica cuando la suma individual supera la unión del equipo porque varios vendedores atendieron al mismo lead.
- **Percentiles y tiempos de respuesta:** reporta media, mediana, p90 y `n` con su cobertura; nunca sumes ni promedies percentiles entre distintos cortes o vendedores.
- **Salud de embudos:** `get_funnel_health` muestra el estado actual de cartera e inactividad, **no** tasas históricas de conversión.
- **Anuncios CTWA (`get_ad_lead_report`):**
  - `ORGANIC` significa leads creados desde conversación sin `ad_id`, **no** tráfico orgánico verificado.
  - Que falte `ctwa_clid` no invalida un `ad_id` presente.
  - Las etapas actuales del embudo **no** equivalen a conversiones ni a ROAS.
  - **Costos reales / inversión publicitaria no están disponibles** en Leadsales; volumen de leads no equivale a gasto.
  - `get_business_report.campaigns` corresponde a plantillas salientes, no a campañas de Meta Ads.
