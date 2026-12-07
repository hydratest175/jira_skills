Tu reprends un chantier d’intégration Orq.ai dans le LMC, précédemment développé avec une autre session Software Companion devenue inutilisable.

1. Reprise du contexte

Le workspace principal est :

/workspace/LEA_Workspace/

Une mémoire projet indépendante des sessions a été créée dans :

/workspace/LEA_Workspace/project-memory/

Commence par lire AGENTS.md, 00_START_HERE.md, puis les documents pertinents concernant l’architecture, les décisions, l’état actuel, la roadmap, les règles de travail, les qualifications et le handoff.

Utilise cette mémoire comme point d’entrée. Ne relis pas inutilement l’intégralité des anciens workspaces.

Identifie le dernier workspace cumulatif valide et vérifie si l’ancienne session a commencé MOD-1 avant son interruption. Ne suppose pas qu’une étape est terminée uniquement parce qu’elle était planifiée.

2. État actuel du projet

Les chantiers suivants ont été implémentés et qualifiés lors d’un parcours nominal réel ORCH-Q :

* Provisioning Project Orq.
* Provisioning Identities globales.
* Gestion et nettoyage des clés temporaires.
* Budgets Project et Identity.
* Architecture Temporal Parent/Child.
* Politique commune de robustesse réseau avec retries bornés.
* Idempotence du provisioning global.

ORCH-Q a été ACCEPTED : un Parent, trois Children, un Project Orq, deux Identities, trois Budgets, aucun doublon et aucune nouvelle mutation au second APPLY.

La baseline applicative qualifiée est lcc-orq-network-retry-policy.

Ne refais pas ces qualifications et ne remets pas en question les décisions déjà validées sans raison technique concrète.

3. Chantier actuel : Models

MOD-0 est terminé.

MOD-Q0 a qualifié le contrat principal réel de création et de modification des modèles Orq. Deux mutations ont été effectuées, sans retry ni UNKNOWN_OUTCOME.

Le monitoring effectif des coûts, tokens et requêtes reste à qualifier lors des futures exécutions d’agents.

Les décisions métier sont :

* Aucun catalogue global de modèles.
* Un onglet Models dans chaque projet LMC.
* Configuration manuelle par le Project Manager, en reprenant les champs et le fonctionnement du Mock LMC.
* Une configuration Orq distincte par projet/modèle, même pour un LLM fournisseur identique, pour le monitoring.
* Tous les utilisateurs disposant effectivement de ENG_COMP/USE héritent des modèles du projet.
* Préférence utilisateur contextualisée au projet.
* CREATE pour une nouvelle configuration, UPDATE natif en place pour une modification et REUSE si inchangée.
* Conservation du refId et du mapping lors d’un UPDATE.
* Retrait des autorisations sans DELETE distant automatique.
* Aucun système de révisions immuables ou de remplacement systématique.

4. Derniers arbitrages MOD-Q0

Voici les décisions prises après les trois questions de l’ancienne session :

* Binding credential : alias Vault partagé, opaque, réutilisable uniquement entre projets autorisés et associé aux endpoints fournisseur autorisés. Réutiliser les mécanismes Vault existants.
* Rotation credential : privilégier une rotation opérateur manuelle dans Orq Studio si elle permet de conserver le refId. Vérifier la faisabilité. Sinon, documenter la limitation et reporter le remplacement exceptionnel. Aucun remapping automatique pour l’instant.
* Agents épinglés : conserver l’UPDATE natif des configurations Models. Reporter au chantier Agents la qualification de l’impact réel des UPDATE sur les versions épinglées et les éventuelles restrictions des champs d’exécution.

Aucun secret fournisseur dans PostgreSQL, Temporal, les logs ou les réponses API.

Avant le chantier Agents, ne pas proposer dans Engineering Companion une sélection de modèles qui n’aurait aucun effet réel sur l’exécution.

5. Architecture à respecter

Models devient le quatrième Child Workflow :

Global Provisioning Parent
→ Project Child
→ Identity Child
→ Budget Child
→ Models Child

Réutiliser le Worker et la Task Queue Project.

Aucun nouveau Worker, Dispatcher, service de chaînage externe ou bouton APPLY.

Réutiliser les mécanismes existants de persistance, d’autorisation, d’idempotence, de concurrence, de récupération et de robustesse réseau. Ne pas introduire de complexité supplémentaire sans justification.

6. Travail demandé maintenant

Vérifie d’abord l’état laissé par l’ancienne session, notamment les éventuels fichiers partiellement modifiés et la documentation MOD-Q0.

Si MOD-Q0 n’a pas été formellement clôturé, termine uniquement sa documentation en intégrant les arbitrages ci-dessus, sans relancer les appels réels déjà qualifiés.

Ensuite, reprends directement MOD-1 : tranche verticale intégrée Models comprenant persistance, API, gateway, Temporal, UI et autorisations, selon le plan validé.

Si MOD-1 a déjà été partiellement implémenté, récupère le travail exploitable après vérification plutôt que de recommencer systématiquement.

Effectue uniquement les tests ciblés pertinents. Pas de nouvelle campagne exhaustive Project/Identity/Budget ni de provisioning réel à cette étape.

7. Règles de travail

* Préserver les workspaces précédents et la baseline ORCH-Q.
* Travailler dans un workspace cumulatif isolé.
* Ne pas modifier le lancement habituel du LMC.
* Aucune opération Git.
* Aucun changement Kubernetes, infrastructure, DNS ou proxy.
* Aucune mutation distante non explicitement autorisée.
* Ne pas commencer Prompts, Agents ou Connectors.
* Ne pas entreprendre la consolidation Alembic maintenant : elle reste prévue à la toute fin du chantier.
* Documentation technique en anglais, bilan en français.
* Actualiser systématiquement la mémoire projet.
* Être autonome pour les décisions techniques ordinaires et solliciter mon arbitrage uniquement lorsqu’il est réellement nécessaire.

Ne refais pas une longue phase d’analyse générale. Nous disposons déjà d’une architecture, de décisions documentées et d’un plan d’implémentation.

Reprends le chantier à partir de son état réel et avance sur MOD-1.