Je souhaite mettre à jour Software Companion vers sa dernière version afin d’avoir accès à GPT-6.

Pour rappel, j’utilise Software Companion directement depuis le Dev Container de LEA_Workspace, et non depuis Dev1. Ma version actuelle d’OpenCode est 1.18.29 et mon .devcontainer/Dockerfile référence une image software-companion-pulsar avec un digest SHA256 fixe.

Je veux que tu prennes en charge toutes les étapes nécessaires à la mise à jour :

* Analyse l’installation actuelle et la configuration du Dev Container.
* Utilise exclusivement le registre Docker déjà référencé dans mon Dockerfile pour récupérer la dernière version de Software Companion.
* Identifie le nouveau digest SHA256 et vérifie la compatibilité de la nouvelle image.
* Vérifie la persistance de mes données et effectue les sauvegardes nécessaires.
* Actualise le Dockerfile et les éventuels fichiers de configuration nécessaires.
* Effectue toutes les vérifications possibles avant le rebuild.

Contraintes impératives :

* Conserver mon mode de lancement actuel depuis le Dev Container.
* Conserver le registre Docker actuellement utilisé.
* Préserver mes historiques de conversations, configurations, authentifications, montages et accès.
* Ne modifier aucun code applicatif ni aucune ressource Kubernetes.
* Ne pas impacter les autres conteneurs Docker.
* Prévoir une procédure de rollback.

Tu es autorisé à effectuer toutes les opérations nécessaires dans ce périmètre, à l’exception du rebuild du Dev Container, que je réaliserai moi-même.

Sois entièrement autonome jusqu’à cette étape. Lorsque tout sera prêt, je ne dois plus avoir qu’à effectuer le rebuild pour bénéficier de la nouvelle version de Software Companion.

Indique-moi alors les commandes permettant de vérifier que la mise à jour a réussi et que GPT-6 est disponible.