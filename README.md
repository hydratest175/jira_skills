Voici mon dernier parcours fonctionnel :

1. Création d'un modèle sans utilisateur éligible : enregistré dans le LMC, mais absent d'Orq.
2. Ajout d'un utilisateur éligible : Project, Identity et Model provisionnés correctement.
3. Retrait du dernier accès éligible : le projet Orq reste présent.
4. Suppression du dernier modèle : réussie, mais le projet Orq reste présent.

Deux points sont à traiter.

Premièrement, je souhaite que les configurations de modèles soient provisionnées dans Orq dès leur création dans le LMC, indépendamment de l'existence d'un projet Orq.

Vérifie si le contrat Orq permet cette indépendance tout en conservant une configuration propre à chaque projet LMC.

Deuxièmement, le retrait du dernier accès éligible doit toujours entraîner la suppression du projet Orq, conformément au comportement M1 déjà validé.

Identifie la cause exacte de cet échec :
- Historique Temporal DELETE.
- État des associations PostgreSQL et de la saga.
- Éventuelle dépendance entre Model et Project.
- Éventuelle erreur réseau ou fournisseur.

Ne supprime aucune ressource manuellement.
Ne modifie aucun code pour l'instant.

Présente les causes identifiées et les corrections minimales proposées avant implémentation.