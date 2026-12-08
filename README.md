Je valide le principe de la nouvelle HTTPRoute HTTPS dédiée à la communication MCP → BFF, sous réserve des vérifications suivantes avant tout push et déploiement.

1. Validation de la solution technique

* Confirme la cause exacte de l’échec du tool MCP à partir des preuves runtime déjà collectées.
* Vérifie que la nouvelle HTTPRoute est strictement limitée aux requêtes GET nécessaires à la Project Policy MCP.
* Vérifie qu’aucun autre endpoint du BFF ne devient directement accessible en contournant OAuth2 Proxy.
* Vérifie l’absence de conflit avec les HTTPRoutes existantes, notamment les règles de priorité et de matching.
* Confirme que le BFF vérifie systématiquement le JWT, sa signature, son expiration, son issuer, son audience, le droit ENG_COMP_USER_SCOPE et l’autorisation sur le Project ID.
* Vérifie que les requêtes non authentifiées ou non autorisées restent refusées, y compris les tentatives de falsification des headers.
* Ne rends aucun contrôle de sécurité optionnel pour faciliter les tests.

2. Non-régression du déploiement existant

Je veux que tu vérifies précisément l’ensemble des modifications apportées par rapport à la version actuellement déployée et à la dernière version de main.

Les seules modifications de déploiement autorisées sont celles strictement nécessaires à cette nouvelle HTTPRoute et à son intégration dans le pipeline.

Vérifie notamment que restent inchangés :

* Les ports, noms des services, deployments, containers et images existants.
* Les URLs, hostnames et routes existantes.
* Le Dockerfile, les dépendances et les lockfiles.
* Les configurations OAuth2 Proxy, Gateway, Keycloak et Vault.
* Les variables d’environnement existantes et les secrets.
* Le comportement des autres jobs du pipeline.
* L’ancienne version d’Engineering Companion déployée en préproduction.

Analyse précisément le delta de .gitlab-ci.yml. Confirme que le BFF corrigé est déployé et Ready avant l’activation de la nouvelle HTTPRoute, et qu’un échec du déploiement empêche son activation.

3. Rollback obligatoire avant tout déploiement

C’est une exigence impérative. Je veux pouvoir revenir rapidement et intégralement à l’état précédant ce déploiement si le nouveau BFF, la HTTPRoute, le pipeline ou Engineering Companion rencontrent un problème.

Ne suppose pas qu’un mécanisme de rollback existe : vérifie sa disponibilité réelle dans notre environnement.

* Identifie le commit, le pipeline, l’image Docker, le digest et la révision Helm actuellement déployés.
* Vérifie que l’image précédente est toujours disponible et qu’elle peut effectivement être redéployée.
* Vérifie la disponibilité du mécanisme de redéploiement du pipeline précédent.
* Identifie précisément le nom et le namespace de la nouvelle HTTPRoute.
* Détermine si elle est gérée par Helm ou appliquée indépendamment par la CI.
* Vérifie si un rollback Helm ou Git supprime automatiquement cette nouvelle HTTPRoute.
* Dans le cas contraire, fournis la commande exacte permettant de supprimer uniquement cette nouvelle HTTPRoute, sans toucher aux ressources existantes.
* Prévois le rollback du BFF, du routage Kubernetes et des modifications Git/CI, indépendamment et conjointement.
* Vérifie qu’un futur pipeline ne réappliquera pas involontairement la HTTPRoute après le rollback.
* Confirme qu’aucune migration, modification de schéma, écriture Vault ou autre modification irréversible des données n’est introduite.

Fournis une procédure de rollback ordonnée, directement copiable et exécutable, même si le nouveau BFF ne démarre plus ou si le pipeline échoue partiellement.

Fournis également les commandes permettant de vérifier que l’image précédente est redevenue active et que le routage initial via OAuth2 Proxy est restauré.

Si tu ne peux pas effectuer certaines vérifications depuis le Dev Container, donne-moi les commandes exactes à exécuter depuis mon DevEnv.

4. Qualification locale finale

Exploite les tests déjà réalisés et ne relance pas inutilement toutes les anciennes campagnes de qualification.

Effectue uniquement les contrôles complémentaires nécessaires pour vérifier :

* La sécurité et la précision de la nouvelle HTTPRoute.
* La compatibilité avec la dernière version de main.
* L’ordre et les conditions d’exécution des jobs CI/CD.
* La non-régression du BFF, de l’authentification et des routes existantes.
* L’absence de secrets dans les fichiers, logs et traces.

Corrige de manière autonome les éventuels problèmes locaux, dans le périmètre autorisé.

5. Préparation du push et du déploiement

Une fois toutes les vérifications terminées, fournis-moi :

* Le verdict GO/NO-GO argumenté.
* Le répertoire exact depuis lequel travailler.
* La liste exhaustive des fichiers à committer.
* Les commandes Git exactes, dans l’ordre, jusqu’au push.
* Les vérifications à effectuer dans le pipeline GitLab.
* Les commandes de qualification post-déploiement.
* La procédure complète de rollback avec les références réelles de notre environnement.
* Les éventuels blocages et risques résiduels.

Après le déploiement, notre objectif sera de qualifier réellement la chaîne Engineering Companion → Orq → orchestrateur → spécialiste GitLab → MCP → BFF → LMC → Vault personnel → GitLab, puis de vérifier l’isolation effective par LMC Project ID.

Jira reste hors périmètre de cette campagne.

6. Contraintes générales

* Aucun push, commit, merge, rebase ou déploiement effectué par toi.
* Aucune mutation Kubernetes distante.
* Aucune modification Vault, Keycloak ou Orq.
* Aucun déploiement du nouveau LMC complet en préproduction.
* Aucun élargissement du périmètre fonctionnel.
* Aucun changement des protections existantes.
* Préserve les versions précédentes et les preuves de qualification.
* Actualise la documentation et la mémoire projet.

Avance de manière autonome sur toutes les vérifications locales. Ne m’interromps que pour les opérations nécessitant réellement mon intervention ou une décision d’architecture.

Le déploiement ne sera autorisé qu’après confirmation de la disponibilité effective du rollback et validation de la qualification locale.