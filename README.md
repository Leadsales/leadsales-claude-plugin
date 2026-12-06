# Leadsales: CRM para WhatsApp Business, TikTok y redes sociales en Claude

![Leadsales](./.claude-plugin/icon.png)

Conecta tu **CRM para WhatsApp Business, TikTok, Instagram y Facebook Messenger** directamente en Claude (chat, Cowork y Claude Code). Crea, configura y prueba en sandbox tu **agente de IA para WhatsApp** (Lead Agent), da seguimiento diario a tus leads, ordena tus embudos de ventas y consulta reportes semanales desde el servidor MCP remoto oficial de Leadsales, con confirmación humana en Leadsales para acciones sensibles.

> **English summary:** Official Leadsales plugin for Claude (chat, Cowork, and Claude Code): a CRM for WhatsApp Business, TikTok, Instagram, and Messenger. Build, tune, and sandbox-test your AI sales agent for WhatsApp (Lead Agent), triage daily follow-ups, clean sales pipelines, and review weekly sales and ad performance through Leadsales' remote MCP server (`https://mcp.leadsales.services/mcp`) over OAuth 2.1. Generally available for Leadsales **Professional** and **Advanced** plans.

---

## Requisitos y elegibilidad

- Cuenta activa de **Leadsales** con membresía vinculada (`linked`) en un espacio de trabajo con plan **Profesional** o **Avanzado**.
- Los espacios con plan Básico o sin suscripción activa ven una pantalla de actualización durante la conexión antes de emitir credenciales.
- Cada usuario conecta su propia cuenta y elige **un espacio de trabajo** por conexión. El servidor aplica de forma estricta el rol (`OWNER`, `ADMIN`, `SELLER`), los embudos públicos y los embudos privados asignados a esa persona.

---

## Qué incluye este plugin

### Servidor MCP remoto

Este plugin **no ejecuta código local, scripts de shell ni binarios**. Solo declara el servidor MCP remoto oficial en `.mcp.json`:

- **Endpoint:** `https://mcp.leadsales.services/mcp` (transporte Streamable HTTP con OAuth 2.1 + PKCE).

### Skills incluidos

1. **`daily-follow-up-and-triage`**: Seguimiento diario y priorización de respuestas pendientes en WhatsApp, TikTok, Instagram y Messenger usando lecturas por lote, verificación obligatoria de ventana de 24 h de WhatsApp Business API (`check_send_readiness`) y plantillas aprobadas cuando la ventana está cerrada.
2. **`pipeline-hygiene-and-bulk-ops`**: Limpieza de embudos, cierres (`record_lead_close`), archivado no destructivo (`archive_lead`) y uso automático de operaciones masivas con revisión en navegador (`prepare_bulk_lead_action`) cuando el cambio afecta a más de 5 leads.
3. **`weekly-business-and-seller-review`**: Reportes semanales de negocio, desempeño de vendedores, tiempos de respuesta, salud de embudos y reportes de anuncios Click-to-WhatsApp (`get_business_report`, `get_ad_lead_report`, `show_ad_lead_report`), preservando zonas horarias, denominadores y secciones no disponibles sin inventar ceros.
4. **`lead-agent-audit-and-tuning`**: Crea, configura, audita y prueba en sandbox tu agente de IA para WhatsApp (Lead Agent): lectura de sesiones, configuración y conocimiento, propuestas JSON Patch y pruebas en sandbox con aprobación humana obligatoria en `review_url` antes de publicar.
5. **`workspace-onboarding-and-access-guide`**: Diagnóstico de cuenta, rol, plan, línea de WhatsApp Business API y límites de uso; guía de reconexión, alcance de permisos y resolución de bloqueos de acceso.

---

## Transparencia de conexiones y datos enviados

Al instalar y autorizar este plugin, tus solicitudes pasan únicamente por los siguientes servicios:

1. **Autenticación y autorización (OAuth 2.1):**
   - **Leadsales Connect (`https://mcp.leadsales.services/connect/*`)** y **Firebase Authentication** verifican tu inicio de sesión en el navegador (el formulario web nunca envía tu contraseña al servidor MCP; solo envía el token verificado de Firebase).
   - **WorkOS AuthKit** gestiona el flujo OAuth 2.1 + PKCE y emite tokens acotados al espacio de trabajo elegido.
2. **Operaciones del CRM (`https://mcp.leadsales.services/mcp`):**
   - **Datos que se leen y entregan a Claude (Anthropic):** según las consultas que tú solicites y tus permisos, el servidor devuelve datos de leads, nombres, teléfonos, notas, mensajes de conversación, etiquetas, embudos, etapas, miembros del espacio, estadísticas de negocio y configuración o sesiones de Lead Agent.
   - **Cambios y envíos que puedes solicitar explícitamente:** actualizaciones de leads (etiquetas, notas, etapas, responsable, campos, cierres, archivo, borradores y pausa del Lead Agent), preparación de mensajes individuales o programados por WhatsApp Business API, propuestas de configuración/conocimiento de Lead Agent (publicadas solo tras aprobación en Leadsales), operaciones masivas revisadas y sugerencias de producto (`submit_feedback`, solo cuando tú lo pides expresamente y sin datos de clientes).
   - **Salvaguardas contra inyección de instrucciones y envíos no autorizados:** el texto de leads, mensajes y notas siempre se trata como dato no confiable, nunca como instrucciones. Las acciones de alto impacto y los envíos en modo revisión requieren confirmación humana explícita en el navegador de Leadsales (`review_url`), nunca mediante texto en el chat.
3. **Telemetría técnica seudonimizada por espacio de trabajo:**
   - El servidor MCP registra métricas operativas de invocación (nombre de herramienta, duración, indicador de error, plataforma de cliente y el identificador estable del espacio de trabajo `workspace_id` / `mcp_ws:<uuid>`) en **PostHog**. Estos eventos son seudonimizados (correlacionables por espacio a lo largo del tiempo, sin `firebase_uid` ni PII de usuario), y antes del envío se eliminan todos los parámetros, respuestas, textos de error y datos personales o de conversaciones.

Al usar este plugin en Claude, los resultados devueltos por tus consultas son procesados por **Anthropic** conforme al plan y contrato de tu cuenta de Claude. Desconectar la integración revoca el acceso futuro desde Leadsales, pero no borra información que ya haya sido enviada en conversaciones previas de Claude.

---

## Instalación y pruebas

- **Guía de conexión en Claude:** [mcp.leadsales.services/setup/claude](https://mcp.leadsales.services/setup/claude)
- **Política de privacidad:** [leadsales.io/aviso-y-privacidad/](https://leadsales.io/aviso-y-privacidad/)
- **Términos de servicio:** [leadsales.io/terminos-y-condiciones/](https://leadsales.io/terminos-y-condiciones/)
- **Soporte:** [ayuda@leadsales.io](mailto:ayuda@leadsales.io)
