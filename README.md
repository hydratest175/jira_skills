BUD-7, BUD-8 et BUD-9 validées.

Enchaîne directement BUD-Q dans une nouvelle étape isolée, conformément au plan de qualification préparé.

Commence par la qualification intégrée avec Fake Orq, puis poursuis automatiquement avec Orq réel si les résultats sont satisfaisants.

Je t’autorise à créer et modifier les ressources exclusivement dédiées à cette qualification en préproduction.

Critères d’acceptation :

* Chaînage automatique Project → Identity → Budget depuis un seul APPLY.
* Création et mise à jour réelles des Budgets projet et Identity.
* Idempotence : aucun doublon ni mutation inutile.
* Une Identity commune à plusieurs projets conserve un seul Budget global.
* Autorisations et récupération après erreur correctement appliquées.
* Application simultanée des limites projet et Identity au runtime, avec des tests bornés démontrant indépendamment chaque limite.

Utilise les contrats BUD-Q0 déjà qualifiés et les mécanismes existants. Ne modifie aucune ressource distante hors qualification et aucun DELETE Budget.

Si le tunnel Temporal est nécessaire, donne-moi les commandes à exécuter manuellement.

Aucune modification d’infrastructure, opération Git ou déploiement LMC en préproduction.

Documente les résultats réellement observés, actualise la mémoire projet et arrête-toi après BUD-Q. Ne commence pas encore les modèles.