Le diagnostic est établi : l'activité Agents échoue
sur GET /v2/agents?limit=200&type=internal, avant
tout POST de création.

_load_targets() retourne correctement un utilisateur.
Le projet, l'Identity, le budget et le modèle par défaut
sont correctement récupérés.

Concentre-toi uniquement sur orq_agent_resources.py.

1. Obtiens le statut HTTP exact et le motif anonymisé
   du rejet de cette requête GET.

2. Compare list_agents(), activate() et get_agent()
   avec les appels réellement qualifiés dans l'ancienne
   implémentation Agents.

3. Corrige le contrat HTTP utilisé en réutilisant
   celui déjà qualifié.

4. Vérifie également que les contrats CREATE, PATCH
   et DELETE correspondent aux contrats déjà qualifiés,
   pour éviter une succession d'erreurs similaires.

5. Conserve dans les logs le statut HTTP et un motif
   d'erreur exploitable, sans aucune donnée sensible.

Ne transforme pas un échec de lecture en liste vide.
Préserve les contrôles d'appartenance des agents.

Ne modifie ni Temporal, ni PostgreSQL, ni l'architecture,
ni les autres ressources M1-M4.

Redéploie localement et laisse-moi reprendre mes tests.
Ne commit pas M5.

Fournis uniquement le diagnostic, le diff ciblé
et les résultats des tests.