Priorité : vérifier et annuler toutes les modifications Kubernetes, Helm et CI/CD résiduelles introduites lors de notre précédente tentative d’intégration entre Engineering Companion WIP et ALM MCP pour la propagation du Project ID.

Les changements GitLab ont déjà fait l’objet de reverts, mais nous devons vérifier leur application effective en préprod.

Reprends notre historique et les workspaces concernés pour inventorier exhaustivement nos modifications, notamment :

* HTTPRoute wip-eng-comp-chat-mcp-policy-route.
* Variable MCP_LMC_API_BASE_URL.
* Configuration Kubernetes ALM MCP.
* Releases Helm Engineering Companion WIP, OAuth2 Proxy, Redis et ALM MCP.
* Modifications CI/CD du job pp-helm-deploy-wip.
* Images réellement déployées.

Compare l’état antérieur à notre intervention, les derniers main après revert et l’état actuellement déployé.

L’objectif est de retirer uniquement nos modifications, sans annuler le travail effectué depuis par mes collègues.

Ne réalise aucune modification pour l’instant. Donne-moi les commandes de diagnostic en lecture seule à exécuter dans mon DevEnv.

Pour chaque changement résiduel identifié, prépare une procédure de restauration ciblée, avec les commandes exactes, les impacts, les risques et les vérifications après restauration.

Attends ma validation avant toute mutation.

Aucun rollback global à l’aveugle, aucune suppression de données, aucune modification de Vault, Keycloak, PostgreSQL, SpiceDB ou Temporal.

Ne touche pas au chantier actuel d’intégration LMC.