Correction concernant les décisions métier du chantier Models :

* Aucun catalogue global de modèles.
* Reprendre le fonctionnement du Mock LMC : un onglet Models dans chaque projet, permettant au Project Manager de renseigner manuellement les configurations des modèles.
* Réutiliser les champs et le fonctionnement existants du Mock, sans inventer de nouvelles fonctionnalités.
* Une configuration Orq distincte par projet et par modèle, même lorsque le modèle fournisseur est identique. Cette séparation est volontaire pour le monitoring des coûts, tokens et requêtes par projet et par modèle.
* Tous les utilisateurs éligibles à Engineering Companion héritent des modèles configurés dans leur projet.
* Conserver la préférence utilisateur et préparer la compatibilité avec notre future architecture d’agents par modèle et de versions épinglées.
* Models devient le quatrième Child Workflow du Parent existant, sans nouveau Worker, Dispatcher ou chaînage externe.

Actualise ton analyse et ton planning en conséquence.

Identifie les véritables décisions restant à arbitrer, notamment la gestion des credentials fournisseur et le cycle de vie des configurations.

Ne commence pas encore l’implémentation. Privilégie la simplicité et la fidélité au Mock LMC.