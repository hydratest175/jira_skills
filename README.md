Je partage ta recommandation concernant l’architecture Parent Workflow + Child Workflows.

Avant de prendre une décision définitive, je veux mesurer précisément l’ampleur de cette évolution.

Analyse concrètement notre code actuel et indique-moi :

* Quels composants pourraient être réutilisés sans modification ?
* Quels fichiers, classes, Workflows et Activities devraient être modifiés ou créés ?
* Quels Dispatchers, outboxes et services de chaînage pourraient être supprimés à terme ?
* Est-il réellement nécessaire de conserver trois Workers et trois Task Queues ?
* Une nouvelle migration Alembic serait-elle nécessaire ?
* Quels seraient les impacts sur Repair, les UNKNOWN_OUTCOME, les mappings et les autorisations ?
* Comment conserver les opérations ciblées après le provisioning initial ?
* Quels sont les risques de régression et la charge réelle de cette évolution ?

Propose le chemin de transition le plus simple possible, en réutilisant au maximum notre travail existant.

Sachant que notre intégration n’a pas encore été livrée en préproduction, challenge également la nécessité de maintenir durablement deux modes d’orchestration.

Dis-moi si tu recommandes de réaliser cette évolution maintenant, avant les modèles, prompts et agents, ou de la reporter à la fin du chantier. Argumente ta réponse.

Je veux uniquement une analyse et un plan concret. Aucun développement, aucun test, aucune qualification et aucune modification de code.