Le diagnostic est désormais suffisamment précis.

Corrige la cause racine de l'incident M4 : la validation de la réponse Orq exige configuration.model_id alors que ce champ n'est pas retourné par le fournisseur.

Actions :

- Vérifie les contrats de réponse Orq et distingue les champs obligatoires des champs non retournés.
- Adapte la validation sans supprimer les garanties essentielles d'appartenance.
- Enregistre correctement le mapping PostgreSQL après confirmation de la création Orq.
- Permets la récupération idempotente d'un modèle déjà créé mais dont le mapping n'a pas été enregistré, uniquement lorsque son appartenance à la configuration LMC est démontrée.
- Corrige le rafraîchissement du statut Models après une modification d'accès, y compris lorsque les droits sont enregistrés mais que la réconciliation retourne 503.
- Utilise les données fraîchement rechargées pour les notifications de synchronisation.
- Vérifie l'absence effective du modèle dans la liste rechargée avant d'afficher une suppression réussie.

Ne modifie pas les workflows, les verrous, les retries ou l'architecture existante sans nécessité démontrée.

N'ajoute aucune table ni nouvelle saga.

Effectue les tests ciblés correspondant à ces anomalies, redéploie localement et laisse-moi reprendre la qualification depuis l'UI.

Ne commit pas M4.