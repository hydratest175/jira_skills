J’ai effectué un nouveau test réel entièrement autonome depuis l’UI du LMC.

Très bonne avancée : j’ai réussi à lancer seul le LMC, créer mon projet, ajouter mon utilisateur, configurer les budgets et le modèle, puis déclencher le provisioning sans aucune intervention de ta part.

Résultat constaté directement dans Orq :

* Project créé.
* Identity créée.
* Project Budget créé.
* Identity Budget créé.
* Model créé.
* Folders présents.
* Aucun agent dans mon folder utilisateur.

Cependant, je n’ai pas ouvert manuellement le tunnel Temporal avant ce test et je ne retrouve pas le workflow correspondant dans l’interface Temporal.

J’ai également identifié deux anciens workflows encore Running, dont un démarré vers 05h14 GMT+2, alors que mon dernier test a été réalisé vers 06h30 GMT+2.

Je souhaite que tu investigues précisément les points suivants.

1. Vérification de l’utilisation réelle de Temporal

Retrace intégralement mon dernier APPLY à partir des preuves PostgreSQL, outbox, logs, opérations, mappings et historiques Temporal.

Identifie le Parent Workflow ID, son Run ID, son namespace, ses children, leurs task queues et leurs statuts.

Détermine si Temporal a effectivement été utilisé et, si oui, comment la connexion a été établie alors que je n’avais pas ouvert manuellement le tunnel.

Vérifie notamment :

* Les éventuels tunnels encore actifs.
* Les endpoints réellement utilisés.
* Les processus Worker et Dispatcher actifs.
* Les anciennes instances du LMC ou du runtime.
* Le comportement du nouveau lanceur.
* L’existence éventuelle d’un chemin de provisioning contournant Temporal.

Notre architecture doit conserver Temporal comme moteur d’orchestration. Aucun fallback de provisioning direct ne doit contourner silencieusement Temporal.

2. Anciens workflows Running

Identifie précisément les anciens workflows toujours actifs, leurs projets associés, leurs Activities en attente et les raisons pour lesquelles ils ne sont pas terminés.

Vérifie s’ils peuvent interférer avec le dernier provisioning.

Détermine la procédure de cancellation ou de termination appropriée lorsqu’elle est nécessaire et sûre.

Ne les annule pas et ne les termine pas sans mon autorisation. Vérifie auparavant les éventuelles mutations en cours et leurs conséquences.

3. Agents non provisionnés

Identifie la cause racine exacte de l’absence des agents malgré la création des autres ressources.

Vérifie notamment :

* L’inclusion effective du stage Agents dans le plan du Parent.
* Les feature flags et la composition du runtime.
* L’enregistrement des workflows et Activities Agents.
* L’éligibilité de mon utilisateur ENG_COMP/USE.
* Les configurations des modèles et préférences.
* Les snapshots et mappings.
* Les Product Keys.
* Les statuts, erreurs et dépendances de la phase Agents.

Distingue bien l’activation du provisioning Agents de l’activation de leur exécution runtime. Le provisioning doit fonctionner tout en conservant executionQualified=false et sans outils MCP.

4. Corrections et reprise

Corrige directement les défauts locaux identifiés, dans un nouvel espace cumulatif si nécessaire, en préservant la baseline actuelle.

Ne recrée pas mon projet LMC et ne supprime pas les ressources déjà provisionnées.

Je veux pouvoir reprendre exactement ce projet, cliquer à nouveau sur APPLY et obtenir les agents manquants, tout en réutilisant les ressources existantes.

Vérifie également qu’en l’absence réelle de connexion à Temporal, aucune nouvelle mutation de provisioning ne peut contourner le workflow attendu.

Réalise les tests de régression ciblés nécessaires. Ne relance pas inutilement les anciennes campagnes de qualification.

Aucune mutation Orq distante, annulation de workflow distant, opération Git, modification d’infrastructure ou intervention sur les autres repositories sans autorisation.

Mets à jour la mémoire projet et donne-moi un bilan précis des causes, corrections et preuves, puis indique-moi lorsque je peux reprendre le provisioning du même projet depuis l’UI.

Nous sommes désormais très proches de la fin. Ne rouvre aucun autre chantier.