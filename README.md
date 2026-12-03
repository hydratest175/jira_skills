ORCH-1 validée sur la base de ton rapport. Enchaîne sur ORCH-2 dans un nouveau workspace cumulatif isolé.

Objectifs :

* Enregistrer le Parent Workflow dans le Worker Project existant.
* Mettre en place le Dispatcher parent unique.
* Supprimer les deux services de chaînage externes et les Dispatchers enfants.
* Garantir que les outboxes enfants ne sont plus dispatchables, tout en conservant les preuves nécessaires au Repair.
* Conserver les trois Workers et Task Queues existants.
* Déplacer le coordinateur de récupération Budget sans perdre ses fonctionnalités.
* Gérer correctement les enfants préparés mais non démarrés, les interruptions du parent, la politique ABANDON et la récupération des run IDs exacts.
* Implémenter le planning des commandes ciblées sans reprovisionner inutilement les autres domaines.

Le Parent doit devenir l’unique orchestrateur des nouvelles opérations. Aucun double mode actif, aucun double démarrage possible.

Conserve toutes les garanties métier existantes, notamment les autorisations, l’idempotence, les fences globaux et les protections UNKNOWN_OUTCOME.

Privilégie la suppression de complexité plutôt que l’ajout de nouvelles couches. Réutilise au maximum les composants existants.

Effectue uniquement les tests ciblés nécessaires à ORCH-2. Ne relance aucune campagne exhaustive ni qualification réelle.

Aucun appel Orq réel, déploiement, changement d’infrastructure ou opération Git. Ne modifie pas le lancement habituel du LMC.

Documente les modifications, précise les composants effectivement supprimés et actualise la mémoire projet.

Ne commence pas encore ORCH-3.