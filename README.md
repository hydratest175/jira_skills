Je valide CONT-Q. Nous passons maintenant à l’implémentation et à la qualification MCP.

La dernière version du repository MCP est disponible dans :

/workspace/LEA_Workspace/use-case-engineering-companion/lea-alm-mcp

Tu es autorisé à modifier ce repository.

1. Implémentation

Reprends la mémoire projet et les analyses MCP précédentes.

Inspecte le code existant et implémente les modifications réellement nécessaires pour garantir :

* La réception et la validation du LMC Project ID.
* La propagation de l’identité utilisateur.
* La résolution dynamique des credentials personnels depuis Vault.
* La vérification des autorisations utilisateur/projet.
* La récupération des connecteurs et périmètres autorisés depuis le LMC.
* L’isolation effective des ressources Jira et GitLab.
* Le refus des accès non autorisés.

Réutilise au maximum les mécanismes existants. Ne réimplémente pas ce qui fonctionne déjà.

Préserve impérativement le fonctionnement d’Engineering Companion actuellement en préproduction, sans introduire de contournement des contrôles d’autorisation du nouveau runtime.

2. Tests locaux et non-régression

Effectue le maximum de tests avant le déploiement :

* Exécution de la suite de tests existante du repository MCP.
* Tests ciblés des nouvelles modifications.
* Tests d’intégration avec lancement local du serveur MCP si possible.
* Tests de propagation du Project ID et de l’identité utilisateur.
* Tests d’isolation entre utilisateurs et projets.
* Tests des accès autorisés et non autorisés.
* Non-régression des outils Jira/GitLab.
* Vérification de l’absence de fuite de credentials.
* Validation du build Docker et des contrôles CI applicables localement.

Tu peux utiliser Docker et des services simulés isolés pour effectuer ces qualifications.

Identifie clairement les éléments qui ne peuvent pas être qualifiés localement, notamment la propagation réelle des variables depuis Orq et l’accessibilité du LMC/BFF depuis le MCP préproduction.

3. Déploiement

Le déploiement MCP en préproduction est automatique lors d’un push sur main dans GitLab. Je réaliserai moi-même les opérations Git.

Conserve une copie locale du code initial et vérifie que nos modifications restent facilement réversibles par un revert Git.

Ne réalise aucune opération Git, aucun push et aucun déploiement.

4. Résultat attendu

Je souhaite obtenir une version MCP prête à être poussée en préproduction, avec un niveau élevé de confiance grâce aux tests locaux.

Présente-moi à la fin :

* Les modifications effectuées et leur justification.
* Les résultats des tests et de la non-régression.
* Les éventuels risques ou limitations résiduels.
* Les modifications de configuration Orq nécessaires.
* Les tests réels à effectuer immédiatement après mon push.

Sois autonome sur l’implémentation et les tests. Sollicite-moi uniquement en cas de véritable blocage ou d’arbitrage nécessaire.

Ne déploie pas le LMC, ne modifie pas l’infrastructure et ne relance pas les qualifications précédentes.

Actualise la documentation et la mémoire projet.