Corrige le défaut identifié concernant le plan AGENTS_ONLY, pour lequel le Parent est créé sans enfant Agents préattaché, provoquant TEMPORAL_DISPATCH_STATE_INVALID.

Ne te limite pas à ce scénario : vérifie que tous les plans de provisioning partiel respectent correctement les préconditions du Dispatcher, notamment lorsqu’une phase intermédiaire ou finale constitue la première phase à exécuter.

Vérifie également la cohérence entre la planification, l’attachement du premier child, la création du Parent et la livraison de l’outbox.

Qualifie réellement le scénario AGENTS_ONLY jusqu’au démarrage du workflow Temporal et à l’exécution des Activities contre Orq simulé avant de me demander de refaire un APPLY.

Concernant la génération 2 actuellement bloquée, prépare sa récupération automatique et sûre, en exploitant les preuves qu’aucune tentative Temporal ni mutation Orq n’a eu lieu. Préserve l’historique et les protections existantes.

Je veux pouvoir reprendre le même projet LMC depuis l’UI sans recréer les ressources déjà provisionnées.

Profite également de cette correction pour améliorer l’UI :

* Ajouter Agents dans le panneau Orq project provisioning, au même niveau que Project, Identity, Budget et Models.
* Afficher son véritable statut à partir des données backend.
* Vérifier que le statut Overall tient correctement compte de la phase Agents.
* Mettre à jour la description du panneau pour inclure les Agents.
* Distinguer une phase non démarrée, en cours, réussie, réutilisée, échouée ou nécessitant une réconciliation.
* Afficher un diagnostic compréhensible lorsque le Dispatcher n’a pas pu démarrer le workflow.

Ne crée pas d’onglet Agents dédié pour le moment. Nous déciderons ultérieurement de son contenu lorsque les fonctionnalités de personnalisation des agents seront définies.

Ne commence aucun chantier Connectors, MCP, Skills ou autre intégration externe.

Préserve la nouvelle UI, le lancement autonome avec ./lmc-full-dev et toutes nos contraintes précédentes.

Effectue les corrections et les tests ciblés nécessaires de manière autonome. Aucune mutation distante sans autorisation.

Mets à jour la mémoire projet et indique-moi lorsque je peux relancer le LMC et reprendre le provisioning du même projet avec un seul APPLY.