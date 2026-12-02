BUD-3 validée. Passe directement à BUD-4 dans une nouvelle étape isolée.

Implémente la persistance des mappings Budget projet et Identity, des opérations, items, outbox et mécanismes de fencing conformément au plan validé.

Réutilise au maximum les patterns déjà qualifiés pour le provisioning des projets et des Identities.

Points de vigilance :

* Un seul mapping Budget distant par projet.
* Un seul mapping Budget Identity global par utilisateur.
* Protection contre les opérations concurrentes provenant de différents projets pour une même Identity.
* Snapshot immuable des policies, version et hash.
* Distinction entre configuration désirée et configuration effectivement synchronisée.
* Persistance des résultats et protection contre les unknown outcomes.
* Aucune adoption automatique non démontrée.
* Aucun secret persisté.

Migration Alembic additive, qualification PostgreSQL réelle, tests de concurrence, d’intégrité et de non-régression.

Aucun appel Orq, aucun démarrage Temporal, aucune modification du lancement LMC.

Préserve les étapes précédentes, documente les modifications et actualise la mémoire projet. Arrête-toi après validation de BUD-4.