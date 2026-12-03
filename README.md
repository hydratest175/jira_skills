ORCH-3 validée sur la base de ton rapport.

Prépare ORCH-Q dans un nouveau workspace cumulatif isolé.

L’objectif final est de qualifier un parcours nominal complet depuis l’interface réelle du LMC :

* Création d’un nouveau projet.
* Ajout de deux utilisateurs éligibles.
* Configuration des budgets Project et Identity.
* Un seul clic sur Provision Orq resources.
* Exécution du Parent Workflow et de ses trois Child Workflows.
* Vérification des ressources réellement créées dans Orq, des mappings et de la suppression des clés temporaires.
* Vérification de l’idempotence avec un second APPLY identique.

Je veux également vérifier la lisibilité du monitoring dans Temporal UI : identification du Parent, navigation vers les enfants, statuts et possibilité de filtrer uniquement nos Parents. Ce point n’apparaît pas dans ton dernier rapport.

Ne relance pas toutes les campagnes historiques. Effectue uniquement les vérifications ciblées indispensables avant cette qualification.

Prépare une base de qualification isolée, sans modifier la base standard ni purger les anciens mappings. Identifie les prérequis nécessaires pour utiliser les comptes de test existants sans conflit.

Présente-moi les prérequis opérationnels et attends mon autorisation avant le provisioning réel.

Aucun changement d’infrastructure, déploiement, opération Git ou nouveau chantier fonctionnel. Pas de nouvelle couche de complexité.

L’audit et la consolidation Alembic restent reportés à la fin du chantier. Actualise la mémoire projet.