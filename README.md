Le nouveau diagnostic est HTTP 400 INVALID_REQUEST_BODY
sur POST /v2/agents.

La lecture des agents fonctionne. Ne touche plus aux clés
API, à Temporal, aux retries ni à PostgreSQL.

Compare DesiredAgent.supplier_payload() dans
agent_configuration.py avec le payload POST Agents
réellement qualifié dans l'ancienne implémentation.

Vérifie également les trois templates YAML présents dans
documentation/template agents/.

Identifie précisément les différences de champs, de types
et de valeurs, notamment pour path, model, role,
instructions, system_prompt, settings.tools et
team_of_agents.

Récupère si disponible le détail de validation du HTTP 400,
sans exposer de secrets.

Corrige uniquement les incompatibilités démontrées en
réutilisant le contrat de création déjà qualifié.

Ajoute un test de conformité du payload, redéploie
localement et laisse-moi tester depuis l'UI.

Fournis uniquement :
- Les différences entre le payload actuel et celui qualifié.
- La cause exacte du HTTP 400, si elle est établie.
- Le diff de la correction.

Ne recrée pas l'architecture.
Ne commit pas M5.