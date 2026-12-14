Tous les scénarios de qualification T1 à T7 sont désormais validés.

Avant de poursuivre notre roadmap, je souhaite effectuer une dernière amélioration visuelle, exclusivement sur le panneau « Orq project provisioning » du LMC.

1. Simplification du panneau

Par défaut, affiche uniquement les six cartes suivantes :

* Overall
* Project
* Identity
* Budget
* Models
* Agents

Conserve les boutons APPLY et Refresh status.

Ajoute sous ces cartes une section repliable « Details », fermée par défaut, avec un chevron et une animation légère d’ouverture/fermeture.

Déplace dans cette section toutes les informations techniques actuellement affichées :

* Operation.
* Generation.
* Diagnostic.
* Parent business.
* Delivery.
* Support reference.
* Autres métadonnées techniques existantes.

Aucune information existante ne doit être perdue.

2. Animations et états visuels

Inspecte le Mock LMC pour t’inspirer des animations de provisioning existantes.

Je souhaite notamment :

* Une animation de chargement fluide autour de la bordure de chaque carte lorsqu’une phase est en cours, accompagnée d’un indicateur de chargement.
* Une coche verte lorsque la phase réussit.
* Une croix rouge lorsqu’elle échoue.
* Un état neutre pour les phases en attente.
* Une distinction visuelle claire pour les ressources réutilisées.
* Un état identifiable pour les ressources nécessitant une réconciliation.
* Des transitions légères entre les différents états.

La carte Overall doit refléter le véritable statut global retourné par le backend.

Les animations doivent être pilotées exclusivement par les états réels du provisioning, sans progression artificielle ni simulation de réussite.

3. Design

Je veux un rendu moderne, propre, compact et cohérent avec la nouvelle UI du LMC.

Réutilise les composants, icônes, couleurs et conventions graphiques existants lorsque cela est possible.

Préserve la distinction entre le dernier provisioning réussi, les modifications locales en attente et une nouvelle opération en cours.

4. Périmètre strict

Il s’agit exclusivement d’une amélioration frontend du panneau de provisioning.

Ne modifie rien d’autre dans l’UI du LMC.

Aucune modification du backend, des endpoints, de PostgreSQL, d’Alembic, de Temporal, des mécanismes de provisioning, de l’idempotence ou de la récupération.

Préserve la baseline fonctionnelle qualifiée T1-T7 et travaille dans un nouvel espace cumulatif isolé.

Effectue uniquement les tests frontend ciblés nécessaires et vérifie le build.

Aucune mutation Orq, aucun Git, aucun déploiement.

Mets à jour la mémoire projet et indique-moi comment visualiser le résultat localement.