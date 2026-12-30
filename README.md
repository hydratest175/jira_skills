Enregistre le M1 validé dans un commit local.

Implémente le provisioning des Identities dans notre workflow Temporal existant, après le provisioning du projet Orq.

Pour chaque utilisateur ayant accès à un produit nécessitant Orq :

* Si son Identity existe déjà, réutilise-la.
* Sinon, crée-la.

Ne supprime jamais les Identities Orq, même lorsque les utilisateurs perdent leurs accès ou sont retirés d’un projet.

Gère plusieurs utilisateurs et les ajouts successifs sans duplication.

Aucun budget, modèle, agent, folder ou changement d’UI à ce stade. Toute nouvelle table nécessite notre accord.

Présente uniquement les modifications et le code pour notre revue technique avant les tests fonctionnels.