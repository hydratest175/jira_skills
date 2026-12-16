Nous arrêtons les implémentations. Le correctif actuel et les résultats des tests locaux sont satisfaisants.

Avant publication, confirme uniquement les points suivants :

* Le curseur signé ne nécessite aucun nouveau secret, aucune variable d’environnement ni modification d’infrastructure. Précise son mécanisme de signature, sa stabilité entre plusieurs réplicas et l’absence d’exposition de credentials.
* Les succès partiels sont effectivement restitués avant le timeout global, en tenant compte du temps de résolution des connecteurs.
* Identifie précisément les éventuelles adaptations nécessaires dans Orq après la suppression d’instance_url, l’introduction de next_cursor et l’évolution du contrat batch.
* Confirme que le diff final reste limité à notre correctif et prépare les commandes Git ainsi que les tests fonctionnels à réaliser en préproduction.

Aucune nouvelle amélioration ni implémentation. Aucun push, déploiement ou changement de configuration. Toutes les autres pistes restent en stand-by.