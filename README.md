Reprise du chantier LMC – Fiabilisation finale du provisioning Orq

La précédente session Software Companion a planté. Nous reprenons le chantier dans cette nouvelle session.

1. Récupération du contexte

Notre mémoire projet persistante se trouve dans :

/workspace/LEA_Workspace/project-memory/

Commence par lire AGENTS.md, 00_START_HERE.md, puis les documents pertinents concernant l’architecture, les décisions, les règles de travail, l’état actuel, les qualifications et le handoff.

Identifie la dernière baseline cumulative réellement utilisée ainsi que les éventuelles modifications effectuées par la session précédente avant son interruption.

Ne présume pas que la dernière tâche a été terminée ou qu’aucune modification n’a été effectuée. Inspecte le code, les migrations, les rapports et l’état des processus actifs.

Ne recommence pas les travaux déjà réalisés.

2. État actuel du chantier

Nous avons enfin réussi le provisioning complet de toutes les ressources Orq depuis l’interface du vrai LMC :

* Project.
* Identities.
* Project et Identity Budgets.
* Models et capabilities.
* Agents spécialistes Jira et GitLab.
* Orchestrateur personnel.
* Versions et dépendances.
* Attachement des 8 tools MCP Jira et 18 tools MCP GitLab.
* Product Keys temporaires et leur nettoyage.

La nouvelle UI est implémentée.

Le lancement autonome du LMC est opérationnel via ./lmc-full-dev.

La récupération automatique après une indisponibilité de Temporal a également été démontrée réellement.

Les précédents problèmes de parsing, de confirmation des ressources, de capabilities Models et de comparaison des manifests Agents ont été corrigés progressivement.

Notre priorité exclusive reste de terminer et fiabiliser le provisioning LMC avant de reprendre les autres chantiers.

3. Dernier problème rencontré

J’ai créé un nouveau projet LMC pour effectuer une qualification nominale supplémentaire.

Toutes les ressources ont été provisionnées jusqu’à la phase Agents.

Le spécialiste GitLab a été créé et confirmé, mais la création de la Product Key temporaire nécessaire au spécialiste Jira a rencontré une erreur de transport sans réponse HTTP.

Le système ne pouvait pas déterminer avec certitude si la clé avait été créée à distance.

La précédente session a ensuite constaté que :

* L’ancienne Product Key Jira était absente d’Orq lors de ses vérifications.
* Aucun spécialiste Jira n’existait.
* GitLab disposait d’un mapping confirmé et devait être réutilisé.
* Le second APPLY n’avait laissé aucune trace de nouveau POST dans les logs backend.
* Aucune nouvelle génération Parent ni opération Agents n’avait été créée.
* L’UI affichait seulement la génération précédente comme preuve non corrélée.

J’ai ensuite retenté plusieurs APPLY sans modifier la configuration, mais aucun n’a permis de terminer le provisioning.

La cause exacte de ces échecs successifs reste à déterminer.

4. Travaux demandés

A. Identifier et corriger les APPLY successifs qui échouent

Inspecte toute la chaîne d’exécution :

* Gestion du clic APPLY.
* État du bouton et verrous frontend.
* Requête HTTP réellement émise.
* Gestion des erreurs réseau.
* Polling et états React.
* Réception et traitement backend.
* Déduplication du Parent.
* État de l’outbox.
* Leases incertaines et barrières de récupération.
* Planification et livraison Temporal.

Détermine précisément pourquoi mes nouveaux APPLY ne permettent pas de reprendre le provisioning.

Ne te contente pas d’améliorer les diagnostics : corrige la cause racine.

B. Réconciliation automatique des Product Keys

Nous avons validé le principe d’une récupération automatique et bornée des leases CREATE_UNCERTAIN.

* Réutilise la politique de retry réseau existante.
* Distingue les erreurs prouvées pré-envoi des mutations potentiellement exécutées.
* Conserve le sous-type de l’erreur transport dans les diagnostics assainis.
* Réconcilie automatiquement les clés incertaines par des lectures bornées.
* Vérifie leur ownership, leur identité exacte, leur workspace et leur lease.
* Si une clé a été créée mais que son token one-shot est perdu, prévois sa suppression par ID exact et la confirmation de son absence avant toute nouvelle création.
* Si la clé est absente, exige des preuves suffisamment fiables avant d’autoriser une recréation.
* Limite strictement les tentatives.
* Maintiens un blocage sécurisé si l’incertitude ne peut pas être levée.

Cette correction doit être générique et bénéficier à toutes les phases utilisant des Product Keys temporaires.

Ne réduis pas les protections contre les doublons et les clés orphelines.

C. Idempotence du POST APPLY

Nous avons également validé l’ajout d’une clé d’idempotence de bout en bout.

* Génération côté navigateur.
* Persistance et traitement côté backend.
* Association exacte à l’opération correspondante.
* Réutilisation de la même clé lors de la retransmission d’une même demande.
* Nouvelle clé pour une nouvelle intention de provisioning.
* Protection contre les requêtes concurrentes.
* Récupération de l’opération exacte lorsque la réponse HTTP est perdue.
* Rejet des réutilisations incohérentes d’une même clé.

Préserve les contrôles d’autorisation et la déduplication métier existante.

5. Comportement attendu sur mon projet actuel

Je ne veux pas recréer mon projet LMC.

Le prochain APPLY doit permettre de converger vers l’état désiré :

* Project : REUSE.
* Identities : REUSE.
* Budgets : REUSE.
* Models : REUSE.
* GitLab Specialist : REUSE.
* Jira Specialist : CREATE si son absence est confirmée.
* Orchestrator : CREATE si son absence est confirmée.

Vérifie préalablement l’état réel des ressources et des opérations actuelles, car la précédente session a pu effectuer des modifications avant son interruption.

Aucune ressource existante et conforme ne doit être recréée.

6. Qualification

Reproduis précisément le scénario rencontré :

* Provisioning partiellement réussi.
* GitLab confirmé.
* Erreur réseau pendant la création de la Product Key Jira.
* Plusieurs APPLY successifs.
* Reprise du provisioning jusqu’à l’orchestrateur.

Qualifie également :

* CREATE Product Key exécuté mais réponse perdue.
* CREATE Product Key réellement non exécuté.
* Clé temporaire retrouvée puis nettoyée.
* Réconciliation impossible nécessitant un blocage sécurisé.
* POST APPLY reçu par le backend mais réponse perdue par le navigateur.
* POST APPLY n’ayant jamais atteint le backend.
* APPLY concurrents.
* Redémarrage du runtime pendant une récupération.
* Absence de doublons et de Product Keys résiduelles.

Privilégie les tests ciblés et réutilise les preuves précédentes. Ne relance pas inutilement toutes les anciennes campagnes de qualification.

7. Contraintes

Respecte toutes les règles de travail documentées dans la mémoire projet.

* Préserve les baselines précédentes et travaille dans un espace cumulatif isolé.
* Préserve la nouvelle UI et le lancement autonome avec ./lmc-full-dev.
* Aucun Git, commit, push ou déploiement.
* Aucun changement Kubernetes, DNS, proxy ou infrastructure.
* Aucun nouveau chantier MCP, BFF, GET Profile, Documents, Skills ou isolation par projet.
* Préserve l’attachement des tools MCP existants.
* Maintiens executionQualified=false et l’exécution runtime des agents désactivée.
* Aucune mutation Orq distante sans mon autorisation.
* Aucune suppression destructive de données.
* L’audit et la consolidation Alembic restent réservés à la fin du chantier.

8. Objectif final

Avance de manière autonome sur les investigations et corrections locales autorisées.

Je ne veux pas simplement un diagnostic ou un rapport intermédiaire. Je veux que les trois problèmes soient effectivement corrigés et qualifiés.

À la fin, fournis-moi :

* La baseline exacte reprise.
* Les éventuels travaux récupérés de la session précédente.
* La cause racine des APPLY successifs.
* Les corrections réalisées.
* Les preuves de qualification.
* Les limitations restantes.
* La commande exacte permettant de relancer le LMC et de reprendre mon projet actuel.

Mets à jour la mémoire projet.

Je dois pouvoir lancer le LMC, ouvrir mon projet et cliquer sur APPLY sans aucune intervention de Software Companion pendant le provisioning.

Nous avons enfin réussi à provisionner toutes les ressources Orq. Ne remets pas en question les mécanismes déjà fonctionnels et concentre-toi sur la fiabilisation des derniers problèmes de récupération et d’idempotence.