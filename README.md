Très bien. Nous poursuivons depuis lcc-agents-provisioning-completion.

Je t’autorise à réaliser la qualification distante strictement read-only du contrat Product Keys Orq.

Attention : nous avons déjà qualifié la création, l’utilisation et la suppression des Product Keys temporaires lors des précédentes étapes, notamment Identities. Nous avions également accepté le profil ALL / All Projects pour les qualifications temporaires uniquement.

Relis les preuves existantes et ne recommence pas les investigations déjà réalisées.

* Identifie précisément les éléments du contrat déjà qualifiés et ceux qui restent spécifiques aux Agents.
* Vérifie les possibilités de permissions agent:read et agent:write, le scope projet, l’ownership, le TTL et le nettoyage.
* N’impose pas un TTL natif ou un profil de permissions non supporté par le fournisseur comme blocage artificiel de la qualification.
* Préserve les mécanismes de sécurité, les leases, la gestion des résultats ambigus et le nettoyage des clés.
* Finalise localement la composition du profil et de l’orphan cleaner.
* Exécute ensuite la qualification intégrée ciblée avec PostgreSQL et Temporal selon notre environnement validé, avec Orq simulé.

Notre objectif est de préparer directement une unique campagne réelle complète depuis un nouveau projet créé dans l’UI du LMC, couvrant Project, Identities, Budgets, Models, Agents, versions, dépendances, nettoyage des clés et idempotence.

Aucune mutation Orq distante avant mon autorisation. Ne reprends aucun chantier MCP/BFF ou autre intégration externe.

Avance de manière autonome sur les opérations locales autorisées et regroupe les étapes pour éviter les qualifications redondantes.

Mets à jour la mémoire projet et indique-moi précisément quand nous sommes prêts pour la campagne réelle complète.