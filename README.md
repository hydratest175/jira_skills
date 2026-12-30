Corrige la règle de cycle de vie du projet Orq.

Le projet Orq doit exister tant qu’au moins un utilisateur du projet LMC possède un accès à un produit nécessitant Orq.

Actuellement, seul Engineering Companion est concerné. La règle d’éligibilité doit rester simple et permettre l’ajout ultérieur d’autres produits, comme Test Companion.

Après modification des accès :

* Projet éligible : Create ou Reuse.
* Projet non éligible avec une ressource Orq existante : Delete.
* Projet non éligible sans ressource Orq : No-op.

La suppression Orq ne doit jamais entraîner la suppression du projet LMC ni affecter les autres produits.

Réutilise le workflow Temporal et la saga Orq existants. Aucune nouvelle table ni implémentation anticipée de Test Companion.

Présente les modifications pour notre revue avant les tests manuels.