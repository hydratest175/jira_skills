Reprenons la qualification réelle ORCH-Q depuis la dernière version cumulative :

/workspace/LEA_Workspace/lcc-orq-network-retry-policy

L’objectif est de vérifier si les améliorations de robustesse réseau permettent désormais de réussir un provisioning nominal complet depuis le véritable LMC.

Relis uniquement les éléments nécessaires de la mémoire projet et de la dernière qualification.

Préparation :

* Réutilise la méthode déjà qualifiée de préparation d’une base locale isolée et d’un SpiceDB isolé, sans toucher à la base standard ni aux anciennes campagnes.
* Réutilise les deux comptes IVVQ habituels, après vérification de leur éligibilité et de l’absence effective de leurs Identities et Budgets dans Orq via API. Ne te fie pas uniquement à l’UI Orq.
* Redonne-moi toutes les commandes nécessaires à exécuter dans le DevEnv, notamment pour le tunnel Temporal.
* Effectue un preflight réseau court, sans exiger arbitrairement 20/20 succès DNS : l’objectif est précisément de qualifier notre résistance aux erreurs intermittentes. Un échec ponctuel n’est pas bloquant si la politique de retry permet une connexion fiable dans ses limites.
* Ne modifie aucun DNS, proxy, VPN, certificat ou paramètre réseau.

Qualification réelle :

* Création d’un nouveau projet depuis l’UI LMC.
* Ajout des deux utilisateurs et attribution des accès Engineering Companion.
* Configuration du Budget Project et des deux Budgets Identity.
* Un seul clic sur Provision Orq resources.
* Exécution du Parent Workflow et de ses trois Child Workflows Project, Identity et Budget sur Temporal réel.
* Vérification des ressources réelles dans Orq, des mappings PostgreSQL, des statuts LMC et de la suppression de la clé temporaire.
* Second APPLY identique pour vérifier l’idempotence et l’absence de nouvelles mutations.

Point particulièrement important :

Observe précisément le comportement de la nouvelle politique de retry : erreurs réseau rencontrées, nombre de tentatives, durée, récupération éventuelle et résultat final par domaine. Je veux savoir si les retries ont réellement permis de surmonter des erreurs qui auraient précédemment fait échouer le provisioning.

Distingue les tentatives de connexion des mutations HTTP effectivement envoyées. Conserve toutes les protections contre les doublons et UNKNOWN_OUTCOME.

Contraintes :

* Aucun nouveau développement ni refactoring.
* Aucune campagne exhaustive de tests unitaires ou de non-régression.
* Aucun Repair, reset SQL ou contournement pendant le parcours nominal.
* Aucun déploiement, changement d’infrastructure ou opération Git.
* SDA hors périmètre.
* Aucun travail sur les Models, Prompts ou Agents.
* Secrets uniquement via saisie sécurisée.
* Mutations distantes limitées aux ressources de cette campagne, après mon autorisation explicite.

Sois autonome sur les préparatifs ordinaires. Sollicite-moi uniquement pour les actions nécessitant réellement mon intervention ou mon autorisation.

À la fin, fournis un bilan concis du provisioning, des retries effectivement observés, de la visibilité Parent/Child dans Temporal et des éventuels blocages restants. Actualise la mémoire projet et conserve les preuves.