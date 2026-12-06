---
name: lead-agent-audit-and-tuning
description: Auditoría de sesiones y escalaciones del Lead Agent, lectura de configuración/conocimiento, propuestas JSON Patch y pruebas en sandbox en Leadsales. Úsalo cuando el usuario quiera auditar su Lead Agent, investigar escalaciones o proponer cambios de configuración o conocimiento en Leadsales.
---

# Auditoría y ajuste del Lead Agent (Leadsales)

Sigue este flujo cuando el usuario quiera revisar el desempeño del Lead Agent, investigar por qué escala conversaciones o ajustar su configuración/saludo/conocimiento en Leadsales.

## 1. Verifica rol y diagnostica con datos reales

1. Llama a `get_account` para confirmar que el usuario es `OWNER` o `ADMIN` (solo propietarios y administradores pueden configurar el Lead Agent; un `SELLER` solo puede recibir recomendaciones de solo lectura).
2. Llama a `get_lead_agent_status`, `get_lead_agent_outcomes` y `read_lead_agent_configuration` (o `get_lead_agent_context` con `page_size: 1`) para obtener el estado actual, los motivos reales de escalación y la configuración vigente.
3. Regla de precisión analítica:
   - Presenta las sesiones totales, escalaciones y principales disparadores (`by_trigger`).
   - Aclara siempre que **sesiones menos escalaciones no equivalen automáticamente a resoluciones confirmadas**.
   - Separa claramente: **observación** (datos del CRM), **hipótesis** y **recomendación**.

## 2. Propón cambios sin tocar producción y prueba en sandbox

1. Nunca afirmes que el cambio ya se publicó en producción.
2. Prepara el ajuste con **`prepare_lead_agent_change`** (parche estructurado sobre la configuración actual) o `prepare_lead_agent_knowledge` (para archivos de texto de conocimiento). Esto crea una propuesta (`proposal_id`) y devuelve un **`review_url`** sin modificar el agente en vivo.
3. Ejecuta **`run_lead_agent_sandbox_test`** con el `proposal_id` y un mensaje simulado de cliente para mostrar al usuario cómo respondería el agente con el nuevo saludo o ajuste (`changed_live_config: false`).

## 3. Entrega lista para aprobación humana

Cierra siempre con:
1. Hallazgos de la auditoría y advertencia de resoluciones vs. no-escalaciones.
2. Respuesta simulada obtenida en el sandbox.
3. El enlace completo **`review_url`** indicando que un `OWNER` o `ADMIN` debe revisarlo y aprobarlo en el navegador de Leadsales para publicar en producción (escribir *"apruébalo"* en el chat no publica el cambio).
