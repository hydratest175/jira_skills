Chantier indépendant du provisioning LMC : diagnostic de la régression Jira dans Engineering Companion WIP. GitLab fonctionne, Jira échoue depuis nos modifications relatives à la propagation du LMC Project ID. Des reverts Git et restaurations Kubernetes ont été effectués, mais leur exhaustivité reste à démontrer.

Logs ALM MCP confirmés du 14 décembre :

* Résolution Vault : connectorCount=3, connectorType=jira.
* Tool : jira_list_projects.
* Requête GET vers l’instance Jira DSS, endpoint /rest/api/2/project.
* HTTP 401, HTTPStatusError, AUTHENTICATION_FAILED, retryable=false à 17:36:52 UTC.
* Deuxième tentative à 17:44:53 UTC : HTTPStatusError, FORBIDDEN, statut HTTP exact et instance à confirmer.
* Redémarrage du processus MCP à 21:08 UTC.

Historiquement, Jira nécessitait des ouvertures de flux réseau spécifiques contrairement à GitLab. J’avais également observé une erreur « HTTP route error », dont le libellé exact reste à confirmer.

Exploite la project-memory, les anciens workspaces et les audits précédents.

Investigations :

1. Analyse précisément le parcours jira_list_projects : résolution Vault, sélection des trois connecteurs, ordre d’exécution, agrégation, gestion des erreurs et construction du header Authorization fournisseur.
2. Compare les clients Jira et GitLab : proxy, transport HTTP, DNS, TLS, NO_PROXY, authentification et particularités réseau historiques.
3. Vérifie les diffs ciblés avant nos modifications et après les reverts pour identifier d’éventuels résidus affectant ce parcours. Ne considère pas la présence d’un commit de revert comme une preuve suffisante.
4. Évalue le lien potentiel avec notre ancienne HTTPRoute, le HealthCheckPolicy conservé et les modifications Helm/CI/CD.
5. Propose un protocole de tests read-only permettant d’isoler chaque connecteur Jira et de distinguer un problème de PAT, de sélection du connecteur, de proxy ou de routage.

Distingue le code local, origin/main et la version effectivement déployée. Donne les références des fichiers, fonctions et commits concernés. Pour les vérifications runtime, fournis-moi les commandes exactes à exécuter depuis mon DevEnv.

Ne recommence pas les audits généraux déjà réalisés. Distingue les faits, les hypothèses et les preuves manquantes.

Interdiction absolue de modifier quoi que ce soit : code, fichiers, Kubernetes, Docker, Orq, Vault, LMC ou infrastructure. Aucun commit, push, restart, rollback, redéploiement ou suppression. Aucun secret exposé. Préserver tous les développements des collègues.

Ne corrige rien avant ma validation explicite.