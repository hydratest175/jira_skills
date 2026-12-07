Je valide l’analyse et les orientations proposées.

Concernant la continuité conversationnelle, conserve les mécanismes existants d’Engineering Companion : previous_response_id lorsque le binding est identique et replay de l’historique local lorsqu’il change.

Aucun nouveau système de mémoire conversationnelle. Conserve les limites actuelles pour cette phase, mais distingue explicitement replay complet, replay tronqué et continuité bloquée.

Procède à la qualification ciblée préparée avec des clés Agents inédites, sans DELETE/RECREATE pendant les tests : même version, changement de version, changement de modèle, retour au modèle initial et replay depuis le store BFF.

Ne modifie aucune ressource Mock existante.

Concernant les MCP, je valide la conservation des credentials personnels existants et l’utilisation du LMC comme autorité concernant le projet, les URLs et les périmètres autorisés.

Ne donne pas aux MCP un accès supplémentaire aux secrets projet Vault et ne réimplémente pas les connecteurs existants.

Qualifie le protocole préparé, notamment :

* Propagation de l’identité utilisateur et du LMC Project ID jusqu’aux MCP.
* Résolution dynamique des credentials.
* Isolation entre utilisateurs et projets.
* Application deny-by-default de allowed_url_paths.
* Cas négatifs et révocation des autorisations.
* Absence de divulgation des secrets.

Clarifie particulièrement la différence entre le filtrage GitLab par chemin et l’autorisation Jira au niveau de l’instance. Indique si cette dernière satisfait réellement notre exigence d’isolation projet.

Utilise uniquement des ressources et credentials de test dédiés pour les éventuels scénarios de rotation ou suppression.

Ne relance pas les qualifications déjà réussies.

Présente-moi les autorisations nécessaires pour exécuter ces deux qualifications réelles, en les regroupant par campagne cohérente afin d’éviter les interruptions inutiles.

Aucune modification de code applicatif, Git, infrastructure ou connecteurs pour l’instant.

L’objectif est de clôturer AGENT-Q0 puis de passer directement à l’implémentation intégrée AGENT-1/2.

Actualise la documentation et la mémoire projet.