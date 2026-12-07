Informations importantes qui nécessitent de compléter tes recherches avant de conclure à l’absence de la route BFF en préproduction.

1. Repositories Engineering Companion

Il existe actuellement deux versions d’Engineering Companion déployées en préproduction :

* L’ancienne version, dont l’URL ne contient pas le sous-domaine agent, avec des repositories frontend et backend distincts.
* La nouvelle version utilisant Orq, accessible via le sous-domaine agent.

Le repository UI de cette nouvelle version se trouve directement à la racine de /workspace/LEA_Workspace, probablement sous un nom proche de engineering-companion-ui.

Je ne suis pas certain que tu aies inspecté le bon repository. Recherche dans l’ensemble du workspace les repositories Engineering Companion pertinents, y compris les éventuels backends séparés.

Identifie précisément :

* Quel repository correspond à chaque version.
* Quel code est responsable du frontend, du backend et du BFF de chaque version.
* Si le backend de la nouvelle version est intégré au repository Next.js ou séparé.
* Les routes API existantes permettant de récupérer les connecteurs, URLs et périmètres autorisés d’un projet LMC.
* Si une route équivalente à celle que nous avons ajoutée existe déjà, éventuellement sous un autre chemin ou contrat.

Ne limite pas tes recherches au repository use-case-engineering-companion/engineering-companion-ui.

2. LMC préproduction

Le LMC est déjà déployé en préproduction dans sa version historique, sans nos modifications locales de provisioning Orq.

Analyse les communications existantes entre Engineering Companion, LMC, SDA, Vault et MCP dans cet environnement.

Vérifie si nous pouvons réutiliser les API existantes du LMC préproduction pour qualifier l’isolation GitLab et la transmission du Project ID, indépendamment de notre nouveau LMC local.

Je souhaite éviter de devoir déployer notre intégration LMC complète uniquement pour tester le MCP.

3. Architecture MCP

Challenge la nécessité de la nouvelle route BFF et de MCP_LMC_API_BASE_URL au regard de l’ensemble des repositories et mécanismes existants.

Si une solution équivalente existe déjà, privilégie sa réutilisation, sans affaiblir les contrôles d’autorisation.

Si cette nouvelle route reste réellement nécessaire, explique pourquoi et identifie précisément le repository qui devra être modifié et éventuellement déployé.

Pour rappel, j’ai déjà ajouté le header X-LMC-Project-ID dans Orq Studio.

4. Règles

Effectue uniquement les recherches et vérifications en lecture seule pour l’instant.

Aucune modification de code, Git, infrastructure ou déploiement.

Ne relance pas les tests précédents.

Donne-moi une cartographie claire des composants existants, leurs repositories respectifs, leurs communications et la solution minimale recommandée pour poursuivre MCP-Q.

Actualise la mémoire projet avec ces nouvelles informations.