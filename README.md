Avant toute modification du code :

- Vérifie les timeouts réellement configurés sur le workflow Models et son activité, ainsi que l'état exact du run bloqué.
- Détermine si l'attente est réellement indéfinie ou si le workflow attend simplement son expiration.
- Rétablis la connectivité Vault/Temporal et vérifie si le workflow se termine naturellement.
- Si nécessaire, débloque uniquement le run concerné après avoir vérifié son état.

Si le problème est uniquement environnemental, ne modifie aucun code.

Si un défaut applicatif est confirmé dans la gestion des workflows bloqués, présente-moi la correction minimale avant de l'implémenter.

Ne modifie pas M5 ni les politiques de retry pour le moment.

Laisse ensuite l'environnement prêt pour que je reprenne mes tests depuis l'UI.