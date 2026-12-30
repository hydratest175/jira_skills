Reprise du chantier d'intégration LMC / Orq.ai.

Travaille dans le dépôt lcc-clean-661216b existant. Ne crée aucun nouveau clone ni aucune branche supplémentaire.

État d'avancement :
- M0 : fondation Temporal, validée et commitée.
- M1 : cycle de vie des projets Orq, validé et commité.
- M2 : provisioning des Identities, validé et commité.
- M3 : gestion des budgets projet, implémentée et déployée localement, en cours de qualification fonctionnelle.

Règles métier :
- Le LMC est la source de vérité.
- Un projet Orq existe tant qu'au moins un utilisateur possède un accès à un produit nécessitant Orq.
- Le retrait du dernier accès éligible entraîne le déprovisioning du budget et du projet Orq.
- Les Identities ne sont jamais supprimées lors du déprovisioning d'un projet.
- Les budgets sont exclusivement configurés au niveau projet.
- La politique budgétaire locale est conservée après déprovisioning.
- La recréation du projet entraîne la création d'un nouveau budget avec les mêmes paramètres, mais une consommation remise à zéro.

Dernier incident :
J'ai configuré un budget depuis l'UI du LMC, puis retiré le dernier utilisateur éligible.
Le budget Orq a été supprimé, mais le projet Orq existe toujours.

Ta priorité immédiate est d'identifier la cause exacte de cet incident.

Vérifie :
- L'état Git et le code M3 actuellement déployé.
- L'historique du dernier workflow Temporal DELETE.
- Le résultat des activités Budget DELETE et Project DELETE.
- L'exécution éventuelle de la compensation Budget.
- L'état PostgreSQL, SpiceDB, de la saga et des ressources Orq.
- La nature exacte de l'erreur : applicative, fournisseur ou réseau.

Attention : des problèmes réseau intermittents ont déjà été observés dans cet environnement. Ne conclus cependant pas à un problème DNS sans preuve.

Contraintes :
- Aucun changement de code pour le moment.
- Aucune suppression manuelle de ressources.
- Aucune relance de workflow.
- Aucune modification SDA, Kubernetes ou CI/CD.
- Aucun refactoring ni audit général du dépôt.
- Ne pas réimplémenter ce qui existe déjà.

Présente un diagnostic factuel, avec les logs pertinents, la cause racine et la correction minimale recommandée.

Attends ma validation avant toute correction.