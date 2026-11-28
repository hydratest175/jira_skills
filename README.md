Nous conservons notre architecture actuelle de gestion des Product API Keys temporaires.

La clé créée via la Management Key doit avoir les caractéristiques suivantes :

* Owner : Service Account.
* Project scope : uniquement le projet Orq concerné par le provisioning.
* Permissions : ALL, temporairement accepté en préproduction.

Le fonctionnement reste inchangé : création automatique de la clé, provisioning, puis suppression automatique de la clé.

Conserve tous les mécanismes existants de lifecycle, cleanup, récupération, sécurité et persistance.

Vérifie que ce scope permet bien de provisionner les Identities globales. En cas d’incompatibilité, documente le blocage sans élargir automatiquement le scope à All Projects.

J’ai déjà supprimé manuellement la clé globale Service Account créée précédemment pour notre test. Tu peux donc supprimer le fichier temporaire contenant son secret.

Reprends directement ID-Q2, exécute les tests nécessaires et actualise la mémoire projet.

Ne commence pas encore les Budgets.