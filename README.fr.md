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

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.ar.md">العربية</a> · <b>Français</b> · <a href="README.es.md">Español</a></p>


Serveur [Model Context Protocol](https://modelcontextprotocol.io) distant de [Visaforma](https://visaforma.com),
le service de demandes de visa Schengen. Votre assistant IA remplit le formulaire à partir d'une photo du passeport
et réserve le rendez-vous au centre de visas. Vous obtenez d'abord le créneau, puis vous payez.

Le serveur travaille dans votre propre compte Visaforma. Vous vous connectez sur le site de Visaforma et choisissez ce
que l'assistant peut faire. Vous pouvez le déconnecter à tout moment depuis votre espace.

| | |
|---|---|
| Adresse | `https://app.visaforma.com/api/mcp` |
| Transport | Streamable HTTP |
| Protocole | MCP `2026-07-28` ; `2025-03-26` – `2025-11-25` via `initialize` |
| Authentification | OAuth 2.1 + PKCE ; découverte via `/.well-known/oauth-protected-resource/api/mcp` |
| Enregistrement du client | Client ID Metadata Documents, Dynamic Client Registration |
| Nom dans le registre | `com.visaforma/mcp` |

Ce dépôt ne contient pas le code du serveur, seulement les instructions de connexion et l'entrée du
[MCP Registry](https://registry.modelcontextprotocol.io) ([`server.json`](server.json)).

## Connexion

Il vous faut un compte Visaforma. Si vous n'en avez pas encore, créez-le sur
[app.visaforma.com](https://app.visaforma.com). Au premier appel d'un outil, le client ouvre une page Visaforma où
vous vous connectez et autorisez l'accès.

**Claude (web et bureau) :** Settings → Connectors → *Add custom connector* → collez
`https://app.visaforma.com/api/mcp`.

**Claude Code**

```sh
claude mcp add --transport http visaforma https://app.visaforma.com/api/mcp
```

**ChatGPT :** ajoutez un connecteur personnalisé (mode développeur) avec l'adresse `https://app.visaforma.com/api/mcp`.

**Cursor :** `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "visaforma": { "url": "https://app.visaforma.com/api/mcp" }
  }
}
```

**VS Code :** `.vscode/mcp.json`

```json
{
  "servers": {
    "visaforma": { "type": "http", "url": "https://app.visaforma.com/api/mcp" }
  }
}
```

**Windsurf :** `~/.codeium/windsurf/mcp_config.json`

```json
{
  "mcpServers": {
    "visaforma": { "serverUrl": "https://app.visaforma.com/api/mcp" }
  }
}
```

**Tout autre client :** un serveur distant en Streamable HTTP avec OAuth. Indiquez l'adresse ci-dessus, le client
découvre le reste.

## Autorisations

À la première connexion, vous accordez les deux autorisations courantes. Le client demande une autorisation sensible
sur un écran de consentement distinct, la première fois qu'il en a besoin.

| Autorisation | Ce que l'assistant peut faire |
|---|---|
| `mcp:read` | consulter le catalogue, vos demandes, leur statut et leur prix |
| `mcp:write` | créer et modifier des brouillons, ajouter des voyageurs, téléverser des documents, passer d'une étape à l'autre, supprimer des brouillons et des documents |
| `mcp:confirm` | voir les données personnelles en entier, valider les champs du passeport reconnus et les autres données, donner au client d'un agent de visas un lien pour remplir sa commande |
| `mcp:pay` | lancer le paiement et la recherche de rendez-vous |

Ni votre mot de passe Visaforma ni vos données de carte ne parviennent à l'assistant. Le paiement se fait sur une page
que vous ouvrez vous-même.

## Outils

| Outil | Autorisation | Ce qu'il fait |
|---|---|---|
| `visaforma_get_context` | read | Type de compte (voyageur ou agent de visas), autorisations accordées, outils par autorisation |
| `visaforma_get_catalog` | read | Pays, tarifs, prix, documents requis |
| `visaforma_list_applications` | read | Vos demandes et voyageurs enregistrés ; commandes et quota d'un agent de visas |
| `visaforma_get_application` | read | Une demande complète, avec l'historique des statuts en option |
| `visaforma_get_applicant` | read | L'étape en cours d'un voyageur, ce qui manque, le questionnaire |
| `visaforma_get_quote` | read | Le prix actuel |
| `visaforma_get_status` | read | Suivre la reconnaissance d'un document ou un paiement |
| `visaforma_create_application` | write | Créer un brouillon (idempotent par `attempt_id`) |
| `visaforma_update_application` | write | Dates du voyage, tarif, code promo, hôtel |
| `visaforma_cancel_draft` | write | Supprimer un brouillon (demande d'abord à l'utilisateur) |
| `visaforma_add_applicant` | write | Ajouter un voyageur à un brouillon |
| `visaforma_remove_applicant` | write | Retirer un voyageur (demande d'abord à l'utilisateur) |
| `visaforma_update_applicant` | write | Enregistrer passeport, rendez-vous, réservations, assurance, réponses au questionnaire |
| `visaforma_next_step` | write | Terminer une étape et passer à la suivante, ou obtenir la liste de ce qu'il faut corriger |
| `visaforma_hotel_stay` | write | Ajouter ou modifier des séjours à l'hôtel |
| `visaforma_delete_hotel_stay` | write | Supprimer un séjour à l'hôtel (demande d'abord à l'utilisateur) |
| `visaforma_upload_document` | write | Téléverser un document (base64 ou URL https publique) ; il est reconnu automatiquement |
| `visaforma_delete_document` | write | Supprimer un document téléversé (demande d'abord à l'utilisateur) |
| `visaforma_confirm` | confirm | Valider les données reconnues ou saisies, ou la vérification finale, après contrôle par l'utilisateur |
| `visaforma_client_link` | confirm | Agents de visas : émettre ou fermer un lien pour que le client remplisse sa commande |
| `visaforma_pay` | pay | Obtenir le lien de la page de paiement du prix actuel |
| `visaforma_search` | pay | Lancer, relancer, annuler ou ajuster la recherche de rendez-vous |

Les validations, paiements, la recherche et les suppressions demandent le « oui » de l'utilisateur. Si votre client
sait afficher des formulaires, le serveur pose lui-même la question avec un formulaire des valeurs exactes ; sinon
l'assistant demande dans la conversation et relance l'appel avec `user_confirmed=true`. `get_context.confirmation`
(`form` ou `chat`) indique à l'assistant lequel s'applique. Dans le cas de la conversation, le serveur ne la voit pas :
n'accordez `mcp:confirm` et `mcp:pay` qu'à un assistant de confiance.

## Fonctions du protocole

Le serveur parle MCP 2026-07-28. Les clients qui les prennent en charge obtiennent davantage :

- **Formulaires de confirmation** (elicitation) : le « oui » vient d'un formulaire envoyé par le serveur, pas du modèle.
- **Lien de paiement** (elicitation en mode URL) : quand le paiement passe par l'espace client, après le « oui » le client propose d'ouvrir la page de la demande
  dans l'espace client, où vous payez après connexion.
- **Tâches** (`io.modelcontextprotocol/tasks`) : un scan téléversé est reconnu comme une tâche suivie par le client,
  sans interroger `get_status`.
- **Abonnements** (`subscriptions/listen`) : chaque demande est une ressource `visa://applications/<id>` ; un client
  abonné est prévenu quand elle évolue (créneau trouvé, paiement, nouveau statut). Uniquement vos demandes.

## Déroulement type

1. `get_catalog` → `create_application` → `update_application` (dates, tarif, hôtel).
2. `add_applicant`, puis pour chaque voyageur suivez `get_applicant.step` (`next_action` indique l'appel suivant) :
   - **documents :** `upload_document`, suivi avec `get_status`, l'utilisateur vérifie les champs, `confirm` ;
   - **rendez-vous, réservations, assurance, questionnaire :** `update_applicant`, puis `next_step`.
3. **Vérification :** `confirm` avec `target=review_done`.
4. `search` avec `action=start` : Visaforma cherche un créneau. Vous payez (`get_quote` → `pay`) une fois le
   rendez-vous réservé.

## Pour les agents de visas

Le même serveur sert les agences de visas. Si votre compte fonctionne comme agent, `get_context` renvoie
`account.kind: agent` :

- `create_application` crée une commande client au tarif agents, dans la limite de votre quota ;
- `client_link` donne au client un lien pour remplir lui-même ses données, sans connexion ;
- `search` lance, relance ou annule la recherche de créneau d'une commande.

Comptes agents : [visaforma.com/agents](https://visaforma.com/agents).

## Déconnexion

Ouvrez votre espace → profil → *Connected apps* et déconnectez l'application. Ses jetons cessent immédiatement de
fonctionner. Vos demandes restent.

## Support et sécurité

- Questions : [support@visaforma.com](mailto:support@visaforma.com)
- Vulnérabilités : voir [SECURITY.fr.md](SECURITY.fr.md)
