Avant de poursuivre, j’ai besoin que tu clarifies précisément tes trois demandes.

1. Product Keys

L’exigence de limitation des Product Keys à un seul projet et d’expiration côté fournisseur est-elle :

* une contrainte technique imposée par Orq.ai ;
* une politique de sécurité obligatoire ;
* une décision architecturale que nous avons introduite pendant l’intégration ?

Retrouve l’origine exacte de cette exigence dans le code, la documentation et l’historique du projet.

Comment le repository historique parvenait-il à provisionner les Identities et les Agents ? Pourquoi ne pouvons-nous pas réutiliser ce mécanisme aujourd’hui ?

2. Cible de qualification

Concrètement, as-tu simplement besoin que je te fournisse le nom d’un Folder ou d’un Project Orq.ai en préproduction autorisé pour les tests ?

Explique-moi précisément ce que je dois te donner, ce que tu peux retrouver seul et quelles ressources tu comptes créer.

3. Credentials et accès

Le repository historique effectuait déjà un provisioning réel complet. Il disposait donc nécessairement des accès requis au moment de sa qualification.

Pourquoi ces accès ne seraient-ils plus utilisables aujourd’hui ?

Pour chaque dépendance (SSO/SDA, Orq, Vault, Temporal, fournisseur LLM), indique :

* comment le repository historique récupérait ses accès ;
* où se trouvent les références de configuration correspondantes ;
* pourquoi elles ne sont pas réutilisables dans INT-6 ;
* si leur indisponibilité ou leur expiration est confirmée ou simplement supposée ;
* quelle intervention précise est nécessaire de ma part, le cas échéant.

Ne me demande pas de fournir à nouveau des informations que tu peux retrouver toi-même dans le workspace. Ne lis ni n’affiche inutilement les valeurs secrètes.

Notre objectif reste exclusivement la restauration de la parité fonctionnelle avec le repository historique, tout en conservant les derniers commits de main.

Je veux des réponses factuelles, fondées sur le code et l’historique, pas de nouvelles exigences architecturales non justifiées. Ne lance aucune mutation distante pendant cette clarification.