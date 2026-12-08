Je préfère éviter toute manipulation manuelle de JWT et privilégier la qualification intégrée MCP-Q depuis Engineering Companion avec une session utilisateur normale.

Je valide le principe de cette approche, sans considérer pour autant la route BFF comme déjà qualifiée.

Avance maintenant sur les derniers prérequis :

* Vérifie les contrôles BFF réalisables sans JWT manuel.
* Identifie précisément où et comment injecter MCP_LMC_API_BASE_URL dans le déploiement MCP existant. Propose la modification minimale nécessaire.
* Vérifie la connectivité MCP vers le BFF WIP.
* Vérifie la configuration Orq existante, notamment le header X-LMC-Project-ID que j’ai déjà ajouté.
* Identifie et vérifie la procédure de rollback MCP vers l’image actuellement déployée.
* Confirme que le dernier main MCP est compatible avec nos modifications locales.

Si aucun autre blocage n’est identifié, prépare un déploiement MCP contrôlé suivi immédiatement de la qualification intégrée depuis Engineering Companion.

Cette qualification devra démontrer la propagation du token utilisateur et du LMC Project ID jusqu’au MCP, l’appel réel à la route BFF, ainsi que l’isolation GitLab, y compris les refus d’accès aux repositories et projets non autorisés.

Ne désactive aucun contrôle de sécurité pour faciliter les tests. En cas d’échec bloquant, prévoir le rollback immédiat.

L’isolation fine Jira reste hors périmètre pour cette campagne.

Ne modifie pas les configurations de déploiement existantes en dehors de l’ajout strictement nécessaire de la variable d’environnement, que tu dois d’abord me soumettre.

Je réalise personnellement les opérations Git, Kubernetes et les déploiements.

Ne relance pas les campagnes précédentes. Actualise la mémoire projet et donne-moi les prochaines actions concrètes.