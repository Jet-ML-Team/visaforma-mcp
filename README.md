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

<p align="center"><b>English</b> · <a href="README.ru.md">Русский</a> · <a href="README.ar.md">العربية</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a></p>


Remote [Model Context Protocol](https://modelcontextprotocol.io) server for
[Visaforma](https://visaforma.com): Schengen visa applications. Your AI assistant fills in the application from a photo of the passport and books
the visa centre appointment. You get the slot first and pay after.

The server works on your own Visaforma account. You sign in on the Visaforma site and choose what the
assistant may do. You can disconnect it in the cabinet at any time.

| | |
|---|---|
| Endpoint | `https://app.visaforma.com/api/mcp` |
| Transport | Streamable HTTP |
| Protocol | MCP `2026-07-28`; `2025-03-26` – `2025-11-25` via `initialize` |
| Auth | OAuth 2.1 + PKCE; discovery via `/.well-known/oauth-protected-resource/api/mcp` |
| Client registration | Client ID Metadata Documents, Dynamic Client Registration |
| Registry name | `com.visaforma/mcp` |

This repository holds no server code, only connection instructions and the
[MCP Registry](https://registry.modelcontextprotocol.io) entry ([`server.json`](server.json)).

## Connect

You need a Visaforma account. Create one at [app.visaforma.com](https://app.visaforma.com) if you don't have
one yet. On the first tool call the client opens a Visaforma page, where you sign in and approve access.

**Claude (web and desktop):** Settings → Connectors → *Add custom connector* → paste
`https://app.visaforma.com/api/mcp`.

**Claude Code**

```sh
claude mcp add --transport http visaforma https://app.visaforma.com/api/mcp
```

**ChatGPT:** add a custom connector (developer mode) with the URL `https://app.visaforma.com/api/mcp`.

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

**Any other client:** a remote server over Streamable HTTP with OAuth. Point it at the endpoint above and it
discovers the rest.

## Permissions

At the first connection you grant the everyday pair of scopes. The client asks again, on a separate consent
screen, the first time it needs a sensitive one.

| Scope | Lets the assistant |
|---|---|
| `mcp:read` | read the catalog, your applications, their status and price |
| `mcp:write` | create and edit drafts, add travellers, upload scans, move between steps, delete drafts and documents |
| `mcp:confirm` | see personal data in full, approve recognized passport and other fields as correct, give a visa agent's client a link to fill in their order |
| `mcp:pay` | start the payment and the appointment search |

Your Visaforma password never reaches the assistant, and neither do card details. Payment happens on a page that you
open yourself.

## Tools

| Tool | Scope | What it does |
|---|---|---|
| `visaforma_get_context` | read | Account type (traveller or visa agent), granted scopes, tools per scope |
| `visaforma_get_catalog` | read | Countries, tariffs, prices, required documents |
| `visaforma_list_applications` | read | Your applications and saved travellers; a visa agent's orders and quota |
| `visaforma_get_application` | read | One application in full, optionally with its status history |
| `visaforma_get_applicant` | read | One traveller's current step, what is missing, the questionnaire |
| `visaforma_get_quote` | read | The price right now |
| `visaforma_get_status` | read | Poll a document's recognition or a payment |
| `visaforma_create_application` | write | Create a draft (idempotent by `attempt_id`) |
| `visaforma_update_application` | write | Trip dates, tariff, promo code, hotel |
| `visaforma_cancel_draft` | write | Delete a draft (asks the user first) |
| `visaforma_add_applicant` | write | Add a traveller to a draft |
| `visaforma_remove_applicant` | write | Remove a traveller (asks the user first) |
| `visaforma_update_applicant` | write | Save passport, appointment, bookings, insurance, questionnaire answers |
| `visaforma_next_step` | write | Finish a step and move on, or get the list of what to fix |
| `visaforma_hotel_stay` | write | Add or change hotel stays |
| `visaforma_delete_hotel_stay` | write | Delete a hotel stay (asks the user first) |
| `visaforma_upload_document` | write | Upload a scan (base64 or a public https URL); it is recognized automatically |
| `visaforma_delete_document` | write | Delete an uploaded document (asks the user first) |
| `visaforma_confirm` | confirm | Approve recognized or entered data, or the final review, after the user checked it |
| `visaforma_client_link` | confirm | Visa agents: issue or close a link for the client to fill in their order |
| `visaforma_pay` | pay | Get the payment page link for the current quote |
| `visaforma_search` | pay | Start, retry, cancel or adjust the appointment search |

Confirmations, payments, the search and deletions need the user's «yes». If your client can show forms, the server
asks the user itself with a form of the exact values; otherwise the assistant asks in the chat and repeats the call with
`user_confirmed=true`. `get_context.confirmation` (`form` or `chat`) tells the assistant which. In the chat case the
server cannot see the conversation, so grant `mcp:confirm` and `mcp:pay` only to an assistant you trust.

## Protocol features

The server speaks MCP 2026-07-28. Clients that support these get more:

- **Confirmation forms** (elicitation): the «yes» comes from a form the server sends, not from the model.
- **Payment link** (URL-mode elicitation): when the payment goes through the cabinet, after the «yes» the client offers to open the application's page in the
  cabinet, where you pay after signing in.
- **Tasks** (`io.modelcontextprotocol/tasks`): an uploaded scan is recognized as a task the client follows, with no
  polling of `get_status`.
- **Subscriptions** (`subscriptions/listen`): each application is a resource `visa://applications/<id>`; a client that
  listens hears when it moves (a slot found, a payment, a new status). Only your own applications.

## Typical flow

1. `get_catalog` → `create_application` → `update_application` (dates, tariff, hotel).
2. `add_applicant`, then for each traveller follow `get_applicant.step` (`next_action` names the next call):
   - **documents:** `upload_document`, poll `get_status`, the user checks the fields, `confirm`;
   - **appointment, bookings, insurance, questionnaire:** `update_applicant`, then `next_step`.
3. **Review:** `confirm` with `target=review_done`.
4. `search` with `action=start`: Visaforma looks for a slot. You pay (`get_quote` → `pay`) once the
   appointment is booked.

## For visa agents

The same server serves visa agencies. If your account works as an agent, `get_context` reports
`account.kind: agent`:

- `create_application` creates a client order on the agents' tariff, within your quota;
- `client_link` gives the client a link to fill in their own data, no sign-in needed;
- `search` starts, retries or cancels the slot search for an order.

Agent accounts: [visaforma.com/agents](https://visaforma.com/agents).

## Disconnect

Go to the cabinet → your profile → *Connected apps* and disconnect the app. Its tokens stop working at once. Your
applications stay.

## Support and security

- Questions: [support@visaforma.com](mailto:support@visaforma.com)
- Vulnerabilities: see [SECURITY.md](SECURITY.md)

