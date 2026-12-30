Ajoute une interface minimale de configuration du budget directement dans la page du projet LMC.

Réutilise les composants React, les styles et les mécanismes d'autorisation natifs du LMC.

Ajouter une section Budget contenant :
- Montant en USD.
- Période de renouvellement.
- Limite de requêtes par minute (RPM).
- Bouton Save changes.
- État de configuration et retour des erreurs de réconciliation Orq.

Les valeurs existantes doivent être chargées automatiquement et modifiables selon les permissions natives du projet.

Utilise exclusivement les endpoints GET et PUT budget-policy déjà implémentés, ainsi que leur mécanisme de version.

L'interface doit rester sobre, cohérente avec le design actuel du LMC et utilisable pour la qualification fonctionnelle.

Ne modifie pas la logique backend déjà implémentée.
Aucune nouvelle table, aucune refonte globale de l'UI.

Redéploie localement et laisse-moi réaliser les tests.