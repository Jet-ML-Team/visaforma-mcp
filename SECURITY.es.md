# Seguridad

[English](SECURITY.md) · [Русский](SECURITY.ru.md) · [العربية](SECURITY.ar.md) · [Français](SECURITY.fr.md) · **Español**

## Informar de una vulnerabilidad

Infórmala de forma privada, no abras un issue público:

- GitHub: *Security* → *Report a vulnerability* en este repositorio, o
- un correo a [support@visaforma.com](mailto:support@visaforma.com) con «Security» en el asunto.

Indica la dirección afectada, los pasos para reproducirla y lo que observaste. Prueba solo con tu propia cuenta y tus
propios datos: no accedas a datos de otros usuarios ni hagas pruebas de carga o de denegación de servicio.

## Alcance

- `https://app.visaforma.com/api/mcp`: el servidor MCP;
- `https://app.visaforma.com/api/oauth/*` y `/.well-known/oauth-*`: autorización, tokens, registro de clientes y
  revocación;
- la pantalla de consentimiento y la sección *Connected apps* del área personal de Visaforma.

## Cómo protege el servidor tu cuenta

- Flujo OAuth 2.1 authorization code con PKCE (S256). Cada token está vinculado a este servidor (RFC 8707). Un token
  de acceso dura 15 minutos. Los tokens de actualización cambian en cada uso, y reutilizar uno antiguo revoca toda la
  conexión.
- Cada pantalla de consentimiento nombra la aplicación, muestra adónde te devolverá y enumera los permisos que pide.
  Los permisos sensibles (`mcp:confirm`, `mcp:pay`) tienen su propia pantalla.
- Los tokens y los códigos se guardan solo como hashes.
- Los datos de la tarjeta no pasan ni por el asistente ni por el servidor MCP. El pago se hace en la página del
  proveedor de pagos, que abres tú mismo.
- Puedes desconectar una aplicación en cualquier momento desde tu área personal (*Connected apps*); sus tokens dejan
  de funcionar al instante.
