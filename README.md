BUD-0 validée. Passe directement à BUD-1 dans une nouvelle étape isolée.

Implémente la persistance des policies Budget projet conformément au plan validé :

* Montant financier en micro-USD.
* Période de renouvellement.
* RPM.
* Version et hash de configuration.
* Relation avec le projet LMC existant.

Réutilise les patterns de persistance existants du LMC et réalise une migration Alembic additive, sans modifier les migrations précédentes.

Vérifie les contraintes SQL, l’unicité par projet, les mises à jour concurrentes et l’idempotence des configurations inchangées.

Teste réellement la migration et la persistance sur PostgreSQL avec notre environnement de qualification habituel. Exécute les tests de non-régression nécessaires.

Préserve les étapes précédentes, documente les modifications et actualise la mémoire projet.

Aucune mutation Orq distante, aucune modification du lancement LMC. Arrête-toi après validation de BUD-1.