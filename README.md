Avant de poursuivre, je ne souhaite pas modifier artificiellement la description du projet pour déclencher une nouvelle génération.

Dans le fonctionnement normal du LMC, un utilisateur doit pouvoir relancer un provisioning ayant échoué avant toute mutation distante, sans modifier sa configuration.

Analyse le mécanisme de déduplication actuel et réutilise, si possible, les mécanismes de retry/recovery existants du LMC. Permets une nouvelle génération à desired state identique lorsque l’échec avant mutation est démontré, avec les autorisations appropriées.

Conserve impérativement l’historique de la génération 1 et les protections contre les UNKNOWN_OUTCOME. Aucun reset DB ni réouverture d’une opération terminale.

Vérifie également les gateways Identity et Budget pour détecter d’éventuels guards qualification-only résiduels incompatibles avec le runtime normal. Ne supprime pas les protections de sécurité nécessaires.

Une fois ces corrections validées, poursuis la qualification réelle du parcours utilisateur Project → Identity → Budget depuis l’UI du LMC.

Résous de manière autonome les problèmes ordinaires rencontrés. Sollicite-moi uniquement si une intervention manuelle ou une véritable décision métier est nécessaire.

Documente les corrections et actualise la mémoire projet. Aucun nouveau chantier fonctionnel.