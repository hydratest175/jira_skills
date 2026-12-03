ORCH-2 validée sur la base de ton rapport. Enchaîne sur ORCH-3 dans un nouveau workspace cumulatif isolé.

Objectifs :

* Adapter les read models et les API au Parent Workflow.
* Exposer un statut global fiable et les statuts individuels Project, Identity et Budget, corrélés à la même opération parent.
* Conserver un seul bouton de provisioning dans le frontend.
* Préserver les opérations ciblées et les autorisations existantes.
* Adapter le Repair existant à la nouvelle lignée parent/enfants, avec les run IDs exacts et les mécanismes de récupération déjà implémentés.
* Garantir une représentation correcte des échecs partiels, des enfants encore actifs après fermeture du parent et des NEEDS_RECONCILIATION.
* Remplacer les anciennes projections devenues obsolètes et traiter les trois tests ignorés pendant ORCH-2.

Ne crée pas une nouvelle couche d’orchestration ou un nouveau système de Repair. Réutilise au maximum l’existant et conserve l’expérience utilisateur actuelle.

Effectue uniquement les tests ciblés nécessaires et le build frontend. Aucune campagne exhaustive, aucun provisioning réel et aucun démarrage de Temporal distant.

Aucun déploiement, changement d’infrastructure, changement du lancement habituel du LMC ou opération Git.

Documente les modifications et actualise la mémoire projet.

Ne commence ni ORCH-Q ni les modèles.