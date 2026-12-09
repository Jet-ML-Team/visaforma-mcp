<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Visaforma MCP server" src="assets/banner-light.svg" width="860">
  </picture>
</p>

<p align="center">
  <a href="https://cursor.com/install-mcp?name=visaforma&config=eyJ1cmwiOiJodHRwczovL2FwcC52aXNhZm9ybWEuY29tL2FwaS9tY3AifQ%3D%3D"><img alt="Add to Cursor" src="https://cursor.com/deeplink/mcp-install-dark.svg" height="32"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=visaforma&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.visaforma.com%2Fapi%2Fmcp%22%7D"><img alt="Install in VS Code" src="https://img.shields.io/badge/VS_Code-Install-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" height="32"></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=visaforma&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.visaforma.com%2Fapi%2Fmcp%22%7D"><img alt="Install in VS Code Insiders" src="https://img.shields.io/badge/VS_Code_Insiders-Install-24bfa5?style=for-the-badge&logo=visualstudiocode&logoColor=white" height="32"></a>
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Visaforma&connectorUrl=https%3A%2F%2Fapp.visaforma.com%2Fapi%2Fmcp"><img alt="Add to Claude" src="https://img.shields.io/badge/Claude-Add_connector-D97757?style=for-the-badge&logo=claude&logoColor=white" height="32"></a>
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.visaforma/mcp"><img alt="MCP Registry" src="https://img.shields.io/badge/MCP_Registry-com.visaforma%2Fmcp-395afa?style=flat-square"></a>
  <img alt="MCP spec" src="https://img.shields.io/badge/MCP-2026--07--28-395afa?style=flat-square">
  <img alt="Transport" src="https://img.shields.io/badge/transport-Streamable_HTTP-555?style=flat-square">
  <img alt="Auth" src="https://img.shields.io/badge/auth-OAuth_2.1_%2B_PKCE-2ea44f?style=flat-square">
  <img alt="Tools" src="https://img.shields.io/badge/tools-21-f47a5b?style=flat-square">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/Jet-ML-Team/visaforma-mcp?style=flat-square"></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.ar.md">العربية</a> · <a href="README.fr.md">Français</a> · <b>Español</b></p>


Servidor remoto de [Model Context Protocol](https://modelcontextprotocol.io) de [Visaforma](https://visaforma.com),
el servicio de solicitudes de visado Schengen. Tu asistente de IA rellena el formulario a partir de una foto del
pasaporte y reserva la cita en el centro de visados. Primero consigues la cita, después pagas.

El servidor trabaja en tu propia cuenta de Visaforma. Inicias sesión en el sitio de Visaforma y eliges qué puede hacer
el asistente. Puedes desconectarlo desde tu área personal en cualquier momento.

| | |
|---|---|
| Dirección | `https://app.visaforma.com/api/mcp` |
| Transporte | Streamable HTTP |
| Protocolo | MCP `2026-07-28`; `2025-03-26` – `2025-11-25` mediante `initialize` |
| Autenticación | OAuth 2.1 + PKCE; descubrimiento en `/.well-known/oauth-protected-resource/api/mcp` |
| Registro del cliente | Client ID Metadata Documents, Dynamic Client Registration |
| Nombre en el registro | `com.visaforma/mcp` |

Este repositorio no contiene el código del servidor, solo las instrucciones de conexión y la entrada del
[MCP Registry](https://registry.modelcontextprotocol.io) ([`server.json`](server.json)).

## Conexión

Necesitas una cuenta de Visaforma. Si aún no la tienes, créala en [app.visaforma.com](https://app.visaforma.com). En
la primera llamada a una herramienta, el cliente abre una página de Visaforma donde inicias sesión y autorizas el
acceso.

**Claude (web y escritorio):** Settings → Connectors → *Add custom connector* → pega
`https://app.visaforma.com/api/mcp`.

**Claude Code**

```sh
claude mcp add --transport http visaforma https://app.visaforma.com/api/mcp
```

**ChatGPT:** añade un conector personalizado (modo desarrollador) con la dirección `https://app.visaforma.com/api/mcp`.

**Cursor:** `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "visaforma": { "url": "https://app.visaforma.com/api/mcp" }
  }
}
```

**VS Code:** `.vscode/mcp.json`

```json
{
  "servers": {
    "visaforma": { "type": "http", "url": "https://app.visaforma.com/api/mcp" }
  }
}
```

**Windsurf:** `~/.codeium/windsurf/mcp_config.json`

```json
{
  "mcpServers": {
    "visaforma": { "serverUrl": "https://app.visaforma.com/api/mcp" }
  }
}
```

**Cualquier otro cliente:** un servidor remoto por Streamable HTTP con OAuth. Indica la dirección de arriba y el
cliente descubre el resto.

## Permisos

En la primera conexión concedes los dos permisos habituales. Cuando el cliente necesita por primera vez un permiso
sensible, lo pide en una pantalla de consentimiento aparte.

| Permiso | Qué puede hacer el asistente |
|---|---|
| `mcp:read` | ver el catálogo, tus solicitudes, su estado y su precio |
| `mcp:write` | crear y editar borradores, añadir viajeros, subir documentos, pasar de un paso a otro, eliminar borradores y documentos |
| `mcp:confirm` | ver los datos personales completos, confirmar los campos reconocidos del pasaporte y otros datos, dar al cliente de un agente de visados un enlace para rellenar su pedido |
| `mcp:pay` | iniciar el pago y la búsqueda de cita |

Ni tu contraseña de Visaforma ni los datos de tu tarjeta llegan al asistente. El pago se hace en una página que abres
tú mismo.

## Herramientas

| Herramienta | Permiso | Qué hace |
|---|---|---|
| `visaforma_get_context` | read | Tipo de cuenta (viajero o agente de visados), permisos concedidos, herramientas por permiso |
| `visaforma_get_catalog` | read | Países, tarifas, precios, documentos necesarios |
| `visaforma_list_applications` | read | Tus solicitudes y viajeros guardados; pedidos y cuota de un agente de visados |
| `visaforma_get_application` | read | Una solicitud completa, con el historial de estados de forma opcional |
| `visaforma_get_applicant` | read | El paso actual de un viajero, lo que falta, el cuestionario |
| `visaforma_get_quote` | read | El precio actual |
| `visaforma_get_status` | read | Seguir el reconocimiento de un documento o un pago |
| `visaforma_create_application` | write | Crear un borrador (idempotente por `attempt_id`) |
| `visaforma_update_application` | write | Fechas del viaje, tarifa, código promocional, hotel |
| `visaforma_cancel_draft` | write | Eliminar un borrador (pregunta antes al usuario) |
| `visaforma_add_applicant` | write | Añadir un viajero a un borrador |
| `visaforma_remove_applicant` | write | Quitar un viajero (pregunta antes al usuario) |
| `visaforma_update_applicant` | write | Guardar pasaporte, cita, reservas, seguro, respuestas del cuestionario |
| `visaforma_next_step` | write | Terminar un paso y pasar al siguiente, u obtener la lista de lo que hay que corregir |
| `visaforma_hotel_stay` | write | Añadir o cambiar estancias de hotel |
| `visaforma_delete_hotel_stay` | write | Eliminar una estancia de hotel (pregunta antes al usuario) |
| `visaforma_upload_document` | write | Subir un documento (base64 o una URL https pública); se reconoce automáticamente |
| `visaforma_delete_document` | write | Eliminar un documento subido (pregunta antes al usuario) |
| `visaforma_confirm` | confirm | Confirmar los datos reconocidos o introducidos, o la revisión final, después de que el usuario los compruebe |
| `visaforma_client_link` | confirm | Agentes de visados: emitir o cerrar un enlace para que el cliente rellene su pedido |
| `visaforma_pay` | pay | Obtener el enlace a la página de pago del precio actual |
| `visaforma_search` | pay | Iniciar, reintentar, cancelar o ajustar la búsqueda de cita |

Las confirmaciones, los pagos, la búsqueda y las eliminaciones necesitan el «sí» del usuario. Si tu cliente puede
mostrar formularios, el servidor pregunta él mismo con un formulario de los valores exactos; si no, el asistente pregunta
en la conversación y repite la llamada con `user_confirmed=true`. `get_context.confirmation` (`form` o `chat`) le dice
al asistente cuál aplica. En el caso de la conversación el servidor no la ve, así que concede `mcp:confirm` y `mcp:pay`
solo a un asistente de confianza.

## Funciones del protocolo

El servidor habla MCP 2026-07-28. Los clientes que las admiten obtienen más:

- **Formularios de confirmación** (elicitation): el «sí» llega de un formulario del servidor, no del modelo.
- **Enlace de pago** (elicitation en modo URL): cuando el pago pasa por el área personal, tras el «sí» el cliente ofrece abrir la página de la solicitud en el
  área personal, donde pagas después de iniciar sesión.
- **Tareas** (`io.modelcontextprotocol/tasks`): un escaneo subido se reconoce como una tarea que sigue el cliente, sin
  consultar `get_status`.
- **Suscripciones** (`subscriptions/listen`): cada solicitud es un recurso `visa://applications/<id>`; un cliente
  suscrito se entera cuando avanza (cita encontrada, pago, nuevo estado). Solo tus solicitudes.

## Flujo típico

1. `get_catalog` → `create_application` → `update_application` (fechas, tarifa, hotel).
2. `add_applicant`, y para cada viajero sigue `get_applicant.step` (`next_action` indica la siguiente llamada):
   - **documentos:** `upload_document`, seguimiento con `get_status`, el usuario revisa los campos, `confirm`;
   - **cita, reservas, seguro, cuestionario:** `update_applicant`, después `next_step`.
3. **Revisión:** `confirm` con `target=review_done`.
4. `search` con `action=start`: Visaforma busca una cita. Pagas (`get_quote` → `pay`) cuando la cita ya está
   reservada.

## Para agentes de visados

El mismo servidor atiende a las agencias de visados. Si tu cuenta funciona como agente, `get_context` devuelve
`account.kind: agent`:

- `create_application` crea un pedido de cliente con la tarifa de agentes, dentro de tu cuota;
- `client_link` da al cliente un enlace para rellenar sus propios datos, sin iniciar sesión;
- `search` inicia, reintenta o cancela la búsqueda de cita de un pedido.

Cuentas de agente: [visaforma.com/agents](https://visaforma.com/agents).

## Desconexión

Abre tu área personal → perfil → *Connected apps* y desconecta la aplicación. Sus tokens dejan de funcionar al
instante. Tus solicitudes se mantienen.

## Soporte y seguridad

- Preguntas: [support@visaforma.com](mailto:support@visaforma.com)
- Vulnerabilidades: consulta [SECURITY.es.md](SECURITY.es.md)
