Le push Engineering Companion sur main a été effectué, le pipeline a réussi et la nouvelle version WIP a été déployée en préproduction.

Passe maintenant directement à la qualification réelle du BFF.

* Vérifier que la nouvelle image est effectivement déployée et que les probes sont OK.
* Vérifier le fonctionnement normal d’Engineering Companion.
* Qualifier la nouvelle route BFF contre le LMC préproduction historique : authentification, autorisation utilisateur/projet et récupération des backends et allowed_url_paths.
* Vérifier les cas négatifs : bearer invalide, Project ID invalide et projet non autorisé.
* Vérifier la propagation effective de access_token, project_id et lmc_project_id vers Orq, puis leur héritage via call_sub_agent, sans divulguer de credentials.
* Après validation, identifier précisément comment injecter MCP_LMC_API_BASE_URL dans le déploiement MCP existant. Soumets-moi la modification minimale nécessaire.
* Préparer le push MCP et la qualification réelle GitLab.

Effectue de manière autonome toutes les vérifications accessibles. Pour les commandes kubectl nécessaires, donne-moi les commandes exactes à exécuter depuis mon DevEnv.

Ne relance pas les tests locaux déjà validés. Aucun push, déploiement ou changement d’infrastructure de ta part.

L’isolation fine Jira reste reportée. Notre priorité est GitLab.

Conserve la procédure de rollback vers l’image WIP 777955 et actualise la mémoire projet.

L’objectif est désormais de lever les derniers blocages pour déployer le MCP, puis poursuivre la qualification intégrée des Agents.