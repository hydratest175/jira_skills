Décision finale : nous conservons l’architecture actuelle avec Vault pour le stockage persistant des credentials fournisseur. Nous considérons que les avantages justifient ce choix.

Corrige maintenant le défaut de cohérence Vault/PostgreSQL identifié dans MOD-1.

Privilégie une intention durable dans PostgreSQL avant l’écriture Vault, une identification fiable de l’ownership du secret et une reprise idempotente après interruption.

Réutilise autant que possible les mécanismes Vault existants dans le LMC, sans modifier le fonctionnement des connecteurs Jira et GitLab.

Je souhaite une correction simple et ciblée. Aucun nouveau Worker, Workflow, Dispatcher ou service indépendant de réconciliation, sauf nécessité technique démontrée.

Travaille dans un nouveau workspace cumulatif isolé. Effectue les tests ciblés nécessaires, notamment les interruptions entre les écritures Vault et PostgreSQL, la concurrence et la reprise.

Aucune modification de secrets réels, aucun provisioning réel, aucune modification d’infrastructure.

Actualise la documentation et la mémoire projet, puis prépare MOD-Q.