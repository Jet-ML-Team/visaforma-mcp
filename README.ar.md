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

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <b>العربية</b> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a></p>

<div dir="rtl">


خادم [Model Context Protocol](https://modelcontextprotocol.io) بعيد لخدمة [Visaforma](https://visaforma.com)
لطلبات تأشيرة شنغن. يملأ مساعد الذكاء الاصطناعي الخاص بك نموذج الطلب من صورة جواز السفر ويحجز موعدك في مركز
التأشيرات. تحصل على الموعد أولاً، ثم تدفع.

يعمل الخادم داخل حسابك في Visaforma. تسجّل الدخول على موقع Visaforma وتختار ما يُسمح للمساعد بفعله، ويمكنك فصله
من حسابك في أي وقت.

| | |
|---|---|
| العنوان | `https://app.visaforma.com/api/mcp` |
| النقل | Streamable HTTP |
| البروتوكول | MCP `2026-07-28`؛ و`2025-03-26` – `2025-11-25` عبر `initialize` |
| المصادقة | OAuth 2.1 + PKCE؛ الاكتشاف عبر `/.well-known/oauth-protected-resource/api/mcp` |
| تسجيل العميل | Client ID Metadata Documents، Dynamic Client Registration |
| الاسم في السجل | `com.visaforma/mcp` |

لا يحتوي هذا المستودع على شيفرة الخادم، بل على تعليمات الربط وإدخال
[MCP Registry](https://registry.modelcontextprotocol.io) ([`server.json`](server.json)) فقط.

## الربط

تحتاج إلى حساب في Visaforma. إن لم يكن لديك حساب، أنشئه على [app.visaforma.com](https://app.visaforma.com).
عند أول استدعاء لأداة يفتح العميل صفحة Visaforma، حيث تسجّل الدخول وتوافق على الوصول.

**Claude (الويب وسطح المكتب):** Settings → Connectors → *Add custom connector* → الصق
`https://app.visaforma.com/api/mcp`.

**Claude Code**

</div>

```sh
claude mcp add --transport http visaforma https://app.visaforma.com/api/mcp
```

<div dir="rtl">

**ChatGPT:** أضف موصلاً مخصصاً (وضع المطوّر) بالعنوان `https://app.visaforma.com/api/mcp`.

**Cursor:** الملف `~/.cursor/mcp.json`

</div>

```json
{
  "mcpServers": {
    "visaforma": { "url": "https://app.visaforma.com/api/mcp" }
  }
}
```

<div dir="rtl">

**VS Code:** الملف `.vscode/mcp.json`

</div>

```json
{
  "servers": {
    "visaforma": { "type": "http", "url": "https://app.visaforma.com/api/mcp" }
  }
}
```

<div dir="rtl">

**Windsurf:** الملف `~/.codeium/windsurf/mcp_config.json`

</div>

```json
{
  "mcpServers": {
    "visaforma": { "serverUrl": "https://app.visaforma.com/api/mcp" }
  }
}
```

<div dir="rtl">

**أي عميل آخر:** خادم بعيد عبر Streamable HTTP مع OAuth. وجّه العميل إلى العنوان أعلاه وسيكتشف الباقي بنفسه.

## الصلاحيات

عند الربط الأول تمنح الصلاحيتين اليوميتين. وعندما يحتاج العميل لأول مرة إلى صلاحية حساسة، يطلبها في شاشة موافقة
منفصلة.

| الصلاحية | ما يمكن للمساعد فعله |
|---|---|
| `mcp:read` | عرض الكتالوج وطلباتك وحالتها وسعرها |
| `mcp:write` | إنشاء المسودات وتعديلها، وإضافة المسافرين، ورفع المستندات الممسوحة، والانتقال بين الخطوات، وحذف المسودات والمستندات |
| `mcp:confirm` | رؤية البيانات الشخصية كاملة، وتأكيد صحة حقول جواز السفر المستخرجة وغيرها، وإعطاء عميل وكيل التأشيرات رابطاً لتعبئة طلبه |
| `mcp:pay` | بدء الدفع والبحث عن موعد |

لا تصل كلمة مرور Visaforma ولا بيانات البطاقة إلى المساعد. يتم الدفع على صفحة تفتحها بنفسك.

## الأدوات

| الأداة | الصلاحية | ما تفعله |
|---|---|---|
| `visaforma_get_context` | read | نوع الحساب (مسافر أو وكيل تأشيرات)، والصلاحيات الممنوحة، والأدوات لكل صلاحية |
| `visaforma_get_catalog` | read | الدول والتعريفات والأسعار والمستندات المطلوبة |
| `visaforma_list_applications` | read | طلباتك والمسافرون المحفوظون؛ طلبات وكيل التأشيرات وحصته |
| `visaforma_get_application` | read | طلب واحد كاملاً، مع سجل الحالات اختيارياً |
| `visaforma_get_applicant` | read | الخطوة الحالية للمسافر، وما ينقص، والاستبيان |
| `visaforma_get_quote` | read | السعر الحالي |
| `visaforma_get_status` | read | متابعة التعرّف على مستند أو حالة دفعة |
| `visaforma_create_application` | write | إنشاء مسودة (متكررة بأمان حسب `attempt_id`) |
| `visaforma_update_application` | write | تواريخ الرحلة، والتعريفة، ورمز الخصم، والفندق |
| `visaforma_cancel_draft` | write | حذف مسودة (يسأل المستخدم أولاً) |
| `visaforma_add_applicant` | write | إضافة مسافر إلى مسودة |
| `visaforma_remove_applicant` | write | إزالة مسافر (يسأل المستخدم أولاً) |
| `visaforma_update_applicant` | write | حفظ بيانات الجواز والموعد والحجوزات والتأمين وإجابات الاستبيان |
| `visaforma_next_step` | write | إنهاء خطوة والانتقال إلى التالية، أو الحصول على قائمة بما يجب تصحيحه |
| `visaforma_hotel_stay` | write | إضافة الإقامات الفندقية أو تعديلها |
| `visaforma_delete_hotel_stay` | write | حذف إقامة فندقية (يسأل المستخدم أولاً) |
| `visaforma_upload_document` | write | رفع مستند ممسوح (base64 أو رابط https عام)؛ يُستخرج محتواه تلقائياً |
| `visaforma_delete_document` | write | حذف مستند مرفوع (يسأل المستخدم أولاً) |
| `visaforma_confirm` | confirm | تأكيد البيانات المستخرجة أو المُدخلة، أو المراجعة النهائية، بعد أن يتحقق منها المستخدم |
| `visaforma_client_link` | confirm | لوكلاء التأشيرات: إصدار رابط أو إغلاقه ليملأ العميل طلبه بنفسه |
| `visaforma_pay` | pay | الحصول على رابط صفحة الدفع للسعر الحالي |
| `visaforma_search` | pay | بدء البحث عن موعد أو إعادته أو إلغاؤه أو ضبطه |

تتطلب عمليات التأكيد والدفع والبحث والحذف موافقة المستخدم («نعم»). إذا كان عميلك يعرض النماذج، يسأل الخادم المستخدم
بنفسه عبر نموذج بالقيم المحددة؛ وإلا يسأل المساعد في المحادثة ثم يكرر الاستدعاء مع `user_confirmed=true`. يعرف المساعد
أيّهما ينطبق من `get_context.confirmation` (`form` أو `chat`). في حالة المحادثة لا يرى الخادم المحادثة، لذلك امنح
`mcp:confirm` و`mcp:pay` فقط لمساعد تثق به.

## ميزات البروتوكول

يعمل الخادم وفق MCP 2026-07-28. تحصل العملاء التي تدعم هذه الميزات على المزيد:

- **نماذج التأكيد** (elicitation): تأتي «نعم» من نموذج يرسله الخادم، لا من النموذج اللغوي.
- **رابط الدفع** (elicitation بوضع URL): عندما يتم الدفع عبر الحساب، بعد «نعم» يعرض العميل فتح صفحة الطلب في الحساب، حيث تدفع بعد تسجيل الدخول.
- **المهام** (`io.modelcontextprotocol/tasks`): يُتعرَّف على المستند المرفوع كمهمة يتابعها العميل، دون استطلاع
  `get_status`.
- **الاشتراكات** (`subscriptions/listen`): كل طلب مورد `visa://applications/<id>`؛ يعلم العميل المشترك عندما يتغير
  (إيجاد موعد، دفع، حالة جديدة). طلباتك فقط.

## السيناريو المعتاد

1. `get_catalog` ← `create_application` ← `update_application` (التواريخ، التعريفة، الفندق).
2. `add_applicant`، ثم لكل مسافر اتبع `get_applicant.step` (يسمّي `next_action` الاستدعاء التالي):
   - **المستندات:** `upload_document`، ثم متابعة `get_status`، يتحقق المستخدم من الحقول، ثم `confirm`؛
   - **الموعد، الحجوزات، التأمين، الاستبيان:** `update_applicant`، ثم `next_step`.
3. **المراجعة:** `confirm` مع `target=review_done`.
4. `search` مع `action=start`: تبحث Visaforma عن موعد. تدفع (`get_quote` ← `pay`) بعد حجز الموعد.

## لوكلاء التأشيرات

يخدم الخادم نفسه وكالات التأشيرات أيضاً. إذا كان حسابك يعمل كوكيل، فسيُرجع `get_context` القيمة
`account.kind: agent`:

- `create_application` ينشئ طلب عميل بتعريفة الوكلاء ضمن حصتك؛
- `client_link` يعطي العميل رابطاً ليملأ بياناته بنفسه دون تسجيل دخول؛
- `search` يبدأ البحث عن موعد لطلب ما أو يعيده أو يلغيه.

حسابات الوكلاء: [visaforma.com/agents](https://visaforma.com/agents).

## الفصل

افتح حسابك ← الملف الشخصي ← «التطبيقات المتصلة» وافصل التطبيق. تتوقف رموزه عن العمل فوراً، وتبقى طلباتك كما هي.

## الدعم والأمان

- الأسئلة: [support@visaforma.com](mailto:support@visaforma.com)
- الثغرات الأمنية: راجع [SECURITY.ar.md](SECURITY.ar.md)

</div>
