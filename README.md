L'ajout d'un utilisateur avec Engineering Companion / Use échoue avec :

"Project access was saved, but Orq reconciliation did not complete."

Précision importante : j'ai d'abord configuré le budget dans le LMC alors qu'aucun projet Orq n'existait encore. J'ai ensuite ajouté l'utilisateur avec son accès Engineering Companion.

Vérifie si cet ordre d'opérations révèle un défaut dans la réconciliation M3.

Identifie précisément :
- L'activité Temporal en échec : Project, Identity ou Budget.
- L'appel API concerné et l'exception exacte.
- L'état des ressources et de leurs associations PostgreSQL.
- Si le budget préconfiguré est correctement pris en compte lors de la première création du projet Orq.
- Si l'instabilité réseau précédemment constatée est revenue.

Ne modifie aucun code ni aucune configuration. Présente uniquement le diagnostic et les preuves.