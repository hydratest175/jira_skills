Décision validée : nous acceptons temporairement les Product API Keys Service Account avec permissions ALL et scope All Projects pour avancer en qualification.

Reprends exactement le contrat API fonctionnel du Mock LMC : POST /v2/api-keys avec uniquement le champ name.

Le fonctionnement doit rester :

* Création automatique de la clé temporaire via la Management Key.
* Utilisation pour provisionner les ressources nécessaires.
* Suppression automatique de la clé après utilisation, y compris en cas d’échec.

Conserve Temporal, les Sagas, les mappings, les leases, le cleanup durable, les contrôles d’autorisation, l’idempotence et la sécurité des secrets.

Ne supprime pas les protections existantes. Rends simplement ce profil de clé explicitement autorisé pour notre qualification, sans fallback implicite ni activation par défaut en production.

Reprends directement ID-Q2 et termine la qualification réelle des Identities. Ne perds plus de temps à investiguer les permissions Restricted ou le scope Single Project.

Actualise la mémoire projet et documente cette décision ainsi que la dette de sécurité associée.

Pour la suite du projet, le Mock LMC doit systématiquement servir de référence pour les contrats API avant d’introduire des contraintes supplémentaires.

Exécute les tests nécessaires. Ne commence pas encore les Budgets.