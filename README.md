Nous reconstruisons l’intégration Orq.ai dans le LMC avec une architecture simple et un développement progressif par milestones.

Notre unique dépôt de travail est /workspace/LEA_Workspace/lcc-clean-661216b. Ne crée aucun nouveau dépôt ni worktree.

Premier objectif : intégrer Temporal dans le LMC avec le minimum de code nécessaire pour exécuter nos futurs workflows de provisioning.

Réutilise la configuration Temporal préprod déjà utilisée précédemment, sans réintroduire l’ancienne architecture. Ne modifie ni Kubernetes ni la CI/CD.

Aucune nouvelle table PostgreSQL, aucune modification de l’UI et aucune implémentation Orq à ce stade.

Une fois terminé, explique précisément les modifications apportées, les fichiers concernés et tes choix techniques. Attends notre validation avant de poursuivre.