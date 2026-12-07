Changement de décision architecturale : nous abandonnons entièrement le provisioning des ressources Prompts dans Orq.

Nous souhaitons conserver le fonctionnement effectif du Mock LMC : utiliser directement le contenu des fichiers Markdown lors du provisioning des Agents, dans leurs instructions et system_prompt selon le contrat Orq.

En conséquence :

* Aucun provisioning de ressource Prompt dans Orq.
* Aucun Child Workflow Prompts.
* Aucune table, migration Alembic, gateway, API ou mapping dédié aux Prompts.
* Aucun éditeur ou système de versionnement spécifique aux Prompts.
* Conservation des trois Markdown centralement gouvernés : Engineering Companion, Jira Specialist et GitLab Specialist.
* Le contenu utilisé doit être figé dans le snapshot de provisioning Agents afin de garantir une exécution déterministe et une reprise cohérente.

Actualise la roadmap, les décisions architecturales et la mémoire projet. Archive l’analyse Prompts sans implémenter son plan.

Nous passons directement au chantier Agents depuis la baseline qualifiée MOD-Q3 : lcc-models-list-equivalence-correction.

Commence par analyser précisément l’implémentation du Mock LMC concernant :

* Les Agents spécialistes Jira et GitLab.
* Les orchestrateurs personnels par utilisateur et par projet.
* L’organisation des Agents dans les folders Orq.
* Les versions d’orchestrateurs épinglées par modèle autorisé.
* La sélection des modèles et la continuité conversationnelle.
* Les relations entre orchestrateurs et spécialistes.
* L’injection des instructions Markdown.
* Le référencement et l’attachement des connecteurs existants.
* Le CREATE/UPDATE/REUSE des Agents et la publication de leurs versions.
* Les incohérences d’instructions et de noms d’outils déjà identifiées pendant l’analyse Prompts.

Propose une architecture fidèle au Mock et compatible avec notre architecture Temporal Parent/Child, nos configurations Models appliquées et nos mécanismes existants d’autorisation, de persistance et d’idempotence.

Privilégie la simplicité et la réutilisation de l’existant. Justifie chaque écart avec le Mock.

Présente-moi les arbitrages nécessaires et un plan d’implémentation en quelques grandes étapes cohérentes.

Travaille dans un nouveau workspace cumulatif isolé. Analyse uniquement pour l’instant, sans implémentation ni mutation distante.

Ne commence pas Skills/EAL. Ne modifie pas les connecteurs Jira/GitLab existants ni les composants déjà qualifiés.