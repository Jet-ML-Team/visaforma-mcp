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

<p align="center"><a href="README.md">English</a> · <b>Русский</b> · <a href="README.ar.md">العربية</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a></p>


Удалённый сервер [Model Context Protocol](https://modelcontextprotocol.io) для
[Visaforma](https://visaforma.com) — оформления шенгенских виз. ИИ-помощник заполняет анкету по фото паспорта и
записывает вас в визовый центр. Сначала запись, потом оплата.

Сервер работает в вашем собственном аккаунте Visaforma. Вы входите на сайте Visaforma и выбираете, что разрешить
помощнику. Отключить его можно в кабинете в любой момент.

| | |
|---|---|
| Адрес | `https://app.visaforma.com/api/mcp` |
| Транспорт | Streamable HTTP |
| Протокол | MCP `2026-07-28`; `2025-03-26` – `2025-11-25` через `initialize` |
| Авторизация | OAuth 2.1 + PKCE; discovery — `/.well-known/oauth-protected-resource/api/mcp` |
| Регистрация клиента | Client ID Metadata Documents, Dynamic Client Registration |
| Имя в реестре | `com.visaforma/mcp` |

В этом репозитории нет кода сервера — только инструкции по подключению и запись для
[MCP Registry](https://registry.modelcontextprotocol.io) ([`server.json`](server.json)).

## Подключение

Нужен аккаунт Visaforma. Если его ещё нет, создайте на [app.visaforma.com](https://app.visaforma.com). При первом
вызове инструмента клиент откроет страницу Visaforma: там вы входите и подтверждаете доступ.

**Claude (веб и десктоп):** Settings → Connectors → *Add custom connector* → вставьте
`https://app.visaforma.com/api/mcp`.

**Claude Code**

```sh
claude mcp add --transport http visaforma https://app.visaforma.com/api/mcp
```

**ChatGPT:** добавьте свой коннектор (режим разработчика) с адресом `https://app.visaforma.com/api/mcp`.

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

**Любой другой клиент:** удалённый сервер по Streamable HTTP с OAuth. Укажите адрес выше, остальное клиент найдёт
сам.

## Права

При первом подключении вы даёте повседневную пару прав. Чувствительное право клиент запросит отдельным экраном
согласия, когда оно понадобится впервые.

| Право | Что может помощник |
|---|---|
| `mcp:read` | смотреть каталог, ваши заявки, их статус и цену |
| `mcp:write` | создавать и править черновики, добавлять путешественников, загружать сканы, переходить между шагами, удалять черновики и документы |
| `mcp:confirm` | видеть персональные данные полностью, подтверждать распознанные поля паспорта и другие данные, выдавать клиенту визового агента ссылку на заполнение заказа |
| `mcp:pay` | запускать оплату и поиск записи |

Ни пароль от Visaforma, ни данные карты к помощнику не попадают. Оплата идёт на странице, которую вы открываете
сами.

## Инструменты

| Инструмент | Право | Что делает |
|---|---|---|
| `visaforma_get_context` | read | Тип аккаунта (путешественник или визовый агент), выданные права, инструменты по правам |
| `visaforma_get_catalog` | read | Страны, тарифы, цены, нужные документы |
| `visaforma_list_applications` | read | Ваши заявки и сохранённые путешественники; заказы и квота визового агента |
| `visaforma_get_application` | read | Одна заявка целиком, по желанию с историей статусов |
| `visaforma_get_applicant` | read | Текущий шаг путешественника, чего не хватает, анкета |
| `visaforma_get_quote` | read | Цена на сейчас |
| `visaforma_get_status` | read | Статус распознавания документа или оплаты |
| `visaforma_create_application` | write | Создать черновик (идемпотентно по `attempt_id`) |
| `visaforma_update_application` | write | Даты поездки, тариф, промокод, отель |
| `visaforma_cancel_draft` | write | Удалить черновик (сначала спрашивает пользователя) |
| `visaforma_add_applicant` | write | Добавить путешественника в черновик |
| `visaforma_remove_applicant` | write | Убрать путешественника (сначала спрашивает пользователя) |
| `visaforma_update_applicant` | write | Сохранить паспорт, запись, брони, страховку, ответы анкеты |
| `visaforma_next_step` | write | Завершить шаг и перейти дальше или получить список, что исправить |
| `visaforma_hotel_stay` | write | Добавить или изменить проживание |
| `visaforma_delete_hotel_stay` | write | Удалить проживание (сначала спрашивает пользователя) |
| `visaforma_upload_document` | write | Загрузить скан (base64 или публичная https-ссылка); он распознаётся автоматически |
| `visaforma_delete_document` | write | Удалить загруженный документ (сначала спрашивает пользователя) |
| `visaforma_confirm` | confirm | Подтвердить распознанные или введённые данные либо финальную проверку — после того как пользователь их проверил |
| `visaforma_client_link` | confirm | Визовым агентам: выдать или закрыть ссылку, по которой клиент сам заполняет заказ |
| `visaforma_pay` | pay | Получить ссылку на страницу оплаты текущей цены |
| `visaforma_search` | pay | Запустить, повторить, отменить или настроить поиск записи |

Подтверждения, оплата, поиск и удаления требуют «да» пользователя. Если клиент умеет показывать формы, сервер
сам спрашивает пользователя формой с точными значениями; иначе помощник спрашивает в чате и повторяет вызов с
`user_confirmed=true`. Какой из вариантов действует, помощник узнаёт из `get_context.confirmation` (`form` или `chat`).
В варианте с чатом сервер разговора не видит, поэтому `mcp:confirm` и `mcp:pay` давайте только помощнику, которому
доверяете.

## Возможности протокола

Сервер работает по MCP 2026-07-28. Клиенты, которые это поддерживают, получают больше:

- **Формы подтверждения** (elicitation): «да» приходит из формы сервера, а не от модели.
- **Ссылка на оплату** (elicitation в режиме URL): когда оплата идёт через кабинет, после «да» клиент предлагает открыть страницу заявки в кабинете,
  где вы платите после входа.
- **Задачи** (`io.modelcontextprotocol/tasks`): загруженный скан распознаётся как задача, за которой следит клиент,
  без опроса `get_status`.
- **Подписки** (`subscriptions/listen`): каждая заявка — ресурс `visa://applications/<id>`; подписанный клиент узнаёт,
  когда в ней что-то происходит (найден слот, оплата, новый статус). Только ваши заявки.

## Типичный сценарий

1. `get_catalog` → `create_application` → `update_application` (даты, тариф, отель).
2. `add_applicant`, затем для каждого путешественника — по `get_applicant.step` (`next_action` называет следующий вызов):
   - **документы:** `upload_document`, опрос `get_status`, пользователь проверяет поля, `confirm`;
   - **запись, брони, страховка, анкета:** `update_applicant`, затем `next_step`.
3. **Проверка:** `confirm` с `target=review_done`.
4. `search` с `action=start`: Visaforma ищет слот. Оплата (`get_quote` → `pay`) — когда запись уже есть.

## Визовым агентам

Тот же сервер работает и для визовых агентств. Если ваш аккаунт работает как агент, `get_context` вернёт
`account.kind: agent`:

- `create_application` создаёт заказ клиента по тарифу для агентов, в пределах вашей квоты;
- `client_link` даёт клиенту ссылку, чтобы он сам заполнил свои данные, без входа в аккаунт;
- `search` запускает, повторяет или отменяет поиск слота по заказу.

Аккаунт агента: [visaforma.com/agents](https://visaforma.com/agents).

## Отключение

Кабинет → профиль → «Подключённые приложения» → отключить приложение. Его токены сразу перестают действовать.
Заявки остаются.

## Поддержка и безопасность

- Вопросы: [support@visaforma.com](mailto:support@visaforma.com)
- Уязвимости: см. [SECURITY.ru.md](SECURITY.ru.md)
