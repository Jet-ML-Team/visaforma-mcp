# Sécurité

[English](SECURITY.md) · [Русский](SECURITY.ru.md) · [العربية](SECURITY.ar.md) · **Français** · [Español](SECURITY.es.md)

## Signaler une vulnérabilité

Signalez-la en privé, n'ouvrez pas d'issue publique :

- GitHub : *Security* → *Report a vulnerability* sur ce dépôt, ou
- un e-mail à [support@visaforma.com](mailto:support@visaforma.com) avec « Security » dans l'objet.

Indiquez l'adresse concernée, les étapes pour reproduire et ce que vous avez observé. Testez uniquement avec votre
propre compte et vos propres données : n'accédez pas aux données d'autres utilisateurs et ne lancez pas de tests de
charge ou de déni de service.

## Périmètre

- `https://app.visaforma.com/api/mcp` : le serveur MCP ;
- `https://app.visaforma.com/api/oauth/*` et `/.well-known/oauth-*` : autorisation, jetons, enregistrement des
  clients et révocation ;
- l'écran de consentement et la section *Connected apps* de l'espace Visaforma.

## Comment le serveur protège votre compte

- Flux OAuth 2.1 authorization code avec PKCE (S256). Chaque jeton est lié à ce serveur (RFC 8707). Un jeton d'accès
  dure 15 minutes. Les jetons de rafraîchissement changent à chaque utilisation, et la réutilisation d'un ancien jeton
  révoque toute la connexion.
- Chaque écran de consentement nomme l'application, indique où elle vous renverra et liste les autorisations demandées.
  Les autorisations sensibles (`mcp:confirm`, `mcp:pay`) ont leur propre écran.
- Les jetons et les codes ne sont stockés que sous forme de hachages.
- Les données de carte ne passent ni par l'assistant ni par le serveur MCP. Le paiement se fait sur la page du
  prestataire de paiement, que vous ouvrez vous-même.
- Vous pouvez déconnecter une application à tout moment dans votre espace (*Connected apps*) ; ses jetons cessent
  immédiatement de fonctionner.
