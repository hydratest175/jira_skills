Je valide les conclusions de ton investigation. Nous allons désormais passer à la résolution des problèmes identifiés.

Chantier 1 — Authentification MCP, priorité immédiate

Identifie la cause profonde du 401 invalid_token.

* Vérifie la résolution et la transmission effective de access_token depuis le BFF vers Orq, puis via call_sub_agent jusqu’au MCP.
* Compare précisément les configurations et chemins d’exécution historiques et actuels.
* Distingue variable non résolue, token absent, expiré, malformé, audience et signature/JWKS.
* Exploite les traces et diagnostics disponibles sans afficher, persister ou transmettre les tokens.
* Ne modifie pas Vault OIDC tant que la nécessité de cette modification n’est pas démontrée.
* Si une intervention manuelle est nécessaire, donne-moi les actions exactes à effectuer.

L’objectif prioritaire est de rétablir le fonctionnement réel des requêtes GitLab.

Chantier 2 — Autorisations LMC / Engineering Companion

Je valide le principe suivant : un rôle administratif, y compris Super Admin, ne doit pas à lui seul donner le droit d’utiliser Engineering Companion dans un projet.

Le droit effectif ENG_COMP/USE doit être vérifié indépendamment des autres rôles et Product Access.

Corrige les défauts confirmés concernant :

* La liste des projets utilisables dans Engineering Companion.
* La création et la sélection des threads.
* L’exécution du chat.
* L’autorisation BFF/MCP.
* La lecture des conversations et messages après révocation des droits.
* La distinction entre visibilité administrative et utilisation effective.

Ne modifie pas les droits légitimes d’administration du LMC.

Chantier 3 — Architecture des connecteurs

Le LMC doit être l’unique source de vérité des connecteurs.

Le comportement attendu est :

* Création et administration des connecteurs exclusivement dans le LMC.
* Tous les connecteurs supportés du projet sont affichés dans Engineering Companion, et pas uniquement le premier de chaque type.
* Identification par référence stable du connecteur LMC, pas uniquement par type/URL.
* Paramètres hérités du LMC non modifiables depuis Engineering Companion.
* Seule la configuration personnelle du PAT et sa validité sont modifiables.
* Aucun connecteur indépendant créé ou administré depuis Engineering Companion.
* Résolution dynamique des credentials personnels.
* Prise en compte des ajouts, modifications et suppressions côté LMC.
* Isolation GitLab exacte par projet.
* Retrait de vault_secret_ref du contrat inter-service d’intégration, après vérification de ses consommateurs.

Prévois une stratégie de traitement des connecteurs historiques sans suppression automatique ni perte de PAT légitimes. Identifie notamment la provenance du connecteur inconnu observé dans mon projet.

L’isolation fine Jira reste reportée.

Intégration et méthode

Ces corrections doivent être prises en compte aussi bien dans les composants destinés à la préproduction que dans notre dernière version cumulative de l’intégration LMC/Engineering Companion. Nous ne devons pas conserver des défauts historiques dans notre nouvelle architecture.

Tu peux avancer sur les corrections locales indépendantes du diagnostic JWT, dans des workspaces isolés, en préservant les baselines qualifiées et les travaux précédents.

Réutilise les mécanismes existants, sans introduire de complexité architecturale inutile.

Exécute les tests ciblés et de non-régression nécessaires. Ne relance pas systématiquement toutes les campagnes précédentes.

Aucun push, commit, déploiement, changement Kubernetes, mutation Vault ou configuration Orq distante sans mon autorisation. Ne déploie pas notre nouveau LMC complet.

Conserve les mécanismes de rollback BFF/MCP et réévalue le maintien du service actuel en préproduction si le blocage persiste.

Mets à jour la documentation et la mémoire projet.

Nous reprendrons MCP-Q puis AGENT-Q après résolution de ces problèmes et validation des prérequis réels.