Nous avons déjà rencontré ce problème avec les comptes IVVQ lors des précédentes qualifications.

Reprends la méthode utilisée lors de la campagne nominale avec une base PostgreSQL neuve et un SpiceDB isolé.

Je souhaite réutiliser les deux comptes LMC-PM IVVQ et LMC-PV IVVQ, sans modifier la base standard ni supprimer les anciens mappings historiques.

* Prépare une véritable base de qualification neuve à la révision 0014, sans importer les anciens mappings, policies ou opérations Orq.
* Réutilise les comptes IVVQ via le fonctionnement normal du LMC.
* Prépare et démarre toi-même le SpiceDB local isolé nécessaire.
* Vérifie les conditions nécessaires à leur réutilisation, notamment l’absence de ressources distantes et d’opérations historiques encore actives.
* Conserve les anciens environnements et leurs preuves.

Réutilise les procédures déjà éprouvées et documentées dans la mémoire projet. Ne réinvente pas de mécanisme.

Pas de nouvelle campagne de tests unitaires ou de modification applicative inutile.

Prépare tout ce qui peut être préparé de manière autonome. Indique-moi uniquement les actions que je dois obligatoirement réaliser moi-même, notamment le tunnel Temporal, la saisie sécurisée des credentials et les autorisations distantes.

Aucune mutation Orq avant validation des prérequis et autorisation explicite.