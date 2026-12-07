Je valide la cartographie et le principe de réutilisation du LMC préproduction historique, sans déployer notre nouvelle intégration LMC.

J’ai exécuté depuis mon DevEnv :

* kubectl config current-context
* kubectl get httproute -A
* kubectl get deployment -A

Informations confirmées sur le cluster préproduction

Nouvel Engineering Companion utilisant Orq :

* Namespace : wip-eng-comp-chat
* HTTPRoute : wip-eng-comp-chat-route
* Deployment : wip-eng-comp-chat
* Deployment OAuth2 : wip-eng-comp-chat-oauth2-proxy
* Deployment Worker : wip-eng-comp-chat-temporal-worker
* Host : agent.lea.pp.cloud.thales
* URL navigateur : /eng-comp-chat

Ancien Engineering Companion :

* Namespace UI : eng-comp-chat
* Deployment UI : eng-comp-chat
* HTTPRoute : eng-comp-chat-route
* Namespace backend : eng-companion
* Deployment backend : eng-companion

MCP :

* Namespace : lea-alm-mcp
* Deployment : lea-alm-mcp

LMC historique :

* Namespace : lmc
* Deployment : lmc
* HTTPRoute : lmc-route

Ces déploiements sont présents et leurs replicas applicatifs principaux sont disponibles.

1. Identifier précisément le repository Engineering Companion déployé

Nous savons maintenant que le nouvel Engineering Companion correspond au namespace wip-eng-comp-chat.

Identifie le repository source exact en comparant les configurations CI/CD, les noms d’images et les manifests disponibles dans les différents repositories locaux.

Si tu as besoin d’informations Kubernetes supplémentaires, donne-moi les commandes exactes à exécuter depuis mon DevEnv. Je te copierai directement les résultats.

Limite les commandes aux composants concernés et évite toute exposition de secrets.

2. Modification ciblée du BFF

Une fois le repository réellement déployé identifié, tu es autorisé à implémenter localement les modifications strictement nécessaires :

* Route MCP sécurisée permettant de récupérer les backends et périmètres autorisés d’un projet.
* Propagation de l’identité utilisateur et du LMC Project ID vers Orq.
* Réutilisation des API et mécanismes d’échange de token du LMC préproduction historique.
* Compatibilité avec le nouveau MCP.

Réutilise les modifications déjà implémentées et testées dans lcc-agents-integrated-foundation/engineering-companion-ui.

Ne porte pas l’ensemble de notre intégration Models/Agents dans ce repository.

Conserve une copie locale de référence avant modification.

3. Configuration MCP

La valeur candidate de MCP_LMC_API_BASE_URL est :

https://agent.lea.pp.cloud.thales/eng-comp-chat/api/mcp

Vérifie le contrat exact de la route, son accessibilité depuis le MCP et le mécanisme permettant d’injecter cette variable dans le déploiement.

Identifie la modification minimale nécessaire si cette variable n’est pas encore présente. Soumets-la à mon arbitrage avant de toucher aux configurations de déploiement.

Le header suivant est déjà ajouté manuellement dans Orq Studio :

X-LMC-Project-ID: {{lmc_project_id}}

Il reste à qualifier l’héritage effectif de access_token et lmc_project_id via call_sub_agent.

4. Tests et déploiement

Effectue le maximum de tests locaux ciblés sur Engineering Companion et la compatibilité avec le LMC historique.

Préserve impérativement les configurations existantes de déploiement : ports, services, images, Dockerfile, pipeline, manifests, URLs et commandes de lancement.

Prépare la procédure de rollback pour Engineering Companion, le MCP et la configuration Orq.

L’ordre envisagé est :

1. Identifier et modifier le bon repository Engineering Companion.
2. Qualifier localement les modifications.
3. Déployer la modification ciblée d’Engineering Companion.
4. Qualifier sa route BFF contre le LMC historique.
5. Configurer MCP_LMC_API_BASE_URL.
6. Déployer le MCP.
7. Réaliser MCP-Q avec GitLab et un projet de test préproduction dédié.

L’isolation fine Jira reste reportée. Conserve les protections existantes.

Une interruption temporaire pendant notre fenêtre de test nocturne est acceptable, sous réserve d’un rollback fiable.

5. Règles de travail

Avance de manière autonome sur toutes les recherches, modifications applicatives et qualifications locales accessibles.

Ne me sollicite que pour les commandes DevEnv indispensables, les véritables arbitrages ou les autorisations distantes.

Je réaliserai personnellement toutes les opérations Git, les push et les déploiements.

Aucune modification Kubernetes ou infrastructure de ta propre initiative. Aucun déploiement de notre nouveau LMC.

Ne relance pas les 280 tests MCP déjà réussis, sauf si une nouvelle modification le justifie.

Actualise la documentation et la mémoire projet.

L’objectif est désormais d’avancer concrètement vers MCP-Q, et non de recommencer une nouvelle phase d’analyse générale.