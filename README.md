M3 est désormais validé fonctionnellement depuis l'UI.

Vérifie le diff M3 et commit les changements correspondants avec le message :
"Add M3 Orq project budget lifecycle"

Passe ensuite à M4 : gestion des modèles.

Objectifs :
- Configurer les modèles autorisés au niveau projet.
- Permettre de sélectionner un unique modèle par défaut parmi les modèles autorisés.
- Intégrer leur configuration et leur cycle de vie Orq au workflow Temporal existant.
- Permettre l'ajout, la modification et le retrait des modèles depuis une UI sobre, cohérente avec le LMC actuel.
- Garantir une reprise idempotente et la recréation correcte des ressources lors du reprovisioning du projet.

Analyse l'ancienne implémentation et les contrats Orq pour réutiliser les mécanismes déjà qualifiés, notamment la gestion des API keys associées aux modèles.

Réutilise au maximum les structures existantes du LMC.

Contraintes :
- Aucun modèle préféré ou configuré individuellement par utilisateur.
- Aucun provisioning d'agent à ce stade.
- Aucun changement des comportements M1, M2 et M3 validés.
- Aucune suppression de ressources globales ou partagées entre projets.
- Aucune modification SDA, Kubernetes ou CI/CD.
- Pas de surengineering.
- Toute décision architecturale significative doit être soumise à ma validation avant implémentation.

Implémente M4, puis présente les changements, la persistance, le cycle de vie et le parcours de qualification depuis l'UI.

Ne commit pas M4 avant ma validation fonctionnelle.