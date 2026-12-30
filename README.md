La revue valide les corrections d'adoption, d'UPDATE, de scope et de persistance.

Dernière réserve concernant la compensation Budget :

- Ne restaure le budget après un échec de suppression que si le projet Orq existe réellement et que son budget est absent.
- Vérifie si la suppression native du projet nécessite effectivement la suppression préalable du budget. Si ce comportement n'est pas qualifié, indique-le explicitement.
- Évite les mécanismes de retry redondants avec Temporal.

Ne réalise aucune refonte supplémentaire.

Redéploie ensuite le LMC local, applique la migration et démarre le worker ainsi que le tunnel.

Laisse-moi réaliser la qualification fonctionnelle.