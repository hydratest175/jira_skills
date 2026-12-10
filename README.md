Corrige les problèmes identifiés en respectant les points suivants.

1. Attachement des tools MCP

Je souhaite clarifier notre précédente décision concernant le MCP.

Nous avons décidé de reporter les modifications du serveur MCP, la propagation du Project ID, l’isolation par projet, le BFF et la qualification runtime.

Cependant, cela ne signifie pas que les agents doivent être provisionnés sans leurs tools MCP.

Dans le Mock LMC, les spécialistes Jira et GitLab étaient déjà provisionnés avec leurs outils respectifs.

Je souhaite retrouver ce comportement :

* Spécialiste Jira avec les tools MCP Jira existants.
* Spécialiste GitLab avec les tools MCP GitLab existants.
* Orchestrateur avec les deux spécialistes et leurs versions correspondantes.

Inspecte et réutilise la logique fonctionnelle du Mock LMC ainsi que les contrats fournisseurs déjà qualifiés.

Remplace le catalogue MCP différé vide par le catalogue réel lorsque son attachement peut être effectué de manière sûre avec les configurations MCP existantes.

Vérifie également que la présence des tools dans les manifests est correctement confirmée après provisioning.

Ne modifie ni le serveur MCP, ni le BFF, ni Engineering Companion, ni la configuration du serveur MCP partagé dans Orq.

N’implémente aucune isolation par projet, aucune propagation supplémentaire du Project ID et aucune nouvelle HTTPRoute.

Maintiens executionQualified=false et les protections empêchant l’activation runtime non qualifiée.

Si l’attachement des tools nécessite réellement de reprendre un chantier externe, identifie précisément cette dépendance sans bloquer artificiellement la création des agents.

Ne modifie pas les Guardrails ou Evaluators.

2. Contrat API Agents

Reprends la logique fonctionnelle du Mock LMC :

* Distinguer les parsers des réponses POST/PATCH des parsers GET/LIST.
* Persister les informations candidates retournées par les mutations.
* Effectuer ensuite un GET de confirmation.
* Valider le manifest complet à partir de cette lecture.
* Vérifier tous les champs des spécialistes, de l’orchestrateur, des tools, des versions et des dépendances.

Compare intégralement notre implémentation avec le Mock LMC et les preuves réelles AGENT-Q0 et CONT-Q.

Adapte les fixtures pour reproduire fidèlement les réponses du fournisseur.

3. Product Keys

Identifie la cause du 403 INSUFFICIENT_SCOPE rencontré sur le spécialiste GitLab.

Compare les permissions effectives, le scope, le workspace et le cycle de vie des Product Keys.

Challenge la nécessité de créer une Product Key par item plutôt que par opération Agents, en comparant notamment avec le Mock LMC.

Préserve les garanties de sécurité et de nettoyage. N’élargis pas arbitrairement les permissions.

4. Reprise du projet actuel

Le PATCH Jira a réussi dans Orq.

Réconcilie son état et sa version lorsque les preuves sont suffisantes. Vérifie également l’état réel du spécialiste GitLab.

Réutilise les agents existants et applique uniquement les modifications nécessaires, notamment l’attachement des tools et la mise à jour des versions lorsque la configuration le nécessite.

Provisionne ensuite l’orchestrateur avec les dépendances exactes.

Aucun CREATE à l’aveugle, aucun doublon et aucune version supplémentaire inutile.

5. Qualification

Qualifie l’intégralité du cycle Agents : CREATE, GET, PATCH, REUSE, attachement des tools, confirmation des manifests, versions et dépendances.

Ne me demande pas de refaire un APPLY pour découvrir une nouvelle incompatibilité de parsing.

Corrige directement les défauts locaux identifiés et effectue les tests ciblés nécessaires.

Préserve mon projet actuel, les ressources existantes, le lancement autonome du LMC et toutes nos contraintes précédentes.

Aucune mutation distante sans autorisation.

Mets à jour la mémoire projet et indique-moi lorsque je peux relancer le LMC et terminer le provisioning du même projet avec un seul APPLY.