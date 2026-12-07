Petite correction concernant la convention Vault : je ne veux pas de dossiers intermédiaires projects et models.

Le chemin exact souhaité est :

uc/lmc_models_credentials/<project_uuid>/<model_uuid>/api_key

Lorsque j’ouvre lmc_models_credentials, je dois directement retrouver les UUID des projets. Lorsque j’ouvre un projet, je dois directement retrouver les UUID de ses modèles. Lorsque j’ouvre un modèle, je retrouve son secret api_key.

Conserve le mount Vault existant.

Implémente cette convention dans un nouveau workspace cumulatif isolé depuis lcc-models-draft-direct-credentials.

Adapte la création, la lecture, l’ownership, la réconciliation et le référencement des secrets. Préserve toutes les garanties Vault/PostgreSQL existantes et vérifie les permissions sur ce nouveau chemin.

Ne modifie pas les connecteurs Jira/GitLab.

Effectue uniquement les tests ciblés nécessaires.

Vérifie également en lecture seule l’absence des anciennes ressources Orq après mon nettoyage manuel.

Prépare ensuite MOD-Q2 sur une nouvelle base isolée, en conservant notre procédure habituelle de lancement. Effectue toi-même toutes les préparations accessibles et sollicite-moi uniquement lorsque nécessaire.

Aucune mutation distante ni provisioning réel sans mon autorisation.

Actualise la documentation et la mémoire projet.