---
name: workspace-onboarding-and-access-guide
description: Diagnóstico de cuenta conectada, rol, permisos de embudos, estado de línea WhatsApp API, límites del plan, cambio de espacio de trabajo y requisitos de elegibilidad en Leadsales. Úsalo cuando el usuario pregunte por qué no ve ciertos embudos, cómo cambiar de workspace, estado de su línea/plan o por qué no puede conectar Leadsales.
---

# Diagnóstico de acceso, permisos y conexión (Leadsales)

Sigue este flujo cuando el usuario tenga dudas sobre qué espacio está conectado, por qué solo ve ciertos embudos, cómo cambiar de espacio de trabajo, límites del plan o errores al conectar Leadsales en Claude.

## 1. Diagnostica la conexión actual primero

Llama en paralelo a las herramientas de diagnóstico disponibles:
- `get_account` (espacio conectado, rol `OWNER`/`ADMIN`/`SELLER`, estado `linked`, plan y alcance de embudos).
- `get_whatsapp_line` (estado de la línea de WhatsApp Business API y si Meta la tiene en pausa o restringida).
- `get_usage_limits` (conversaciones activas y asientos usados frente al tope del plan).

## 2. Explica con exactitud las reglas de acceso de Leadsales

1. **Alcance por rol (`OWNER`/`ADMIN` vs. `SELLER`):**
   - `OWNER` y `ADMIN` tienen acceso a todos los embudos del espacio y pueden configurar el Lead Agent (con aprobación en navegador).
   - `SELLER` solo ve **embudos públicos y los embudos privados que le fueron asignados explícitamente** en Leadsales. Si le falta un embudo privado, debe pedir a un propietario o administrador que se lo asigne en Leadsales.
2. **Un espacio de trabajo por conexión OAuth (sin `workspace_id` en herramientas):**
   - Cada conexión OAuth en Claude queda vinculada a **un solo espacio de trabajo** elegido en la pantalla de autorización.
   - Ninguna herramienta acepta un parámetro `workspace_id` para cruzar a otro espacio.
   - Para cambiar a otro espacio de trabajo: abre **Customize → Connectors** en Claude, selecciona **Leadsales**, desconecta la cuenta y vuelve a conectarla eligiendo el nuevo espacio de trabajo (consulta la guía de configuración oficial de Leadsales en el listado del plugin).
3. **Elegibilidad de plan y membresía (Disponibilidad General):**
   - El conector requiere un plan **Profesional** o **Avanzado** y una membresía activa en estado **`linked`**.
   - Los espacios con plan **Básico** o sin suscripción activa son bloqueados durante la pantalla de conexión con un enlace para actualizar el plan en Leadsales (antes de completar la autorización).
   - Los usuarios con membresía `pending`, `unlinked` o `unlinking` no pueden conectar ni ejecutar lecturas o cambios hasta que un propietario/administrador active su usuario.
