J’ai effectué une vérification manuelle de l’UI INT-6. Visuellement, l’interface est conforme à mes attentes. Je valide donc son rendu visuel, mais pas encore l’intégralité de son fonctionnement.

Deux remarques concernant les LLMs :

* La configuration de la clé API n’est pas accessible, ce qui semble être une restriction volontaire liée à Vault.
* Je ne retrouve pas la possibilité de sélectionner le modèle par défaut du projet. Vérifie s’il s’agit d’une régression par rapport à notre baseline validée et corrige-la si nécessaire.

La priorité est maintenant de retrouver un parcours nominal complet de provisioning depuis le LMC local : création d’un projet, configuration des ressources, déclenchement du provisioning et vérification des ressources effectivement créées dans Orq.ai, comme nous le faisions auparavant.

Identifie les prérequis et les éventuels blocages restants pour réaliser ce test réel. Ne contourne pas les protections Vault ou Temporal.

Concentre-toi sur ce parcours nominal, sans élargir le périmètre ni introduire de complexité supplémentaire. Aucun push, MR ou déploiement en préproduction.