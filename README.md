Le provisioning précédent a finalement réussi, mais après de nombreuses corrections et interventions techniques.

Je souhaite maintenant qualifier le parcours nominal complet, depuis zéro, avec notre dernière version cumulative lcc-orq-budget-unknown-recovery-fix.

Prépare l’environnement avec notre méthode normale de lancement du LMC et du runtime, puis réalise un nouveau parcours depuis l’interface réelle :

* Création d’un nouveau projet LMC.
* Ajout de deux utilisateurs de test avec Product Access Engineering Companion.
* Configuration des Budgets Project et Identity.
* Un seul clic sur Provision Orq resources.
* Chaînage automatique Project → Identity → Budget.
* Vérification des ressources dans Orq réel, des mappings, des statuts UI et de la suppression des clés temporaires.

Utilise exclusivement des ressources dédiées à cette qualification. Ne réutilise pas les mappings du précédent projet de test et préserve ses preuves. N’altère aucune policy globale d’un utilisateur existant hors qualification.

L’objectif est une réussite du premier coup, sans correction de code pendant l’exécution, sans commande manuelle de récupération, sans modification DB et sans harness.

Si une erreur survient, documente-la précisément. Ne masque pas l’échec du parcours nominal en intervenant manuellement pour le terminer.

Vérifie ensuite qu’un deuxième APPLY identique ne produit aucune mutation distante supplémentaire.

Donne-moi uniquement les manipulations manuelles indispensables, notamment pour le tunnel Temporal.

Actualise la mémoire projet. Ajoute également à la roadmap finale l’audit et l’éventuelle consolidation de nos migrations Alembic, mais ne traite pas ce sujet maintenant.

Aucun nouveau chantier fonctionnel, aucun déploiement, aucune modification d’infrastructure ni opération Git.