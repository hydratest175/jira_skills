Corrige les défauts identifiés, mais je souhaite cette fois-ci une qualification complète du mécanisme de confirmation des Agents avant tout nouveau test UI.

Confirmation read-after-write

* Réutilise la boucle de readiness déjà qualifiée dans CONT-Q.
* Applique-la après CREATE, PATCH et lors des opérations de récupération.
* Effectue des lectures GET espacées avec un nombre de tentatives et un délai total bornés.
* Ne rejoue jamais une mutation simplement parce que sa confirmation n’est pas immédiatement disponible.
* Confirme l’identité exacte, le projet, la version et la configuration attendue.

Comparaison des manifests

* Rends la comparaison des tools indépendante de leur ordre, lorsque le contrat fournisseur confirme que celui-ci est sans importance.
* Préserve la comparaison exacte de leurs identifiants, configurations et dépendances.
* Normalise uniquement les différences de représentation des prompts dont l’équivalence est démontrée, notamment les retours à la ligne.
* Ne masque aucune véritable divergence fonctionnelle.

Diagnostics

Ne réduis plus toutes les divergences à AGENT_CONFIRMATION_MISSING sans conserver de détails exploitables.

Conserve les versions attendues et observées, les hashes des prompts, les différences de tools, les champs divergents, le nombre de lectures et les erreurs fournisseur filtrées.

Aucun secret ni contenu sensible dans les logs.

Reprise de mon projet actuel

Les mutations de la génération 9 ont été acceptées.

Commence par relire les agents existants dans Orq, notamment GitLab 1.0.1 et Jira 1.0.2, pour déterminer si leur configuration est désormais conforme.

Si elle l’est, réconcilie leurs mappings sans effectuer de nouveau PATCH et sans générer de nouvelle version.

Le prochain APPLY doit uniquement effectuer les opérations réellement manquantes, notamment la création de l’orchestrateur.

Qualification

Vérifie l’intégralité du mécanisme de confirmation, y compris celui de l’orchestrateur, ses versions et ses dépendances.

Teste notamment :

* Une mutation acceptée mais visible seulement après plusieurs lectures.
* Des tools retournés dans un ordre différent.
* Une normalisation fournisseur équivalente des prompts.
* Une véritable divergence de configuration.
* Une confirmation impossible après expiration du délai.
* La reprise d’une mutation déjà effectuée.
* L’absence de versions supplémentaires inutiles.

Réutilise les preuves réelles du Mock LMC, AGENT-Q0 et CONT-Q.

Challenge également les mécanismes de confirmation des autres ressources pour vérifier que ce même défaut n’existe pas ailleurs.

Ne me demande pas de refaire un APPLY avant d’avoir corrigé et qualifié ces comportements.

Préserve les ressources existantes, les protections contre les doublons, le lancement autonome et toutes nos contraintes précédentes.

Aucune mutation distante sans autorisation. Aucun nouveau chantier. Mets à jour la mémoire projet.