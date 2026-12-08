J’ai inspecté les Request Headers de la requête /api/projects dans Engineering Companion WIP préproduction.

Aucun header Authorization n’est présent. L’authentification navigateur repose sur le cookie de session OAuth.

Identifie la procédure officielle permettant d’obtenir un access token utilisateur valide pour qualifier notre route BFF, en étudiant le mécanisme d’authentification existant.

Si une qualification via la session navigateur existante est possible, privilégie cette solution pour les tests compatibles.

Donne-moi les commandes ou manipulations exactes à effectuer, sans modifier l’authentification, l’infrastructure ou exposer de credentials.