<div dir="rtl">

# خادم MCP من Visaforma

[English](README.md) · [Русский](README.ru.md) · **العربية** · [Français](README.fr.md) · [Español](README.es.md)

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
| `visaforma_hotel_stay` | write | إضافة الإقامات الفندقية أو تعديلها أو حذفها |
| `visaforma_upload_document` | write | رفع مستند ممسوح (base64 أو رابط https عام)؛ يُستخرج محتواه تلقائياً |
| `visaforma_delete_document` | write | حذف مستند مرفوع (يسأل المستخدم أولاً) |
| `visaforma_confirm` | confirm | تأكيد البيانات المستخرجة أو المُدخلة، أو المراجعة النهائية، بعد أن يتحقق منها المستخدم |
| `visaforma_client_link` | confirm | لوكلاء التأشيرات: إصدار رابط أو إغلاقه ليملأ العميل طلبه بنفسه |
| `visaforma_pay` | pay | الحصول على رابط صفحة الدفع للسعر الحالي |
| `visaforma_search` | pay | بدء البحث عن موعد أو إعادته أو إلغاؤه أو ضبطه |

تتطلب عمليات التأكيد والدفع والبحث والحذف `user_confirmed=true`. يُلزم الخادم المساعدَ بتعيينها فقط بعد أن يقول
المستخدم «نعم» للقيم المحددة في المحادثة. لا يرى الخادم المحادثة، لذلك امنح `mcp:confirm` و`mcp:pay` فقط
لمساعد تثق به.

## السيناريو المعتاد

1. `get_catalog` ← `create_application` ← `update_application` (التواريخ، التعريفة، الفندق).
2. `add_applicant`، ثم لكل مسافر اتبع `get_applicant.step`:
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
