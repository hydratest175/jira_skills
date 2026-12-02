ID-Q2 validée.

Avant de clôturer définitivement les Identities, vérifie que la chaîne intégrée LMC + Temporal + Orq réel a été qualifiée, et pas uniquement le gateway fournisseur. Si ce n’est pas le cas, termine cette qualification dans le périmètre de test autorisé.

Ensuite, prépare le chantier Budgets dans une nouvelle étape isolée.

Commence impérativement par analyser l’implémentation fonctionnelle du Mock LMC, notamment backend/app/orq_budgets.py. Réutilise ses contrats API réels et sa Management Key.

Rappel des exigences métier :

* Budget projet : plafond financier configurable, période de renouvellement et plafond RPM.
* Budget Identity : uniquement plafond RPM.
* Aucun plafond financier individuel.
* Aucune limite de tokens.
* Application simultanée des limites projet et Identity.
* Respect des autorisations LMC.

Ne réinvente pas les contrats fournisseur. Distingue les fonctionnalités démontrées par le Mock des nouvelles exigences à qualifier.

Propose le découpage des prochaines micro-MR, les éventuelles modifications de persistance, l’intégration Temporal et les critères d’acceptation.

Préserve les acquis et actualise la mémoire projet. Ne commence pas encore l’implémentation des Budgets avant validation du plan.