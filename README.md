Avant d’autoriser la modification de MCP_OIDC_AUDIENCE, je souhaite une analyse d’impact ciblée, exclusivement en lecture seule.

1. Analyse d’impact

* Identifier tous les consommateurs du secret Vault uc/lea-alm-mcp/oidc et de la variable MCP_OIDC_AUDIENCE. Vérifier si d’autres applications, environnements ou déploiements utilisent cette configuration.
* Identifier le rôle des trois audiences existantes, notamment pour les deux versions d’Engineering Companion.
* Confirmer que l’ajout d’une quatrième audience est supporté par le parser et le vérificateur JWT actuels, sans modifier le comportement des audiences existantesj ni.
* Confirmer que l’access token transmis par le BFF est légitimement destiné au flux MCP. Ne pas élargir la confiance OIDC uniquement pour résoudre le 401. Vérifier si une audience MCP dédiée ou un token exchange serait plus conforme à l’architecture existante.
* Analyser les conséquences sur l’authentification, les autorisations utilisateur/Project, les connecteurs et les autres consommateurs du MCP.
* Comparer avec l’ancien MCP fonctionnel pour expliquer pourquoi les appels fonctionnaient avant nos modifications.

2. Vérification réelle des capacités de rollback Vault

Ne présume pas que notre environnement Vault supporte la restauration des anciennes versions.

* Identifier le produit et la version réellement déployés en préproduction.
* Identifier le moteur de secrets effectivement utilisé par le mount et le chemin concernés : KV v1 ou KV v2.
* Vérifier que le versionnement est actif, que les anciennes versions sont conservées et que la version actuelle restera récupérable après modification.
* Vérifier nos permissions effectives de lecture des anciennes versions et de restauration.
* Identifier la procédure exacte de restauration disponible dans notre environnement, depuis l’UI Vault ou via un mécanisme approuvé.
* Vérifier qu’une restauration complète du secret ne risque pas d’écraser d’autres modifications concurrentes.

3. Plan de secours indépendant du versionnement

Même si le rollback natif est disponible, préparer une méthode alternative :

* Sauvegarde sécurisée et exacte de la valeur actuelle de MCP_OIDC_AUDIENCE avant modification, dans un emplacement approuvé.
* Conservation de son format et de toutes les audiences existantes.
* Empreinte SHA-256 permettant de confirmer la restauration exacte.
* Procédure permettant de restaurer uniquement cette variable sans écraser les autres champs du secret.
* Synchronisation Kubernetes, redémarrage MCP et vérification de la configuration effective après restauration.

Aucune sauvegarde en clair dans Git, les logs, la documentation ou la mémoire projet. Une empreinte seule ne constitue pas un backup restaurable.

4. Qualification

Préparer les tests positifs et négatifs minimaux pour confirmer l’absence de régression et d’élargissement non souhaité des accès.

Si des vérifications Kubernetes ou Vault sont nécessaires et que tu ne peux pas les effectuer, donne-moi les commandes exactes à exécuter depuis mon DevEnv ou les manipulations dans l’UI.

Ne modifie rien dans Vault, Keycloak, Kubernetes, Orq ou les repositories pendant cette analyse. N’affiche aucun secret ni token. Ne relance pas les campagnes précédentes.

Je veux un verdict GO/NO-GO argumenté, les risques résiduels, le périmètre exact des composants impactés et deux procédures de rollback réalisables.

Aucune modification de configuration ne sera autorisée tant que nous n’aurons pas confirmé notre capacité réelle à revenir à l’état précédent.