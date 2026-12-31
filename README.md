Je souhaite ajuster les règles métier de M4 avant sa validation définitive.

1. Configuration indépendante du projet Orq

Il doit être possible d'ajouter, de modifier et de supprimer des configurations de modèles dans le LMC, même lorsqu'aucun projet Orq n'existe et qu'aucun utilisateur ne possède d'accès à un produit nécessitant Orq.

La configuration est conservée localement et les clés fournisseur dans Vault. Lorsque le projet devient éligible, les configurations existantes sont automatiquement provisionnées dans Orq.

2. Suppression des modèles

Je reviens sur la décision initiale de désactiver et conserver les modèles dans Orq.

Les configurations de modèles sont exclusivement propres à chaque projet LMC. Elles ne sont pas partagées entre projets.

Le bouton poubelle doit donc entraîner une suppression effective :
- Suppression de la configuration correspondante dans Orq, si elle existe.
- Suppression de son association et de sa configuration PostgreSQL.
- Suppression de son secret Vault dédié lorsqu'il n'est plus nécessaire.

Vérifie le contrat DELETE dans le SDK Orq avant l'implémentation. Si une limitation fournisseur existe, présente-la-moi avant d'introduire un contournement.

Ne confonds pas cette suppression volontaire avec le déprovisioning du projet Orq lors du retrait du dernier utilisateur éligible. Dans ce dernier cas, les configurations locales et leurs secrets Vault doivent être conservés pour permettre un futur reprovisioning.

3. Modèle par défaut

- Le premier modèle ajouté devient automatiquement le modèle par défaut.
- Un seul modèle par défaut par projet parmi les modèles configurés.
- Le modèle par défaut peut être changé.
- Un modèle non-default peut être supprimé à tout moment.
- Le modèle actuellement par défaut ne peut être supprimé que si aucun utilisateur ne possède d'accès à un produit nécessitant Orq.
- Si des modèles restent après sa suppression, maintenir un unique modèle par défaut.
- Si aucun modèle ne reste, aucun modèle par défaut.

Ces règles doivent être garanties côté backend et frontend.

4. Règles à retenir pour M5, sans les implémenter maintenant

- Aucun agent n'est créé lorsqu'aucun modèle n'est configuré.
- L'ajout du premier modèle déclenche le provisioning des agents pour tous les utilisateurs déjà éligibles.
- Chaque nouvel utilisateur éligible déclenche ensuite le provisioning de ses agents si au moins un modèle est configuré.
- Les agents nécessitent un modèle par défaut.

Contraintes :
- Réutiliser les mécanismes existants du LMC et le workflow Temporal.
- Garantir l'idempotence des opérations et la reprise après un échec.
- Ne pas introduire de mécanisme de gestion des modèles partagés puisqu'ils sont propres à chaque projet.
- Aucun refactoring hors périmètre ni surengineering.
- Ne pas modifier les comportements M0 à M3 déjà validés.
- Ne pas commencer M5.

Implémente les ajustements nécessaires, redéploie localement et laisse-moi reprendre la qualification depuis l'UI.

Ne commit pas M4 avant ma validation fonctionnelle.