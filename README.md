Suite au résultat de MOD-Q, nous allons regrouper la correction technique et les évolutions fonctionnelles Models identifiées pendant la qualification dans un même chantier.

1. Correction de l’échec MOD-Q

Analyse la cause exacte de MODEL_RESPONSE_IDENTITY_INVALID.

Compare le contrat CREATE réellement observé pendant MOD-Q avec celui qualifié pendant MOD-Q0 et utilisé dans le Mock LMC.

Corrige le parsing ou le contrat gateway selon la cause identifiée, sans affaiblir les contrôles d’identité et d’ownership.

Préserve les preuves de la campagne actuelle et son UNKNOWN_OUTCOME. L’absence de correspondance dans le LIST postflight ne suffit pas à autoriser une nouvelle création. Aucun retry aveugle, remapping ou nettoyage distant.

2. Fidélité au Mock LMC

Compare intégralement le formulaire Models actuel avec celui du Mock LMC.

Notamment, je ne comprends pas pourquoi le champ Provider a été ajouté. Identifie son origine et sa nécessité. S’il n’est pas nécessaire côté utilisateur, retire-le de l’interface.

Justifie les autres écarts avec le Mock. L’expérience utilisateur doit rester simple.

3. Saisie directe de l’API Key

Je ne souhaite plus de système de Credential Alias partagé.

Le Project Manager doit directement renseigner la clé API fournisseur dans le formulaire Models, comme dans le Mock LMC.

Aucune création préalable d’alias, aucune sélection d’alias et aucune intervention Super Admin ne doivent être nécessaires spécifiquement pour enregistrer le credential d’un modèle par un Project Manager autorisé.

Le backend doit gérer automatiquement le stockage sécurisé dans Vault et la liaison PostgreSQL.

Lors d’une consultation ultérieure, afficher uniquement que le credential est configuré, sans jamais réexposer sa valeur.

4. Nouvelle organisation Vault

Abandonne le système d’alias partagés au profit d’une organisation hiérarchique par projet et par modèle.

Structure logique souhaitée :

projects/
  <lmc_project_id>/
    models/
      <lmc_model_id>/
        api_key

Adapte le chemin exact aux conventions Vault existantes du LMC.

Utilise des identifiants stables, indépendants des noms affichés. Chaque modèle possède son propre secret, même si plusieurs modèles utilisent la même clé fournisseur.

PostgreSQL conserve les configurations métier, mappings, références et états. Vault conserve uniquement les secrets et les métadonnées techniques nécessaires.

Réutilise les garanties de cohérence Vault/PostgreSQL déjà implémentées : intention durable, ownership, HMAC, version KV exacte, concurrence et reprise idempotente.

Supprime les mécanismes d’alias devenus inutiles dans la nouvelle architecture Models. Ne conserve pas deux architectures permanentes. Préserve néanmoins les données et preuves des campagnes précédentes sans supprimer leurs secrets réels.

Ne modifie absolument pas le fonctionnement Vault des connecteurs Jira et GitLab.

Maintiens les protections associant les credentials aux endpoints fournisseur autorisés.

La rotation des credentials déjà provisionnés dans Orq reste soumise aux limitations identifiées pendant MOD-Q0. Ne développe pas de remplacement automatique des modèles.

5. Configuration Draft/Publish Boundary

Puisque nous intervenons maintenant sur la configuration Models, traite également le chantier transverse déjà documenté dans CONFIGURATION_DRAFT_PUBLISH_ROADMAP.md.

Le Project Manager doit pouvoir enregistrer une configuration incomplète, quitter le LMC et retrouver ses informations plusieurs jours après.

* Sauvegarde des champs renseignés, même si la configuration est incomplète.
* Restauration des brouillons depuis PostgreSQL.
* Stockage sécurisé des credentials dans Vault.
* Validation complète des champs requis avant provisioning.
* Aucune mutation Orq avant APPLY.
* Séparation entre configuration brouillon et configuration effectivement provisionnée.
* Une modification non appliquée ne doit pas affecter l’éligibilité ni le fonctionnement des modèles déjà actifs dans Engineering Companion.

Traite cette exigence pour Models et Budgets, en préparant sa réutilisation pour les futurs Prompts, Agents et Connectors.

Ne construis pas de framework générique complexe ni de système de versionnement excessif.

6. Exécution du chantier

Travaille dans un nouveau workspace cumulatif isolé depuis lcc-models-mod-1-vault-consistency.

Organise ces modifications en étapes techniques cohérentes au sein du même chantier. Préserve notre architecture Temporal Parent/Child et notre mode habituel de lancement du LMC.

Effectue les tests ciblés nécessaires :

* Contrat CREATE/UPDATE Models.
* Stockage et isolation Vault par projet/modèle.
* Cohérence Vault/PostgreSQL et reprise après interruption.
* Saisie directe des API Keys depuis l’interface.
* Sauvegarde et restauration des brouillons.
* Séparation Draft/Publish.
* Non-régression du provisioning et des autorisations.

Aucune nouvelle campagne exhaustive des composants déjà qualifiés.

Aucune opération Git, modification d’infrastructure, mutation distante ou déploiement préproduction.

Ne commence pas Prompts, Agents ou Connectors.

Actualise la documentation, les décisions architecturales, la roadmap et la mémoire projet.

Une fois l’implémentation terminée, prépare une nouvelle qualification MOD-Q depuis l’interface du vrai LMC, mais ne la déclenche pas sans mon autorisation.

Sois autonome sur les décisions techniques ordinaires. Sollicite-moi uniquement si un véritable arbitrage métier ou architectural est nécessaire.