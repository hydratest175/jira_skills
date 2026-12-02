Je valide globalement le plan Budgets, avec quelques ajustements.

Priorité immédiate : clôturer la qualification intégrée des Identities. Donne-moi les commandes exactes à exécuter depuis mon DevEnv pour rétablir le tunnel Temporal, en reprenant TEMPORAL_TUNNEL_HANDOFF.md. Je réaliserai cette manipulation manuellement.

Concernant les Budgets :

* Réutilise les contrats API fonctionnels du Mock.
* Avance la qualification du contrat fournisseur avant les développements de persistance et d’orchestration, notamment pour le Budget Identity RPM-only.
* Ne reporte pas toutes les validations réelles à BUD-Q.
* Réutilise au maximum nos patterns existants plutôt que de multiplier les abstractions.
* Un Project Manager ne doit pas pouvoir modifier une policy Identity globale sans autorisation spécifique.
* Préserve l’application simultanée des limites projet et Identity comme critère final de qualification runtime.

Conserve le découpage en micro-MR isolées, les tests et la documentation habituelle.

Ne réalise aucune mutation Budget distante avant validation du périmètre de qualification. Ne modifie aucune infrastructure.

Actualise le plan en conséquence et concentre-toi d’abord sur la clôture des Identities.