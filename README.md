L'analyse du code M5 a identifié le blocage autour de
temporary_identity_api_key() et de la validation du scope
de la clé API Orq.

Fournis uniquement :

1. La fonction temporary_identity_api_key() complète
   dans services/orq_identity_resources.py.

2. La fonction exacte qui lève :
   "Orq API key is not scoped to the expected project"

3. Le diff de orq_identity_resources.py entre le commit
   M4 661baa9 et l'implémentation M5 actuelle.

4. Le traceback exact de l'erreur et les champs non
   sensibles utilisés pour comparer le projet attendu
   au scope de la clé retournée par Orq.

5. Le mécanisme de gestion des clés API utilisé dans
   l'ancienne implémentation qualifiée des agents.

Ne divulgue aucune clé API ni aucun secret.
Ne modifie aucun code.
Ne retranscris pas les autres fichiers.