# Checkpoint 4 – Integraciones Avanzadas e Interconexión de Sistemas

**Alumna:** Milagros Sguazzini
**Caso de uso:** agente de atención al cliente de Tuttilandia (Cáceres SRL)
**Archivo del workflow:** `checkpoint4_milagros_sguazzini.json`

## 1. Qué hace el workflow

El workflow parte del agente del Checkpoint 3 (chat, clasificador de intención, workers de catálogo y políticas, y memoria por sesión en Airtable) y le suma tres integraciones con herramientas reales del negocio.

Cuando un cliente consulta por compra mayorista o presenta un reclamo y deja su email en el chat, el flujo:

1. Busca el contacto en el CRM (HubSpot) y lo crea solo si no existe.
2. Deja un borrador de email para el cliente en Gmail, pendiente de aprobación humana.
3. Avisa al equipo por email interno, con el tag `[NUEVO LEAD]` o `[ALERTA ASESOR]`, el ID de sesión, el resumen del caso, el motivo de derivación y los datos clave.

Si el cliente no informa su email, o la consulta es de catálogo o políticas, esta rama no se ejecuta y el agente responde en el chat como antes.

## 2. Conexiones (Credentials)

| Rol | Herramienta | Autenticación |
|---|---|---|
| CRM | HubSpot | OAuth2 |
| Correo (cliente y equipo) | Gmail | OAuth2 |
| Memoria del agente | Airtable | OAuth2 |

![Credentials en n8n](credentials.png)

**Aclaración sobre Gmail:** se utiliza una única credencial de Gmail para dos roles distintos, que se mantienen separados por operación y destinatario:

- **Canal externo (cliente):** operación *Create Draft*, con el email del cliente como destinatario. El mensaje no se envía solo.
- **Canal interno (equipo):** operación *Send*, dirigida a la casilla operativa [casilla del equipo], con metadatos estructurados.

## 3. Controles aplicados

| # | Nodo | Problema que previene |
|---|---|---|
| 1 | **¿Es respuesta automática?** (IF, justo después del trigger) | Bucle infinito de auto-respuestas. Descarta mensajes con `auto-reply`, `out of office`, `undeliverable` o `no-reply@`. |
| 2 | **Buscar contacto en CRM** + **¿El contacto ya existe?** (Look up antes del Create) | Contactos duplicados (error 409). El contacto se crea solo si la búsqueda por email no lo encuentra. |
| 3 | **Crear borrador para el cliente** (Create Draft) | Envíos automáticos sin revisión. Es el punto Human-in-the-loop: una persona revisa y envía el borrador. |
| 4 | **Preparar datos del contacto** (Set) | Payloads mal formados o excesivos (error 400). Deja solo email, nombre, categoría, resumen, datos clave, respuesta y session_id, y normaliza el email (sin espacios ni mayúsculas). |

Controles complementarios:

- La rama se activa solo para las categorías MAYORISTA y ASESOR **con email informado**, para no crear contactos sin datos de contacto.
- Los nodos de Gmail y HubSpot están configurados para continuar ante un error, de modo que una caída externa no impida que el cliente reciba su respuesta en el chat.

## 4. Mínimo privilegio

- **HubSpot:** el flujo solo busca y crea o actualiza contactos. No usa deals, eliminación ni otros objetos del CRM.
- **Gmail:** solo se usan las operaciones *Create Draft* y *Send*. El flujo no lee la bandeja de entrada ni elimina mensajes.
- **Airtable:** acceso limitado a la base de memoria del agente.
- **Datos personales:** solo se guarda y se transmite el email y el nombre que el propio cliente informa, y únicamente cuando hace falta dar seguimiento a un caso.

Limitación: el flujo no puede acotar los permisos de una credencial más allá de las operaciones que usa. [Completar solo si al conectar HubSpot o Gmail pudiste ver y limitar los permisos solicitados.]

## 5. Pruebas realizadas

| Caso | Resultado esperado |
|---|---|
| Mayorista con email (contacto nuevo) | Se crea el contacto, queda el borrador, llega el aviso interno y el chat responde. |
| Mismo cliente, segunda consulta | No se duplica el contacto en HubSpot. |
| Mayorista sin email | La rama se corta; el chat responde sin crear contacto, borrador ni aviso. |
| Mensaje de auto-respuesta | El flujo se corta en el primer IF. |

[Agregar acá si querés una captura de una ejecución exitosa.]

## 6. Cómo importar el workflow

1. En n8n, crear un workflow nuevo.
2. Menú de los tres puntos → *Import from file* → seleccionar `checkpoint4_milagros_sguazzini.json`.
3. Reasignar las credenciales de Groq, Airtable, HubSpot y Gmail.
4. Los workers *Worker - Catalogo* y *Worker - Política* son sub-workflows del Checkpoint 2: deben estar importados en la misma instancia.
