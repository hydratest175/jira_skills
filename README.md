La qualification fonctionnelle manuelle du M2 Identities est validée.

Committe les modifications validées :
Add M2 Orq identity provisioning

Enchaîne directement sur le M3 — Project Budget Lifecycle.

Objectif :
Implémenter la gestion des budgets Orq exclusivement au niveau projet.

Règles fonctionnelles :
- Créer le budget si absent.
- Réutiliser le budget existant s'il est conforme.
- Mettre à jour le budget si sa configuration change.
- Gérer sa suppression lorsque nécessaire, notamment lors du déprovisioning du projet Orq.
- Aucun budget individuel par utilisateur.
- Aucune modification du cycle de vie des Identities.

Réutilise les appels API, les paramètres de budget (montant, périodicité, devise, limites) et les mécanismes déjà présents dans les anciennes implémentations lorsqu'ils sont pertinents. N'invente aucune nouvelle valeur par défaut.

Intègre cette étape au workflow Temporal existant et à la saga native Orq, sans créer de système d'orchestration parallèle.

Privilégie la solution la plus simple :
- Aucune nouvelle table sans justification et validation préalable.
- Aucun refactoring hors périmètre.
- Aucune modification SDA.
- Aucune refonte UI à ce stade.
- Préserve intégralement les fonctionnalités M1 et M2.

Si une décision fonctionnelle ou architecturale reste nécessaire, soumets-la avant implémentation.

À la fin, présente le code modifié, les mécanismes réutilisés, la persistance et le cycle de vie du budget.

Attends notre revue avant redéploiement. Je réaliserai moi-même la qualification fonctionnelle depuis le LMC.