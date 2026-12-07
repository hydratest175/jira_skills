Je valide ton diagnostic et le plan d’implémentation incrémental.

1. Diagnostic HTTP 400

Effectue le test discriminant minimal préparé, en reproduisant exactement la configuration du POC qui fonctionnait.

J’autorise cette campagne ciblée exclusivement sur les ressources jetables dédiées identifiées : un Project, un Model, un Agent, une Product Key temporaire, une invocation synthétique et leur nettoyage après vérification.

Capture le diagnostic HTTP exact de manière sécurisée, sans divulguer de credentials.

Si le test réussit, identifie ensuite précisément l’impact du model_id, de max_tokens et de temperature. Ne transforme pas les valeurs spécifiques au POC en paramètres obligatoires pour tous les modèles sans justification.

Si le problème persiste, documente-le sans recommencer une campagne complète.

2. Implémentation AGENT-1/2

Nous avons suffisamment d’éléments pour commencer l’implémentation.

Implémente maintenant, dans un nouveau workspace cumulatif isolé, toute la tranche Agents indépendante des blocages runtime :

* Persistance et mappings Agents/versions.
* Deux spécialistes personnels sous clés stables et un orchestrateur personnel par utilisateur/projet.
* Versions publiées de l’orchestrateur par modèle autorisé.
* Injection directe des trois Markdown.
* CREATE/UPDATE/REUSE.
* Snapshot durable et résolution des modèles effectivement appliqués.
* Cinquième Child Workflow AGENTS après Models.
* Réutilisation du Worker, de la Task Queue Project et du Dispatcher existants.
* Mécanismes existants d’idempotence, concurrence et récupération.
* Resolver runtime structurel et statuts explicites de continuité.

Conserve les gates d’activation réelle fermées et executionQualified=false.

Ne modifie pas le comportement actuel d’Engineering Companion tant que le nouveau runtime n’est pas qualifié.

3. MCP

Je valide le principe de propagation du LMC Project ID et de l’identité utilisateur.

Conserve les credentials personnels Vault et les connecteurs existants. Documente les modifications précises nécessaires au BFF et à la configuration Orq.

L’isolation Jira/GitLab et la propagation complète du contexte restent des critères bloquants avant activation réelle.

Ne modifie pas encore les serveurs MCP ni la configuration Orq partagée.

4. Règles

Regroupe AGENT-1 et AGENT-2 dans une seule tranche verticale cohérente.

Effectue les tests ciblés nécessaires avec des gateways et Activities fake, sans relancer les campagnes précédentes.

Aucune mutation distante en dehors du test discriminant explicitement autorisé. Aucune opération Git, modification d’infrastructure ou déploiement préproduction.

Préserve MOD-Q3 et toutes les preuves AGENT-Q0.

Actualise la documentation et la mémoire projet, puis présente les résultats de l’implémentation et les blocages restant à lever avant AGENT-Q.