Je valide l’orientation Parent Workflow + Child Workflows, à réaliser maintenant avant Models, Prompts et Agents.

Je valide également :

* Un Parent Workflow fini par commande/génération.
* La réutilisation maximale des trois Workflows, Activities, Workers et Task Queues existants.
* Un seul Dispatcher de démarrage et une seule outbox dispatchable à terme.
* La suppression du chaînage externe.
* Aucun double mode d’orchestration durable.
* La conservation des garanties métier, mappings, fences, autorisations, réservations, UNKNOWN_OUTCOME et mécanismes de récupération.
* Une migration additive si nécessaire. L’audit et la consolidation Alembic restent reportés à la fin du chantier.

Je souhaite regrouper le développement en trois blocs cohérents :

ORCH-1 : contrats, persistance parent, migration, lignée parent/enfants, Parent Workflow et Activities de préparation.

ORCH-2 : intégration runtime, Dispatcher unique, suppression des chaînages externes et des Dispatchers enfants, récupération et commandes ciblées.

ORCH-3 : read models, API, frontend, statut global et adaptation du Repair existant.

Puis ORCH-Q pour la qualification intégrée finale, sur autorisation distincte.

Challenge ce découpage si nécessaire, mais évite de multiplier inutilement les étapes et les composants.

Préserve les anciens workspaces et leurs preuves. Vérifie l’absence d’exécutions historiques actives avant toute bascule. Aucun reset destructif.

Pars du dernier workspace cumulatif incluant la correction HTTPX du Worker Budget.

Commence uniquement ORCH-1 dans un nouveau workspace isolé.

Privilégie la simplicité et la réutilisation. Ne réimplémente pas les mécanismes que Temporal fournit nativement. Aucun I/O direct dans le Parent Workflow. Préserve les contrôles métier PostgreSQL et les protections contre les mutations incertaines.

Effectue les tests ciblés nécessaires à cette étape, sans relancer systématiquement toutes les campagnes historiques. La qualification intégrée sera réalisée une seule fois après l’ensemble de la refactorisation.

Aucun provisioning réel, déploiement, changement d’infrastructure ou opération Git. Ne modifie pas le lancement habituel du LMC.

Documente les modifications et actualise la mémoire projet, puis présente-moi le résultat.