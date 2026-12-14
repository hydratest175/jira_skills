Je souhaite auditer et qualifier l’isolation des projets LMC lors de l’utilisation des MCP depuis l’Engineering Companion.

L’objectif est de vérifier qu’un utilisateur ne peut accéder, via les agents et leurs tools MCP, qu’aux ressources autorisées dans le projet LMC actif, notamment lorsqu’il change de projet dans l’Engineering Companion.

Inspecte l’ensemble des repositories que tu juges nécessaires (Engineering Companion frontend/backend, LMC, ALM MCP Jira/GitLab, intégration Orq, etc.). Ne pars pas du principe que l’implémentation existante garantit déjà cette isolation.

Points à vérifier :

* Propagation du LMC Project ID de bout en bout, jusqu’à l’exécution des tools MCP.
* Validation du projet actif et des droits de l’utilisateur côté serveur.
* Sélection des connecteurs, des credentials et du périmètre de ressources associés au projet actif.
* Application effective des restrictions par les serveurs MCP, indépendamment du comportement du LLM.
* Absence de fuite cross-project via les conversations, sessions, caches ou agents.

Effectue des tests concrets, notamment :

* Utilisation des MCP depuis deux projets LMC distincts ayant des périmètres de ressources différents.
* Switch du projet A vers le projet B, puis retour vers le projet A.
* Tentative d’accès depuis le projet A à une ressource exclusivement autorisée dans le projet B, y compris lorsque l’utilisateur possède des droits sur les deux projets.
* Appel MCP avec un project_id absent, invalide ou volontairement modifié.
* Utilisation d’un connecteur non autorisé dans le projet actif.
* Vérification qu’aucun fallback ne permet de contourner l’isolation.

Analyse séparément Jira et GitLab.

Tu es libre de déterminer le périmètre technique et la méthodologie de test. Tu peux effectuer des tests non destructifs et créer des tests automatisés locaux si nécessaire. En revanche, ne modifie pas le code applicatif, les configurations de déploiement ou l’infrastructure sans mon accord.

À la fin, fournis-moi :

* Le fonctionnement réel de l’isolation actuelle.
* Les mécanismes de sécurité effectivement implémentés.
* Les tests exécutés, leurs résultats et les preuves associées.
* Les éventuelles failles, limitations ou parties non testables.
* Un verdict explicite pour chaque MCP : isolation garantie, partiellement garantie, non garantie ou non vérifiable.
* Les corrections nécessaires si l’isolation n’est pas garantie.

Ne conclus pas que l’isolation est garantie uniquement sur la base de la propagation du Project ID ou de tests unitaires avec des mocks. Je veux une qualification de bout en bout reposant sur des preuves concrètes.