BUD-2 validée. Passe directement à BUD-3 dans une nouvelle étape isolée.

Implémente la persistance et l’API des Budget Policies Identity globales conformément au plan validé.

Points de vigilance :

* Une seule policy RPM par utilisateur LMC, indépendamment du nombre de projets auxquels il appartient.
* RPM uniquement : aucun montant financier, token limit ou période configurable.
* Réutilisation des patterns BUD-1 et BUD-2 : versionnement, hash, CAS, concurrence, idempotence et audit transactionnel.
* Réutilisation des utilisateurs et mappings Identity existants.
* Autorisation globale dédiée obligatoire pour toute modification. Un Project Manager seul ne suffit pas.
* Vérification de l’éligibilité effective Engineering Companion dans le contexte projet.
* Tester notamment le même utilisateur appartenant à deux projets, sans duplication ni modification non autorisée de sa policy globale.

Migration Alembic additive et qualification PostgreSQL réelle. Exécute les tests API, autorisations et non-régression nécessaires.

Aucun appel Orq ni déclenchement Temporal. Préserve les étapes précédentes et le lancement habituel du LMC.

Documente les modifications, actualise la mémoire projet et arrête-toi après validation de BUD-3.