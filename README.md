La clé Product temporaire, le verrou individuel par utilisateur et la gestion des erreurs sont validés.

Si Orq autorise plusieurs clés Product simultanées, utilise un nom unique pour chaque exécution, supprime uniquement la clé créée par cette exécution et retire le verrou PostgreSQL global ainsi que le nettoyage des clés par nom.

Conserve l’expiration actuelle et le verrou individuel par utilisateur.

Si une limitation réelle de l’API Orq empêche cette simplification, explique-la.

Présente uniquement le code modifié, sans lancer de nouveau test.