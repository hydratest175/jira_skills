Cela fait un mois que nous travaillons quotidiennement sur le LMC. Je souhaite faire un nettoyage global de notre environnement de travail, mais avant toute action, je veux un état des lieux.

Inspecte l’ensemble du LEA_Workspace et les ressources locales associées à nos travaux :

* Fichiers et répertoires créés durant nos développements.
* Scripts temporaires, tests ponctuels, logs et rapports de diagnostic.
* Anciens clones, POC, branches et worktrees Git.
* Conteneurs, images, volumes et caches Docker.
* Processus et services actifs en arrière-plan.
* Environnements Python, dépendances, caches et artefacts de build.
* Ressources potentiellement inutiles ou redondantes.

Analyse également l’utilisation du CPU, de la RAM, de l’espace disque et, si possible, les éventuelles causes de tes temps de réponse anormalement longs.

Présente-moi un rapport synthétique sous forme de tableau indiquant, pour chaque élément ou groupe d’éléments :

* Nom et emplacement.
* Utilité actuelle.
* Espace disque ou ressources consommées.
* Recommandation : conserver, supprimer ou vérifier.
* Risque associé à sa suppression.
* Impact potentiel sur les performances.

Distingue les constats vérifiés des hypothèses.

Cette étape est strictement en lecture seule. Ne supprime, ne modifie, ne déplace et n’arrête absolument rien. Ne touche pas aux environnements distants.

Ne réalise pas d’audit approfondi du code métier ou de l’architecture. Reste concentré sur l’encombrement et les performances de l’environnement de travail.

Nous déciderons ensemble des actions de nettoyage après analyse de ton rapport.