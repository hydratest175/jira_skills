J'ai redémarré mon PC et reconnecté mes VPN.

Un incident similaire de DNS intermittent avait déjà été résolu par un redémarrage début décembre, sans modification du code.

- Relance l'environnement LMC, le tunnel et le worker Temporal.
- Effectue 20 sondes réseau vers Orq depuis le conteneur du worker, avec la configuration actuelle.
- Compare les résultats avec ceux obtenus avant redémarrage.

Si la connectivité est stable, laisse l'environnement prêt pour que je reprenne mes tests fonctionnels depuis l'UI.

Ne modifie aucun code, aucune configuration et n'ajoute aucun mécanisme de retry.