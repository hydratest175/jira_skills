Je valide les dernières modifications. Le workspace lcc-models-draft-direct-credentials devient notre nouvelle référence cumulative.

Avant de lancer MOD-Q2, je souhaite repartir d’un environnement de qualification entièrement propre.

Nous avons accumulé de nombreuses ressources lors des précédentes campagnes et je souhaite notamment pouvoir réutiliser les utilisateurs de test sans rencontrer de conflits avec des Identities ou Budgets existants.

Inventaire et nettoyage

Reprends la mémoire projet, les rapports de qualification, les mappings PostgreSQL, les anciennes campagnes et les données du Mock LMC pour identifier exhaustivement les ressources créées exclusivement pour nos tests.

Recense notamment :

* Projets Orq.
* Identities Orq.
* Budgets Project et Identity.
* Configurations Models, y compris MOD-Q0 et le dernier MOD-Q en UNKNOWN_OUTCOME.
* Agents, Prompts ou autres ressources résiduelles de nos anciens tests, le cas échéant.
* Clés API temporaires résiduelles.
* Secrets Vault et anciens Credential Aliases.
* Bases PostgreSQL, SpiceDB et données Redis de qualification.
* Workflows Temporal éventuellement encore actifs.

Pour chaque ressource, indique son identifiant exact, son nom, son origine, ses dépendances et la preuve qu’elle appartient exclusivement à nos tests.

Identifie également les ressources qui doivent être conservées et les éventuels risques liés à leur suppression, notamment pour les Identities globales.

Je souhaite effectuer moi-même les suppressions distantes. Fournis-moi une checklist précise, dans le bon ordre, avec les instructions nécessaires depuis Orq Studio et Vault ou les mécanismes autorisés si certaines ressources ne sont pas supprimables depuis l’interface.

Ne supprime rien toi-même à ce stade. Ne touche à aucune ressource appartenant à d’autres utilisateurs ou équipes.

Préserve tous les workspaces précédents, les rapports, les preuves et la mémoire projet. Ne modifie pas les bases standards du LMC.

Après mon nettoyage, nous vérifierons l’absence effective des ressources concernées via les API et non uniquement via l’interface.

Nouvelle qualification MOD-Q2

Prépare ensuite une campagne entièrement neuve depuis le vrai LMC, avec une base isolée et la migration 0017.

Cette qualification devra couvrir :

* Création d’un nouveau projet LMC.
* Ajout des utilisateurs.
* Sauvegarde et restauration de brouillons incomplets Models et Budgets.
* Saisie directe de l’API Key dans le formulaire Models.
* Création automatique du secret Vault par projet/modèle.
* Validation des champs obligatoires.
* Provisioning global Project → Identity → Budget → Models.
* Vérification des ressources réelles Orq et des mappings.
* Idempotence du second APPLY.
* Modification d’un modèle sans affecter la configuration active avant APPLY.
* UPDATE réel du modèle avec conservation du refId.
* Absence de doublons et de clés temporaires résiduelles.

Réutilise notre procédure habituelle de lancement et Temporal préproduction via le tunnel existant.

Ne relance pas les campagnes de tests unitaires déjà réalisées.

Aucune modification de code, aucune opération Git, aucun changement d’infrastructure et aucune mutation distante sans autorisation explicite.

Commence uniquement par l’inventaire et la checklist de nettoyage. Je veux repartir sur des bases propres avant MOD-Q2.