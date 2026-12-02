Je valide le principe de l’action support auditée, avec les précisions suivantes :

* Réutilise les mécanismes de réconciliation et le Repair existant du LMC. Ne crée pas un nouveau système de support indépendant.
* Privilégie la récupération automatique lorsque les preuves d’ownership sont suffisantes.
* La correspondance du scope, des valeurs et de la fenêtre temporelle ne suffit pas à elle seule à prouver l’ownership. Vérifie également les preuves de préflight, l’historique de mutation et la clôture effective du run.
* En cas de preuve insuffisante, conserve NEEDS_RECONCILIATION et exige une résolution privilégiée auditée.
* Préserve intégralement l’historique des opérations.
* Permets ensuite une nouvelle génération à desired state identique pour provisionner uniquement le Budget manquant, après revalidation des autorisations.

Aucun doublon, aucune suppression distante, aucune modification artificielle de la configuration, aucun reset DB.

Implémente et teste cette récupération dans une étape isolée, puis reprends notre qualification réelle dès que Temporal est accessible.

Actualise la mémoire projet. Aucun nouveau chantier fonctionnel.