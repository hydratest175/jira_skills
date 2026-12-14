Je valide les décisions d’architecture proposées pour INT-1 :

* Nouvelle chaîne Alembic additive de six migrations à la suite du dernier main.
* Aucune compatibilité nécessaire avec notre ancienne base locale 0038.
* Conservation intégrale des véritables données LMC.
* Conservation de saga_project_orq et ajout de org_project_operations.
* Migration SpiceDB 0008 dans le système existant de main.
* Demandes A, B et C validées, strictement dans le périmètre décrit et avec les tests proposés.

Vérifie également que la coexistence du mécanisme Project Orq historique de main et de notre provisioning global ne peut pas provoquer de double création. Toute réutilisation doit reposer sur une preuve d’association fiable, jamais uniquement sur le nom du projet.

Concernant les vérifications préprod, donne-moi les commandes exactes et complètes pour accéder en lecture seule à PostgreSQL préprod depuis mon DevEnv et exécuter les requêtes demandées.

Précise pour chaque commande le terminal dans lequel je dois l’exécuter, les éventuels tunnels nécessaires et la méthode existante d’authentification, sans afficher de secrets.

Attends les résultats de ces vérifications avant de finaliser INT-1 et de commencer INT-2.

Enfin, corrige notre roadmap : l’objectif actuel n’est pas une Merge Request ni une livraison GitLab. Nous voulons un LMC local intégré, à jour et entièrement requalifié. Le déprovisioning devra encore être implémenté par la suite.

Aucun commit, push, Merge Request ou déploiement n’est prévu à l’issue de cette intégration.

Maintiens toutes nos contraintes précédentes et mets à jour la mémoire projet.