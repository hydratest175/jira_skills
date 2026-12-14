Je valide le principe de supprimer uniquement notre HTTPRoute wip-eng-comp-chat-mcp-policy-route et de conserver le HealthCheckPolicy.

Avant toute suppression, prépare :

* Une dernière vérification de l’état actuel et du contexte Kubernetes.
* Une sauvegarde locale du manifeste exact de notre HTTPRoute, réapplicable en cas de problème.
* La commande de suppression strictement ciblée.
* Les commandes de vérification post-suppression, notamment le routage normal, la santé des workloads et la réconciliation du Gateway.
* La procédure de restauration d’urgence.

Je veux exécuter moi-même les commandes.

Ne modifie absolument rien d’autre : aucun HealthCheckPolicy, Helm, Deployment, Service, OAuth2, Redis, GitLab ou autre composant.

Attends ma validation avant toute mutation.