Ton diagnostic est pertinent. Nous allons maintenant confirmer la provenance effective des connecteurs avant de choisir un correctif.

Prépare un protocole de vérification strictement read-only, avec les commandes exactes que je peux exécuter depuis mon DevEnv ou les consultations à effectuer dans les interfaces disponibles, pour :

* Identifier les trois documents Jira dans mon espace Vault : ID, URL, métadonnées de création, versions et source manuelle/automatique.
* Confirmer si le connecteur Jira LEA contient effectivement un pseudo-PAT issu d’un libellé projet. Ne jamais afficher la valeur des credentials.
* Identifier le projet LMC associé à cette instance, la date de création effective du connecteur LMC et son créateur via CONNECTOR_CREATED, si les audits sont accessibles.
* Déterminer quand les documents Vault correspondants ont été créés et utilisés pour la première fois, notamment avant ou après notre chantier Project ID.
* Vérifier si synchronizeProjectConnectors peut écraser un véritable PAT existant, recréer un connecteur nettoyé ou conserver indéfiniment des connecteurs obsolètes.
* Vérifier si GitLab est également concerné par ce défaut de synchronisation.

Je veux notamment comprendre pourquoi Jira fonctionnait avant notre chantier alors que ces défauts existaient historiquement.

Ne recommence pas les audits précédents. Ne déclenche pas de GET /api/projects si celui-ci provoque des écritures dans Vault.

Après confirmation des faits, propose plusieurs options de correction minimales, avec leurs impacts, risques et tests de non-régression.

La réintroduction du filtrage Project ID est hors périmètre de cet incident.

Aucune modification de code, Vault, Orq, Kubernetes ou LMC. Aucun accès au-delà des permissions existantes. Aucun secret exposé. Attends ma validation explicite avant toute correction.