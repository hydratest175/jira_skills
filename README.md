L’interface Orq impose la sélection d’un projet lors de la création d’une Product API Key.

Cependant, la documentation officielle https://docs.orq.ai/ai-gateway/configuration/api-keys confirme que l’API REST permet une clé globale en omettant project_scope.

Elle utilise également les valeurs REST courtes permission_mode=“restricted” et access={“identity”:“read”}, contrairement aux enums longs envoyés précédemment.

Vérifie cette piste avec notre version déployée et le Mock, adapte la gateway si nécessaire, puis poursuis directement la qualification réelle du cycle de vie de la clé temporaire dans le périmètre autorisé.

Vérifie les permissions effectives avant utilisation et le nettoyage final. Aucun fallback ALL.

Reviens vers moi uniquement en cas de véritable blocage. Actualise la mémoire projet.