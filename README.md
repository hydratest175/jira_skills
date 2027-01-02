Cause racine identifiée dans apply_orq_models().

Avec complete_saga=False et manage_saga=True,
Models récupère puis supprime prématurément la saga.

Ajoute complete_saga à la condition qui appelle
_complete_orq_operation() sur le chemin de succès.

Conserve la gestion des échecs existante.

Teste les trois cas :
- Models intermédiaire : saga conservée jusqu'à Agents.
- Models en échec : saga marquée en échec.
- Models autonome : aucun impact sur la saga projet.

Fournis le diff et les résultats des tests.
Aucune autre modification. Aucun commit M5.