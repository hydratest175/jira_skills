Corrige le défaut de gestion de la saga identifié :
une activité intermédiaire en échec ne doit pas laisser
la saga IN_PROGRESS alors que le workflow a échoué.

Réutilise le mécanisme de saga existant.
Préserve les garanties de concurrence et d'idempotence.
Ajoute un test de non-régression.

Ne modifie pas la gestion réseau, les retries,
ni l'architecture. Aucun commit M5.