Information supplémentaire : j’ai vérifié la configuration actuelle du MCP dans Orq Studio.

Le serveur mcp-test utilise :

* Type : HTTP
* URL : http://lea-alm-mcp-service.lea-alm-mcp/mcp
* Authentication : Static Headers
* Authorization : Bearer {{access_token}}

L’interface permet directement d’ajouter un nouveau header. Je peux donc ajouter manuellement :

X-LMC-Project-ID : {{lmc_project_id}}

Vérifie qu’il s’agit bien de la configuration attendue et indique-moi les éventuelles modifications supplémentaires nécessaires au niveau des Agents et de la propagation des variables via call_sub_agent.

Concernant MCP_LMC_API_BASE_URL, retrouve sa valeur exacte, son origine et l’endroit où elle doit être configurée. Vérifie l’accessibilité de la route BFF depuis le MCP préproduction, sachant que notre LMC modifié reste local.

Nous acceptons une interruption temporaire du MCP préproduction pendant notre fenêtre de test nocturne, à condition de disposer d’un rollback fiable.

L’isolation fine Jira par projet est reportée. Notre priorité actuelle est l’isolation GitLab, tout en conservant les protections Jira existantes.

Les fichiers de déploiement doivent rester inchangés. Le push sur main déclenche automatiquement le déploiement et je réaliserai personnellement les opérations Git.

Ne relance pas les tests déjà réussis. Avance de manière autonome et indique-moi précisément les dernières actions nécessaires avant mon push.

Aucune modification distante ou infrastructure de ta propre initiative.