BUD-5 et BUD-6 validées. Enchaîne directement BUD-7, BUD-8 et BUD-9 dans la même session.

* BUD-7 : Activities de provisioning, réconciliation et récupération.
* BUD-8 : Workflow Temporal, Worker, intégration du dispatcher et chaînage automatique après le provisioning des Identities.
* BUD-9 : API de statut et intégration frontend dans le vrai LMC.

Réutilise au maximum les composants déjà qualifiés pour les projets et les Identities. Ne réinvente pas l’architecture.

Préserve les contrôles d’autorisation, notamment pour les mutations de Budgets Identity globaux, les snapshots, l’idempotence et la récupération après résultat incertain.

L’interface doit distinguer clairement la configuration locale du budget et son état de synchronisation avec Orq. Ne multiplie pas les boutons de provisioning : conserve notre objectif d’un APPLY global.

Conserve trois micro-MR isolées et cumulatives. Valide chaque étape avant d’enchaîner automatiquement la suivante.

Exécute les tests ciblés, PostgreSQL, Temporal et frontend avec les environnements de test appropriés, ainsi que les tests de non-régression.

Aucune mutation Orq réelle, aucune modification d’infrastructure, du lancement LMC ou opération Git.

Documente chaque étape, actualise la mémoire projet et résous autonomement les difficultés ordinaires.

Arrête-toi uniquement après BUD-9, ou en cas de véritable blocage. Prépare ensuite le plan de qualification BUD-Q.