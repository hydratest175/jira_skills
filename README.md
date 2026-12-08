Je valide les modifications BFF et la nouvelle baseline 6fec1c48.

Nous allons maintenant procéder au déploiement ciblé d’Engineering Companion WIP.

Avant mon push :

* Essaie d’exécuter le typecheck complet dans le nouveau workspace avec ses propres dépendances, sans modifier les fichiers de dépendances.
* Confirme la liste exacte des fichiers à pousser.
* Vérifie que le main distant n’a pas évolué depuis notre baseline, en me donnant les commandes nécessaires.
* Confirme la procédure de rollback vers l’image WIP actuellement déployée, tag 777955.

Donne-moi ensuite les commandes Git exactes, depuis le bon dossier, pour commiter et pousser uniquement nos modifications.

Vérifie si le déploiement Engineering Companion WIP nécessite une action manuelle dans le pipeline GitLab, contrairement au MCP.

Après le déploiement, accompagne-moi étape par étape pour :

* Vérifier le démarrage et le fonctionnement d’Engineering Companion.
* Qualifier la nouvelle route BFF avec le LMC préproduction historique.
* Vérifier les autorisations et le périmètre GitLab retourné.
* Configurer MCP_LMC_API_BASE_URL.
* Préparer le push MCP et MCP-Q.

Ne relance pas les campagnes précédentes.

Je réalise personnellement toutes les opérations Git et les déploiements. Aucun changement d’infrastructure ni déploiement du nouveau LMC.

Actualise la mémoire projet.