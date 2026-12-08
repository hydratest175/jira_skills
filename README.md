Avant toute modification Vault, je souhaite compléter ton diagnostic avec plusieurs informations importantes.

Avant nos modifications BFF et MCP en préproduction, Engineering Companion fonctionnait correctement lorsque je posais des questions GitLab. Depuis nos déploiements, ce n’est plus le cas.

Cependant, j’avais déjà observé les incohérences suivantes avant nos modifications.

Architecture des connecteurs

Depuis les récents changements d’architecture, tous les connecteurs sont exclusivement créés dans le LMC, au niveau du projet.

Le Project Manager renseigne le backend, l’endpoint, la sensibilité, l’access token, la validity date, le delivery stage et le production branch pattern.

Dans Engineering Companion, l’utilisateur doit retrouver les connecteurs associés au projet sélectionné. Il ne peut plus créer de connecteur directement. Via Edit, il doit uniquement pouvoir renseigner son PAT personnel, les paramètres hérités du LMC restant verrouillés.

Or, dans mon projet test_ibr :

* Deux connecteurs existent dans le LMC.
* Je ne retrouve pas ces deux connecteurs dans Engineering Companion.
* Engineering Companion affiche un connecteur GitLab dont je ne connais pas la provenance, avec une expiration au 03/01/2027.
* Ce connecteur apparaît uniquement dans ce projet.
* Malgré cette incohérence, les requêtes GitLab fonctionnaient avant nos modifications.

Autorisations Super Admin

Je suis Super Admin du LMC préproduction. Il semble que je puisse sélectionner dans Engineering Companion des projets auxquels je n’appartiens pas nécessairement et pour lesquels je ne dispose potentiellement pas du Product Access Engineering Companion.

Ce comportement existait également avant nos modifications.

Travail demandé

1. Priorité : identifier la cause exacte de la régression actuelle. Compare le chemin d’exécution avant et après nos changements BFF/MCP et identifie l’étape précise du rejet.
2. Vérifie ta piste JWT/JWKS/audience. Détermine pourquoi l’ancienne configuration fonctionnait et pourquoi la nouvelle ne fonctionne plus. Distingue une incompatibilité de configuration préexistante désormais révélée d’une régression introduite par notre code.
3. Vérifie si le rejet intervient avant ou après la résolution du projet, la récupération de la politique BFF, la découverte des connecteurs et la résolution du PAT personnel.
4. Analyse l’architecture réelle des connecteurs LMC/Engineering Companion : création, découverte, synchronisation, mapping, stockage Vault, PAT personnel, filtrage et données historiques. Vérifie si le fonctionnement attendu décrit ci-dessus est réellement implémenté.
5. Analyse les droits Super Admin, notamment la distinction entre visibilité administrative, membership, Product Access et autorisation effective d’utiliser Engineering Companion.
6. Pour chaque anomalie identifiée, vérifie également si elle existe dans notre dernière version cumulative du LMC et de l’intégration Engineering Companion. Les défauts historiques hérités devront aussi être corrigés dans notre nouvelle version.
7. Détermine si les modifications Vault proposées sont réellement nécessaires. Si oui, justifie-les, vérifie le contrat de confiance OIDC, les audiences légitimes et prépare la restauration des valeurs précédentes.

Pour l’instant, investigation en lecture seule. Aucun changement Vault, aucune mutation distante, aucun push, aucun déploiement et aucun affaiblissement des contrôles de sécurité.

Ne relance pas les campagnes précédentes. Réutilise les preuves disponibles.

Si tu as besoin de commandes kubectl ou de manipulations manuelles, donne-les-moi précisément, sans exposition de secrets.

Évalue également si un rollback temporaire est nécessaire pour rétablir le service.

Actualise la mémoire projet et présente la cause racine de la régression si elle est démontrée, les anomalies indépendantes, les corrections nécessaires et leur ordre d’implémentation.