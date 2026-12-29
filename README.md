Je valide l’architecture cible proposée : un workflow Temporal parent unique, un Apply/Retry unifié, une seule outbox et un journal d’opérations mutualisé.

La cible de 16 tables me paraît acceptable, mais challenge une dernière fois la nécessité des tables de versioning Agents, de diagnostics, de leases temporaires et de provisioning requests. Vérifie si certaines responsabilités peuvent être mutualisées sans perdre de garanties.

Ne cherche pas à atteindre arbitrairement un nombre de tables.

Avant de commencer :

* Corrige le blocage de la migration Alembic 0031 et qualifie la chaîne de migrations complète.
* Vérifie les capacités ORQ permettant d’identifier de manière fiable un projet appartenant au LMC.
* Vérifie si la coexistence V1/V2 et la migration complexe des historiques sont réellement nécessaires dans nos environnements. Privilégie une transition directe si aucune donnée ou exécution existante ne nécessite leur conservation.
* Supprime les préférences de modèles individuelles conformément à notre décision métier.

Tu peux ensuite implémenter le refactoring validé, en privilégiant la solution la plus simple et en réutilisant l’existant.

Valide le parcours complet de provisioning depuis l’UI LMC, ainsi que les retries et la récupération après échec.

Le déprovisioning reste en pause.