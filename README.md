Les 34 opérations V1 et toutes les données locales générées par nos tests sont jetables. Tu peux repartir d’une base vierge si nécessaire, en préservant le socle historique du LMC et ses mécanismes de synchronisation.

Il n’est donc pas nécessaire de maintenir une coexistence V1/V2 ni de migrer les historiques de test.

Poursuis directement le refactoring validé. Identifie la cause de l’inaccessibilité de Temporal sans bloquer l’implémentation.

Nous qualifierons ensuite le parcours réel depuis l’UI LMC. Ne modifie pas les ressources distantes existantes sans autorisation.

Si un blocage nécessite une nouvelle décision architecturale, consulte-moi avant d’introduire davantage de complexité.