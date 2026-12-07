Je valide globalement l’analyse Agents, avec quelques modifications architecturales.

Architecture Agents

* Deux spécialistes personnels Jira/GitLab par utilisateur et par projet.
* Un orchestrateur personnel sous une clé stable.
* Une version publiée de l’orchestrateur par modèle autorisé et appliqué.
* Les spécialistes sont communs aux différentes variantes de l’orchestrateur.
* Injection directe des trois Markdown dans les Agents.
* Aucun provisioning de ressources Prompts.

Spécialistes et versionnement

Je ne souhaite pas introduire de spécialistes immuables par release ni multiplier les Agents pour garantir une reproductibilité historique absolue.

Privilégie des clés stables et CREATE/UPDATE/REUSE pour les spécialistes, conformément au Mock.

Qualifie réellement la limitation concernant child-key@version dans team_of_agents et documente les conséquences de l’utilisation du spécialiste latest. Si cette limitation constitue un véritable blocage pour notre besoin, expose-le avant toute implémentation.

Conserve les versions natives Orq pour les orchestrateurs.

Modèles et continuité conversationnelle

Conserve le comportement exact du Mock concernant le modèle par défaut effectif des spécialistes. Clarifie la distinction entre préférence utilisateur et sélection ponctuelle du modèle de l’orchestrateur.

Le changement de modèle ne doit pas nécessiter de reprovisionner les Agents.

Ne crée pas systématiquement un nouveau namespace conversationnel lors d’un changement de version ou de release. Qualifie la réutilisation de previous_response_id et les alternatives permettant de préserver le contexte de la conversation.

Aucune perte silencieuse de contexte.

Temporal et persistance

Je valide le cinquième Child AGENTS après Models, avec réutilisation du Worker, de la Task Queue Project et du Dispatcher existants.

Le snapshot doit figer les intentions, les utilisateurs éligibles et les Markdown. Les références Orq nécessaires aux Agents doivent être résolues depuis les résultats effectivement appliqués du Child Models, notamment lors du premier provisioning global.

Réutilise les mécanismes existants de persistance, concurrence, idempotence et récupération.

En cas d’échec de publication, ne promeus pas une nouvelle configuration partielle. Vérifie néanmoins que la configuration précédente reste cohérente et autorisée avant de la maintenir active.

Connecteurs et Markdown

Les connecteurs Jira/GitLab existants doivent rester inchangés.

Qualifie la résolution dynamique des credentials, le credential bridge, la propagation du LMC Project ID, l’identité utilisateur et allowed_url_paths.

Aligne les Markdown sur les outils réellement disponibles. Corrige les incohérences identifiées et analyse l’overlay de sécurité sans affaiblir les protections existantes.

Ne commence pas Skills/EAL.

Prochaine étape

Commence AGENT-Q0 : qualification du contrat Orq réel.

Vérifie notamment :

* LIST/GET/CREATE/UPDATE des Agents.
* Publication et immutabilité des versions.
* Stabilité des ID et clés.
* Invocation par agent/key@version.
* Team of agents et référencement des spécialistes.
* Folders et outils MCP.
* Sélection effective du modèle.
* Continuité conversationnelle entre versions.
* Formats réels des réponses API et normalisations.

Commence par les vérifications statiques et le preflight en lecture seule. Demande mon autorisation avant toute mutation ou invocation réelle.

Travaille dans un nouveau workspace cumulatif isolé. Préserve la baseline MOD-Q3. Aucun changement Git, infrastructure ou déploiement préproduction.

Ne commence pas encore AGENT-1/2.

Actualise la documentation et la mémoire projet.