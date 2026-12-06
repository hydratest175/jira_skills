J’ai redémarré mon PC et les tests DNS fonctionnent désormais correctement aussi bien dans le DevEnv que dans le Dev Container.

Reprenons directement ORCH-Q depuis notre dernière version cumulative incluant la politique commune de retry réseau.

Réutilise notre procédure habituelle de qualification isolée et vérifie l’absence des anciennes ressources Orq via API.

Redonne-moi les commandes nécessaires pour établir le tunnel Temporal et démarrer le LMC.

L’objectif est de réussir le parcours nominal complet depuis l’UI :

* Création d’un projet.
* Ajout des deux utilisateurs IVVQ.
* Configuration des budgets.
* Un seul APPLY.
* Parent Workflow → Project → Identity → Budget.
* Vérification des ressources dans Orq, des mappings et de la suppression des clés temporaires.
* Vérification de l’idempotence.

Observe également les éventuels retries réseau.

Aucune modification de code, aucune investigation réseau supplémentaire, aucun test unitaire ni campagne de non-régression.

Prépare uniquement l’environnement nécessaire. Sois autonome et sollicite-moi uniquement pour les manipulations indispensables et l’autorisation des mutations distantes.

SDA reste hors périmètre.