Ton audit constitue une première base, mais je souhaite que tu approfondisses les propositions de simplification et que tu présentes une architecture cible concrète.

Prends en compte les décisions suivantes :

* LMC est l’unique source de vérité pour les projets.
* Apply et Retry doivent partager le même parcours de provisioning.
* Les budgets sont exclusivement définis au niveau du projet.
* Les préférences de modèles par utilisateur doivent disparaître. Seul un modèle par défaut au niveau du projet est nécessaire.

Challenge particulièrement la nécessité des workflows autonomes des enfants, des multiples outboxes, des tables d’opérations et de la duplication des états de provisioning. Étudie ce qui pourrait être centralisé dans le workflow Temporal parent en réutilisant les garanties natives de Temporal.

Je veux maintenant une vision concrète avant/après :

* Architecture actuelle et architecture cible simplifiée.
* Liste des tables conservées, fusionnées et supprimées.
* Nombre de tables avant et après simplification.
* Workflows, services, endpoints et configurations pouvant disparaître.
* Plan de refactoring ordonné selon les dépendances réelles.

Ne conserve pas une complexité uniquement parce qu’elle existe aujourd’hui. Justifie chaque mécanisme conservé par un besoin réel.

Concernant la suppression des budgets individuels, termine sa qualification, notamment la migration PostgreSQL, et identifie l’origine des échecs de tests.

N’implémente pas encore les autres refactorings. Attends ma validation. Le déprovisioning reste en pause.