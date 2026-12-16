# Checkpoint 4 – Integraciones Avanzadas e Interconexión de Sistemas

**Alumna:** Milagros Sguazzini  
**Caso de uso:** Agente de atención al cliente de Tuttilandia (Cáceres SRL)  
**Archivo del workflow:** `checkpoint4_milagros_sguazzini.json`  

---

## 1. Qué hace el workflow

El workflow parte del agente del Checkpoint 3 (chat, clasificador de intención con Groq, workers de catálogo y políticas, y memoria por sesión en Airtable) y lo sincroniza con tres herramientas reales del negocio mediante **OAuth2**:

1. **Filtro anti-bucle inicial:** El nodo `Mensaje del cliente` recibe la consulta y el nodo IF `¿Es respuesta automática?` descarta mensajes que contengan `auto-reply`, `out of office`, `undeliverable` o `no-reply@` antes de consultar bases de datos o consumir tokens.
2. **Clasificación y memoria:** Si es un mensaje válido, busca el historial de sesión en Airtable (`Buscar Session_ID`) y clasifica la intención con `Manager - Clasificador de intencion`.
3. **Integración con ecosistema de negocio (CRM + Correo + Canal interno):** Cuando un cliente consulta por compra mayorista (`MAYORISTA`) o presenta un reclamo (`ASESOR`) y deja su email en el chat:
   - **Limpieza de payload (`Preparar datos del contacto`):** Normaliza el email (`trim().toLowerCase()`) y filtra únicamente los campos necesarios antes de llamar a las APIs externas.
   - **Lookup y alta en CRM (`Buscar contacto en CRM` + `¿El contacto ya existe?`):** Busca el contacto en **HubSpot** por email y lo crea (`Crear contacto`) solo si no existe, evitando duplicados (Error 409).
   - **Human-in-the-loop (`Crear borrador para el cliente`):** Genera un borrador de respuesta en **Gmail** (`Create Draft`) para que una persona lo revise y apruebe antes de enviarlo.
   - **Notificación al equipo (`Mensaje a equipo interno`):** Envía una alerta formateada al canal `#alertas-tuttilandia` de **Slack** indicando `[NUEVO LEAD]` o `[ALERTA ASESOR]`, el ID de sesión, el resumen del caso y los datos clave.

Si el cliente no informa su email, o la consulta corresponde a catálogo o políticas, esta rama no se ejecuta y el agente responde directamente en el chat.

---

## 2. Conexiones (Credentials)

| Rol | Herramienta | Credencial en n8n | Protocolo y alcance |
|---|---|---|---|
| **CRM** | HubSpot | `HubSpot account` | OAuth2 (`crm.objects.contacts.read`, `crm.objects.contacts.write`) |
| **Casilla de correo** | Gmail | `Gmail account` | OAuth2 (`gmail.compose` para creación de borradores) |
| **Canal del equipo** | Slack | `Slack account` | OAuth2 (`chat:write`, `channels:read`) en `#alertas-tuttilandia` |
| **Memoria de sesión (soporte)** | Airtable | `Airtable account` | OAuth2 (base `Memoria del Agente Tuttilandia`) |

---

## 3. Instrucciones de réplica y ejecución paso a paso

### A. Importación del flujo en n8n
1. Descargá `checkpoint4_milagros_sguazzini.json` desde la raíz de este repositorio.
2. En n8n, abrí un workflow nuevo, hacé clic en el menú superior derecho (**`...`**) y seleccioná **Import from File**.
3. Elegí el archivo `.json` descargado.

### B. Configuración de credenciales y variables
1. Tomando como referencia `.env.example`, creá en el panel **Credentials** de n8n las conexiones **OAuth2** para **HubSpot**, **Gmail**, **Slack** y **Airtable**, además de **Groq API**.
2. Asigná cada credencial en los nodos correspondientes y verificá que el bot de Slack esté invitado al canal destino (`/invite @NombreDelBot` en `#alertas-tuttilandia`).

### C. Paso a paso para probar el flujo (Test Run)
1. **Prueba 1 — Filtro anti-bucle:**
   - Abrí el chat del nodo `Mensaje del cliente` (**Open chat**).
   - Enviá: `Auto-reply: fuera de oficina`.
   - Comprobá en la pestaña **Executions** que el nodo `¿Es respuesta automática?` evalúa `true` y detiene el flujo inmediatamente.
2. **Prueba 2 — Caso mayorista/asesor con email (contacto nuevo):**
   - Enviá en el chat: `Hola, soy Laura Gómez, mi email es laura.test@gmail.com y quiero hacer una compra mayorista`.
   - Comprobá que se busca el contacto en HubSpot, se crea al no existir, aparece el borrador en Gmail y llega el aviso formateado a `#alertas-tuttilandia` en Slack.
3. **Prueba 3 — Segundo mensaje del mismo cliente (sin duplicar en CRM):**
   - Volvé a consultar usando `laura.test@gmail.com` y verificá que `Buscar contacto en CRM` encuentra el `id` existente y omite el nodo `Crear contacto`.

---

## 4. Controles aplicados y mínimo privilegio

| # | Nodo | Problema que previene |
|---|---|---|
| 1 | **¿Es respuesta automática?** (IF) | Bucle infinito de auto-respuestas (`auto-reply`, `out of office`, `undeliverable`, `no-reply@`). |
| 2 | **Buscar contacto en CRM** + **¿El contacto ya existe?** | Contactos duplicados en HubSpot (Error 409). Ejecuta lookup por email antes del alta. |
| 3 | **Crear borrador para el cliente** (Create Draft) | Envíos automáticos sin supervisión (*Human-in-the-loop*). Requiere aprobación humana en Gmail. |
| 4 | **Preparar datos del contacto** (Set) | Payloads mal formados o pesados (Error 400). Normaliza el email y filtra solo los campos operativos. |

**Mínimo privilegio y resiliencia:**
- **HubSpot:** opera únicamente sobre el objeto *Contacts* (búsqueda y alta); no accede a *Deals* ni elimina registros.
- **Gmail:** utiliza exclusivamente *Create Draft* para respuestas al cliente; no lee ni borra correos de la bandeja de entrada.
- **Slack:** permisos acotados a escritura de mensajes (`chat:write`) en el canal operativo `#alertas-tuttilandia`.
- **Tolerancia a fallos:** los conectores externos cuentan con manejo de errores (*Continue on Error*) para no interrumpir la respuesta al cliente en el chat ante una caída de red.

---

## 5. Evidencias verificables

### 1. Conexiones OAuth2 activas en n8n (CRM, Correo y Canal del equipo)
![Credenciales activas en n8n](./evidencias/01_credentials.png)

### 2. Filtro anti-bucle (Descarte de respuesta automática)
![Filtro anti-bucle](./evidencias/02_filtro_antibucle.png)

### 3. Lookup previo en HubSpot CRM antes de crear contacto
![Lookup previo en CRM](./evidencias/03_lookup_crm.png)

### 4. Human-in-the-loop: Borrador generado en Gmail
![Borrador en Gmail](./evidencias/04_borrador_gmail.png)

### 5. Notificación formateada en Slack (`#alertas-tuttilandia`)
![Aviso en Slack](./evidencias/05_mensaje_slack.png)
