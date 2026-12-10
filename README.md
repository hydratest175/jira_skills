Nous devons désormais reprendre et fiabiliser intégralement le système de provisioning Orq dans le LMC.

Les dernières campagnes réelles ont échoué et ont révélé plusieurs problèmes structurels. Je ne souhaite plus multiplier les tests manuels, recréer des projets LMC ou effectuer des manipulations intermédiaires pour contourner chaque nouveau problème.

Notre objectif est de livrer un système autonome, robuste, idempotent et capable de converger vers l’état désiré.

1. Comportement final attendu

Le parcours utilisateur doit être extrêmement simple :

1. J’ouvre mon tunnel Temporal habituel.
2. Je lance le LMC complet.
3. Je crée ou sélectionne un projet LMC.
4. Je configure les utilisateurs, leurs accès, les budgets, les modèles et les préférences.
5. Je clique sur APPLY.
6. L’ensemble du provisioning s’exécute automatiquement.

Je ne dois avoir besoin d’aucune intervention de Software Companion pendant ce parcours.

Le système doit également fonctionner sur un projet existant, déjà partiellement ou entièrement provisionné.

Recréer un projet LMC pour contourner un échec de provisioning n’est pas une solution acceptable.

2. Audit des dernières campagnes

Reprends les dernières campagnes réelles et identifie précisément les causes racines :

* Blocage initial sur les Identities.
* Identity existante ou nouvellement créée.
* Project Orq référencé localement mais introuvable à distance.
* Mapping Identity Budget pointant vers un budget distant Not Found.
* Création Project Budget rejetée après réservation avec résultat inconnu.
* Parent génération 2 en NEEDS_RECONCILIATION.
* Contraintes et index empêchant une nouvelle opération.
* Hypothèse d’une Management Key associée au mauvais workspace.
* Éventuelle incohérence entre les APIs Orq de création et de consultation.
* Toutes les interventions manuelles nécessaires au déroulement des campagnes.

Appuie-toi sur les preuves PostgreSQL, Temporal, Orq, les logs et les qualifications précédentes.

Distingue les faits démontrés des hypothèses.

Ne te contente pas de réparer les données du projet actuellement utilisé : identifie et corrige les causes dans l’implémentation.

3. Management Key et vérification du workspace

Avant de me demander de remplacer la Management Key, détermine précisément pourquoi le Project Orq créé ou référencé par le LMC n’est pas visible avec la configuration actuelle.

Compare avec les qualifications réelles précédemment réussies.

Vérifie notamment :

* Le workspace d’origine de la Management Key.
* Les permissions réellement accordées.
* La cohérence des credentials utilisés entre Project, Identities, Budgets, Models et Agents.
* Les différences entre Management Keys et Product Keys.
* Les endpoints, URLs et identifiants utilisés.
* Les réponses de création et de consultation.
* La pagination des inventaires.
* La signification exacte des erreurs Not Found et des erreurs de permissions.
* Les éventuels délais de visibilité des ressources après création.

Ne conclus pas qu’une ressource est absente uniquement parce qu’elle n’apparaît pas dans une liste ou qu’un appel retourne 404 avec des permissions incertaines.

Implémente les contrôles de configuration et preflights nécessaires pour détecter les incohérences avant les mutations, dans la mesure permise par le fournisseur.

Ne demande un changement de Management Key que si sa nécessité est démontrée.

Ne modifie pas Vault, les permissions ou les credentials distants sans autorisation.

4. Provisioning comme mécanisme de convergence

Le provisioning doit comparer l’état désiré dans le LMC avec l’état réel des ressources Orq.

Pour chaque ressource :

* Absente et création sûre : CREATE.
* Existante, correctement identifiée et conforme : REUSE.
* Existante mais configuration différente : UPDATE.
* Mapping obsolète avec absence distante prouvée : réconciliation puis recréation lorsque cela est autorisé et sûr.
* État incertain : réconciliation avant toute nouvelle mutation.

Une ressource déjà existante ne doit jamais constituer un blocage simplement parce qu’elle existe.

Exemple : si le Project et les Identities existent déjà, mais que les Budgets, Models et Agents sont absents, un seul APPLY doit automatiquement terminer le provisioning des ressources manquantes.

Applique cette logique uniformément à toutes les phases, pas uniquement aux ressources sur lesquelles nous avons rencontré des erreurs.

Ne crée aucun doublon et n’adopte jamais une ressource distante sur la seule base de son nom.

5. Récupération des opérations bloquées

Notre mécanisme d’historique immuable et de réservation des mutations est nécessaire pour éviter les doubles créations.

Cependant, il ne doit pas rendre un projet LMC définitivement impossible à provisionner.

Inspecte les contraintes, index, mappings, sagas, opérations et fences actuels.

Implémente un mécanisme de récupération permettant, lorsque les preuves sont suffisantes :

* De résoudre un état NEEDS_RECONCILIATION.
* De constater qu’une mutation a effectivement réussi.
* De récupérer une ressource créée mais non correctement enregistrée localement.
* De constater une absence distante avec des preuves fiables.
* De traiter un mapping devenu obsolète.
* De démarrer une nouvelle génération de provisioning après résolution sûre de l’opération précédente.
* De reprendre les ressources manquantes sans recréer celles déjà provisionnées.

Préserve intégralement l’historique des opérations précédentes.

Ne supprime pas les index de sécurité ou les protections contre les doublons pour simplement débloquer le système.

Ne réécris pas artificiellement les anciens statuts.

Un résultat inconnu ne doit jamais provoquer automatiquement une nouvelle mutation sans preuve suffisante. Si le fournisseur ne permet pas de lever l’incertitude, conserve un blocage sûr avec un diagnostic précis.

La récupération doit être automatique lorsque cela est démontrablement sûr.

Repair doit rester un mécanisme de support exceptionnel, pas une étape obligatoire du provisioning.

6. Revoir les dépendances entre les phases

Notre workflow Temporal parent s’arrête actuellement sur certaines erreurs des workflows enfants.

Challenge cette stratégie en analysant les dépendances techniques et métier réelles entre :

* Project.
* Identities.
* Project Budget.
* Identity Budgets.
* Models.
* Agents spécialistes.
* Agents orchestrateurs.
* Versions et dépendances des agents.
* Product Keys.

Une erreur sur une Identity ne devrait pas nécessairement empêcher le provisioning d’un Model ou d’un Project Budget.

Une erreur sur une Identity parmi plusieurs utilisateurs ne devrait pas nécessairement bloquer les ressources des autres utilisateurs.

Lorsque cela est sûr, poursuis les ressources indépendantes et bloque uniquement celles dont les préconditions ne sont pas satisfaites.

Respecte néanmoins les dépendances de sécurité, notamment lorsqu’une ressource ne doit pas être créée ou rendue utilisable sans budget ou autorisation valide.

Conserve un statut global honnête : une opération partiellement réussie ne doit jamais être présentée comme SUCCEEDED.

Privilégie une évolution simple de notre architecture Temporal existante. Ne crée pas inutilement un nouveau moteur d’orchestration ou de réconciliation.

7. Automatisation complète du runtime

Inspecte le mode de lancement actuel du LMC et le runtime Orq existant.

Je souhaite conserver le mode de développement classique utilisé par mes collègues, mais disposer d’un mode LMC complet nécessitant un seul lancement.

Dans ce mode, le système doit automatiquement :

* Démarrer le frontend et le backend.
* Vérifier les prérequis et la configuration.
* Vérifier la disponibilité de PostgreSQL, SpiceDB et Temporal.
* Effectuer les contrôles de nettoyage nécessaires.
* Démarrer tous les Workers requis.
* Démarrer le Dispatcher parent.
* Vérifier leur disponibilité.
* Gérer correctement les arrêts, interruptions et reconnexions.
* Éviter les démarrages concurrents involontaires.
* Afficher des erreurs compréhensibles si un prérequis manque.

Je continuerai à ouvrir personnellement le tunnel Temporal avec ma commande habituelle.

Aucun démarrage manuel supplémentaire, aucune commande SQL, aucune relance individuelle de workflow et aucune intervention de Software Companion ne doivent être nécessaires pendant le parcours nominal.

Le démarrage du LMC ne doit pas déclencher automatiquement un nouveau provisioning. APPLY reste le déclencheur métier explicite.

Préserve les protections et les feature flags des environnements non configurés pour le provisioning.

8. Revue technique de l’intégralité du système

Ne limite pas ton analyse aux erreurs déjà rencontrées.

Effectue une revue approfondie de toute l’implémentation cumulative, incluant la nouvelle UI.

Vérifie les contrats Orq, les requêtes, les réponses, les mappings, les transitions d’état, les dépendances, les snapshots, les transactions, les autorisations, les leases, les fences, les retries, les nettoyages et les mécanismes de récupération.

Recherche activement les défauts similaires dans les phases que nous n’avons pas encore atteintes lors des dernières campagnes, notamment Models et Agents.

Réutilise les preuves des qualifications précédentes plutôt que de recommencer les investigations déjà réalisées.

Je ne veux pas uniquement un rapport d’audit. Corrige directement les défauts locaux identifiés et challenge les décisions précédentes lorsqu’elles empêchent un fonctionnement fiable.

9. Qualification intégrée obligatoire

Avant de me demander de refaire un test réel, réalise une véritable qualification intégrée de la chaîne complète avec PostgreSQL réel, SpiceDB et Temporal dans notre environnement autorisé, et un fournisseur Orq simulé représentatif des contrats réels.

Ne préremplis pas artificiellement les phases Project, Identity, Budget ou Models avec des états SUCCEEDED.

Exécute effectivement toute leur logique de provisioning, depuis le déclenchement APPLY jusqu’aux Agents.

Vérifie au minimum :

* Projet entièrement neuf.
* Projet partiellement provisionné.
* Projet déjà entièrement provisionné.
* Second APPLY sans modification.
* Ajout d’un utilisateur.
* Ajout ou modification d’un modèle.
* Modification d’un budget.
* Identity globale déjà existante.
* Mapping distant obsolète.
* Mauvais workspace ou permissions insuffisantes.
* Erreur réseau transitoire avant mutation.
* Résultat inconnu après mutation.
* Échec d’une Identity parmi plusieurs utilisateurs.
* Reprise après un échec.
* Redémarrage du Worker ou du Dispatcher.
* Nettoyage et absence de Product Keys résiduelles.
* Démarrage automatique du runtime complet.

Qualifie également la reproduction des deux derniers échecs et leur résolution par les nouveaux mécanismes.

Ne relance pas inutilement toutes les anciennes campagnes de qualification. Privilégie des tests intégrés représentatifs et des régressions ciblées.

10. Prochaine campagne réelle

Je veux pouvoir reprendre le projet LMC actuellement bloqué sans devoir le recréer, dès lors que sa situation distante est réconciliable de manière sûre.

Prépare cette reprise et explique précisément les preuves nécessaires.

Ne réalise aucune nouvelle mutation distante sans mon autorisation.

Une fois le système fiabilisé, nous pourrons également effectuer notre qualification nominale finale sur un nouveau projet pour démontrer le parcours complet depuis zéro, mais ce ne doit plus être un moyen de contourner un défaut de récupération.

11. Contraintes

* Pars de la dernière baseline cumulative intégrant la nouvelle UI et préserve les versions précédentes.
* Crée un nouvel espace de travail cumulatif isolé.
* Aucun Git, commit, push ou déploiement.
* Aucun changement Kubernetes, DNS, proxy ou infrastructure.
* Aucun nouveau chantier MCP, BFF, Documents, GET Profile ou Skills.
* Aucun nettoyage destructif des données existantes.
* Préserve la nouvelle UI et les autorisations.
* Maintiens executionQualified=false pour les agents.
* Aucun changement des autres repositories.
* Ne consolide pas les anciennes migrations Alembic maintenant. Une nouvelle migration ciblée est acceptable uniquement si elle est réellement nécessaire au mécanisme de récupération, et doit être justifiée et qualifiée.
* Mets à jour la mémoire projet et la documentation.

12. Résultat attendu

À la fin, fournis :

* Les causes racines démontrées des derniers échecs.
* Les autres défauts identifiés.
* Les corrections réalisées.
* Les évolutions d’architecture et leurs justifications.
* Les preuves de convergence et de récupération.
* Les preuves de qualification intégrée complète.
* Les preuves de démarrage automatique du runtime.
* Les interventions manuelles éliminées.
* Les limitations restantes.
* Une seule procédure de lancement du LMC complet.
* La procédure de reprise du projet actuellement bloqué.

Avance de manière autonome sur toutes les opérations locales et les investigations en lecture seule autorisées.

Ne me sollicite que pour une véritable décision métier, un accès indispensable ou une autorisation de mutation distante.

Je ne veux plus effectuer de campagne réelle pour découvrir des problèmes d’implémentation un par un.

Notre prochaine campagne doit être une qualification du système, pas une nouvelle séance de débogage en direct.

L’objectif final est un provisioning fiable, autonome, idempotent et capable de converger vers l’état désiré, sans nécessiter de recréer un projet LMC ou de faire intervenir un développeur dans les situations normalement récupérables.