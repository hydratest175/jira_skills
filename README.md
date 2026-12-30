La revue technique valide la colonne orq_project_id, le workflow, le worker et la réutilisation de la saga native.

Corrections ciblées :

* Supprime le mécanisme HMAC et son secret dédié si l’association peut être fiabilisée avec le project_ref unique du LMC et l’identifiant Orq. Ne réutilise jamais un projet sur son seul nom.
* Évite la suppression compensatoire automatique lorsqu’une association PostgreSQL échoue : privilégie la récupération de la ressource lors d’une relance.
* Vérifie que le parcours de création ne déclenche pas également l’ancien provisioning direct.
* Assure-toi que seuls les projets concernés par Orq déclenchent son provisioning et que la désactivation de Temporal ne permet pas d’abandonner un projet Orq déjà associé.

Ne modifie pas les autres composants et n’ajoute aucune table.

Présente uniquement les corrections et le code modifié. Attends notre revue avant les tests fonctionnels.