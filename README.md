La baseline fonctionnelle lcc-orq-provisioning-final-reliability à Alembic 0038 est désormais figée et validée.

Nous passons à la qualification multi-utilisateurs, multi-modèles, incrémentale et d’idempotence, conformément à notre roadmap.

1. Préparation des données utilisateurs

Actuellement, je suis le seul utilisateur disponible dans notre environnement local, alors que le LMC d’origine dispose de nombreux utilisateurs.

Avant de commencer la campagne :

* Récupère l’ensemble des utilisateurs disponibles dans les données initiales du LMC, en privilégiant les sources de développement et les mécanismes de synchronisation existants autorisés.
* Préserve leurs identifiants Keycloak, noms et e-mails.
* Assure la cohérence entre PostgreSQL, Keycloak et SpiceDB.
* Récupère les éventuelles données organisationnelles nécessaires.
* Vérifie que je peux sélectionner ces utilisateurs normalement depuis l’UI.

Il n’est pas nécessaire de récupérer les anciens projets.

Ne réimporte aucun ancien mapping Orq, saga, outbox, lease ou historique de provisioning. Préserve nos projets actuels, leurs mappings et nos preuves de qualification.

Cette récupération ne doit déclencher aucun provisioning Orq automatique ni attribuer de nouveaux droits aux utilisateurs.

2. Qualification multi-utilisateurs et multi-modèles

Une fois les utilisateurs disponibles, prépare la campagne de qualification réelle sur un nouveau projet LMC.

Configuration initiale :

* Deux utilisateurs éligibles ENG_COMP/USE.
* Deux modèles différents.
* Un modèle par défaut au niveau du projet.
* Des préférences de modèle différentes pour les deux utilisateurs.
* Un budget projet.
* Deux budgets Identity.

Sélectionne des utilisateurs autorisés pour les tests et vérifie leurs éventuelles Identities et budgets globaux existants afin de ne pas affecter d’autres projets.

3. Scénarios à qualifier

T1 — Provisioning nominal complet

Un seul APPLY doit provisionner :

* 1 Project.
* 2 Identities, avec réutilisation si elles existent déjà.
* 1 Project Budget.
* 2 Identity Budgets.
* 2 Models.
* 2 spécialistes Jira.
* 2 spécialistes GitLab.
* 2 orchestrateurs personnels.
* 4 versions orchestrateurs au total, soit une version par modèle et par utilisateur.
* Les tools MCP et dépendances correspondantes.

T2 — Idempotence

Second APPLY sans modification. Aucune nouvelle ressource, aucun doublon et aucune version supplémentaire inutile.

T3 — Ajout d’un troisième utilisateur

Provisionner uniquement les ressources nécessaires au nouvel utilisateur.

T4 — Modification du budget projet

Mettre à jour le budget existant sans le recréer.

T5 — Ajout d’un troisième modèle

Provisionner le nouveau modèle et les versions Agents nécessaires.

T6 — Modification d’un modèle existant

Vérifier la mise à jour du modèle et la propagation cohérente aux agents concernés.

T7 — Modification de la préférence de modèle d’un utilisateur

Vérifier l’adaptation des agents concernés sans modification inutile des autres utilisateurs.

T8 — Idempotence finale

Dernier APPLY sans modification pour confirmer la convergence globale.

4. Méthode de qualification

Pour chaque scénario, vérifie :

* Les ressources réelles dans Orq.
* Les mappings PostgreSQL.
* Les workflows Temporal.
* Les versions et dépendances Agents.
* Les tools MCP.
* La cohérence des statuts UI.
* L’absence de doublons.
* L’absence de Product Keys résiduelles.

Appuie-toi sur la mémoire projet et sur les documents LMC_FUNCTIONAL_BASELINE_0038.md et LMC_FINAL_QUALIFICATION_PLAN.md.

Je réaliserai personnellement les configurations et les APPLY depuis l’UI. Aucune intervention technique manuelle ne doit être nécessaire pendant le provisioning nominal.

5. Contraintes

* Préserve la baseline fonctionnelle figée.
* Prépare les données dans un environnement local isolé et cohérent.
* Aucune modification préventive du code.
* Si un défaut est découvert, identifie sa cause et préserve la baseline avant toute correction.
* Aucun nouveau chantier MCP, BFF, Documents, Skills ou GET Profile.
* Maintiens executionQualified=false.
* Aucune mutation distante hors des APPLY explicitement déclenchés ou des opérations que j’aurai autorisées.
* Aucun Git, déploiement ou changement d’infrastructure.
* Aucun audit ou consolidation Alembic à cette étape.

Commence directement par récupérer les utilisateurs et préparer l’environnement.

Ensuite, donne-moi la procédure précise pour réaliser le premier scénario depuis l’UI avec ./lmc-full-dev.

Nous avancerons progressivement dans les scénarios de qualification, puis dans le reste de notre roadmap.

Mets à jour la mémoire projet.