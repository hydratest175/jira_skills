Je valide ta recommandation concernant la politique commune de retry réseau.

Implémente cette amélioration de manière simple, proportionnée et réutilisable pour Project, Identity, Budget et les futures ressources Orq.

* Maximum 5 tentatives par défaut, configurables jusqu’à 10.
* Deadline totale bornée, initialement 20 à 25 secondes, compatible avec les timeouts cumulés des Activities.
* Backoff progressif avec jitter.
* Harmonisation des retries GET/LIST.
* Retry des mutations uniquement lorsque l’absence d’envoi HTTP est démontrable. En cas de doute, conserver UNKNOWN_OUTCOME.
* Aucun retry mutatif après envoi possible, aucune modification des réservations durables ou des fences existants.
* Conserver maximum_attempts=1 pour les Activities fournisseur.
* Éviter toute multiplication des retries entre HTTPX, gateways et Temporal.
* Diagnostics réseau précis et sanitizés.

Réutilise au maximum les composants existants. N’introduis pas de complexité architecturale inutile.

Aucune modification DNS, proxy, VPN, Docker, Kubernetes, Alembic ou infrastructure. Aucun changement de l’architecture Parent/Child.

Travaille dans une nouvelle étape isolée à partir de la dernière version cumulative. Effectue uniquement les tests ciblés indispensables pour valider la sécurité des retries, sans campagne exhaustive ni provisioning réel. Ne relance pas ORCH-Q.

Actualise la documentation et la mémoire projet, puis présente succinctement les modifications, les validations et les éventuelles limitations restantes.