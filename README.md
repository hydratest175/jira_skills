Nous reprenons maintenant le chantier de provisioning Orq dans le LMC, avec pour priorité exclusive de le terminer intégralement.

Suite à un point avec mon collègue, tous les chantiers MCP, isolation par projet, BFF, HTTPRoute, synchronisation des connecteurs et intégration runtime des Identities sont reportés. Mon collègue a demandé de revenir aux commits précédant certaines de nos modifications externes au LMC. Nous n’intervenons plus sur ces repositories pour le moment.

Mets à jour la mémoire projet avec cette décision.

Reprends là où nous nous étions arrêtés sur le provisioning des agents :

* Identifie la dernière baseline cumulative pertinente et l’état exact de l’implémentation.
* Identifie ce qu’il reste à faire pour terminer le provisioning des Agents.
* Vérifie et découple les éventuels blocages artificiels liés à la qualification MCP, sans affaiblir les protections de sécurité.
* Vérifie la conformité avec le périmètre du Mock LMC et les décisions d’architecture validées.
* Finalise les éléments manquants dans un nouvel espace de travail cumulatif isolé, en conservant les travaux précédents.
* Effectue les tests ciblés nécessaires, sans relancer inutilement les anciennes campagnes de qualification.

Notre objectif final est de pouvoir créer un nouveau projet depuis l’interface du vrai LMC, configurer toutes ses ressources, déclencher un seul provisioning et obtenir l’ensemble des ressources Orq attendues : Project, Identities, Budgets, Models, Prompts, Agents, Versions et dépendances.

Respecte toutes nos contraintes de travail précédentes, notamment concernant Temporal, Git, l’infrastructure, les migrations Alembic et le lancement du LMC.

Avance de manière autonome sur les corrections locales. Aucune mutation distante sans mon autorisation.

Donne-moi ensuite un bilan précis de l’état du chantier, des corrections réalisées, des tests et des étapes restantes jusqu’à la qualification globale.

Nous ne commencerons aucun autre chantier avant d’avoir terminé celui-ci.