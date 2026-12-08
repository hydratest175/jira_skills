La branche fix/mcp-bff-policy-route a été poussée correctement sur GitLab.

Cependant, je constate une différence importante entre les pipelines :

* Pipeline main #780539 : 12 jobs, incluant validation, scans de sécurité, SonarQube, build et déploiement.
* Pipeline de notre branche #780630 : seulement 4 jobs : build-workload, pp-helm-deploy, pp-helm-deploy-wip et pp-propagate-workload-image.

Avant tout déploiement :

* Compare précisément le .gitlab-ci.yml initial et celui que nous avons modifié.
* Vérifie les rules, workflow, includes et conditions de déclenchement des pipelines selon la branche et les Merge Requests.
* Détermine si l’absence des 8 jobs est un comportement historique normal ou une régression introduite par nos modifications.
* Vérifie qu’après intégration dans main, tous les contrôles historiques seront toujours exécutés.
* Vérifie que le déploiement préproduction historique reste strictement inchangé et qu’aucun déploiement non souhaité ne peut être déclenché depuis notre branche.
* Confirme que nos modifications CI/CD concernent uniquement le périmètre WIP nécessaire à la nouvelle route BFF.
* Si des contrôles de sécurité sont effectivement réservés à main ou aux Merge Requests, indique comment les exécuter avant le déploiement WIP sans contourner les règles existantes.

Ne modifie rien pour l’instant. Aucun commit, push ou déploiement. Donne-moi un diagnostic précis et un verdict GO/NO-GO.