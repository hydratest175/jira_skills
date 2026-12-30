L’implémentation du client et du worker Temporal est validée.

Simplifie les validations personnalisées ajoutées dans config.py : conserve uniquement les garanties essentielles sur les paramètres requis, le timeout et la configuration TLS.

Effectue ensuite un seul test réel : exécute un workflow temporaire minimal sur Temporal préprod en utilisant notre client et notre worker, avec une task queue de test distincte.

Ne conserve aucun workflow fictif dans le code, ne modifie pas l’infrastructure et ne réexécute pas les validations précédentes.

Communique le résultat du workflow et les éventuelles erreurs rencontrées.