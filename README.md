Poursuis INT-5 et termine l’intégration d’APPLY en réutilisant l’enqueuer de notre baseline qualifiée, adapté aux fondations INT-1 à INT-4.

Conserve les autorisations, le calcul du snapshot composite côté serveur, la préparation atomique et l’idempotence. Qualifie le parcours avec PostgreSQL et SpiceDB isolés, sans déclencher de workflow Temporal réel.

Réutilise au maximum le code existant. Aucun nouveau mécanisme si notre baseline répond déjà au besoin.

Reporte uniquement les tests et actions Repair nécessitant réellement un serveur Temporal accessible.

Respecte les contraintes existantes, actualise la mémoire projet et présente le bilan d’INT-5 avant de commencer INT-6.