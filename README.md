Je valide les résultats partiels d’AGENT-Q0.

Nous conservons les décisions architecturales suivantes :

* Deux spécialistes personnels Jira/GitLab et un orchestrateur personnel par utilisateur/projet.
* Clés stables pour les spécialistes avec CREATE/UPDATE/REUSE.
* Une version publiée de l’orchestrateur par modèle autorisé.
* Acceptation du comportement latest des spécialistes référencés dans team_of_agents.
* Aucun spécialiste immutable par release.
* Injection directe des Markdown, sans provisioning de ressources Prompts.

Avant AGENT-1/2, concentre-toi sur les deux sujets encore ouverts.

1. Continuité conversationnelle

Analyse précisément le fonctionnement actuel du backend Engineering Companion concernant la persistance des conversations, les thread IDs, previous_response_id et les appels Orq.

Je souhaite distinguer les limitations réelles d’Orq des éventuels problèmes introduits par notre protocole de qualification.

Les tests impliquant la suppression/recréation des mêmes clés Agents ne doivent pas être considérés comme une preuve définitive d’incompatibilité de la continuité conversationnelle.

Prépare une qualification ciblée avec des Agents neufs et des clés inédites, sans suppression ni recréation pendant les tests :

* Continuité entre deux messages sur la même version avec le previous_response_id correct.
* Continuité entre deux versions du même orchestrateur utilisant le même modèle.
* Continuité entre deux versions utilisant des modèles différents.
* Retour vers le modèle initial.
* Si nécessaire, analyse de la réutilisation explicite de l’historique conversationnel déjà disponible dans Engineering Companion.

Notre exigence métier reste la conservation du contexte lors d’un changement de modèle, sans reprovisionner les Agents et sans perte silencieuse de conversation.

Ne développe pas de nouveau système de mémoire conversationnelle si les mécanismes existants permettent de répondre au besoin.

2. Connecteurs MCP

Analyse précisément le fonctionnement existant du credential bridge LMC/SDA/MCP et la récupération des credentials Jira/GitLab depuis Vault.

Identifie ce qui est déjà opérationnel et ce qui doit réellement être adapté concernant :

* La propagation du LMC Project ID.
* L’identité utilisateur.
* La résolution dynamique des credentials.
* L’application de allowed_url_paths.
* L’isolation entre utilisateurs et projets.

Ne réimplémente pas ce qui existe déjà et ne modifie pas les connecteurs pour l’instant.

Prépare un protocole de qualification ciblé permettant de valider ces éléments.

Règles

Ne relance pas les qualifications Agents déjà réussies.

Préserve les preuves AGENT-Q0 et MOD-Q3. Travaille dans un nouveau workspace cumulatif isolé si nécessaire.

Commence par l’analyse locale et la préparation des tests. Demande mon autorisation avant les mutations Orq, invocations LLM ou appels MCP réels.

Aucune modification Git, infrastructure ou déploiement préproduction.

Ne commence pas encore AGENT-1/2. Actualise la documentation et la mémoire projet.