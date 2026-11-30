# Security

**English** · [Русский](SECURITY.ru.md) · [العربية](SECURITY.ar.md) · [Français](SECURITY.fr.md) · [Español](SECURITY.es.md)

## Reporting a vulnerability

Please report privately and do not open a public issue:

- GitHub: *Security* → *Report a vulnerability* on this repository, or
- email [support@visaforma.com](mailto:support@visaforma.com) with "Security" in the subject.

Include the affected endpoint, steps to reproduce and the impact you observed. Test only with your own account and
data: do not access other users' data, and do not run load or denial-of-service tests.

## Scope

- `https://app.visaforma.com/api/mcp`: the MCP endpoint
- `https://app.visaforma.com/api/oauth/*` and `/.well-known/oauth-*`: authorization, token, registration and
  revocation
- the consent page and *Connected apps* in the Visaforma cabinet

## How the server protects your account

- OAuth 2.1 authorization code flow with PKCE (S256). Every token is bound to this resource (RFC 8707). Access tokens
  last 15 minutes. Refresh tokens rotate, and replaying an old one revokes the whole connection.
- Each consent screen names the app, shows where it will return you, and lists the permissions it asks for.
  Sensitive scopes (`mcp:confirm`, `mcp:pay`) get their own consent screen.
- Tokens and codes are stored as hashes only.
- Card details never pass through the assistant or the MCP server. Payment runs on the payment provider's page,
  which you open yourself.
- You can disconnect an app at any time in the cabinet (*Connected apps*); its tokens stop working immediately.
