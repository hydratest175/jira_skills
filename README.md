Le scénario T4 échoue toujours malgré ta précédente correction.

J’ai modifié le montant, la période et le RPM du Project Budget, sauvegardé la configuration locale puis cliqué sur APPLY.

L’UI continue d’afficher la génération 3 en SUCCEEDED, qui correspond à l’ancienne opération. Le budget reste CHANGES_PENDING avec une version synchronisée obsolète. L’interface affiche également “Submitting one global Orq provisioning request…”.

Je ne veux plus enchaîner les corrections ponctuelles suivies de tests manuels infructueux.

1. Identifier la véritable cause

Retrace mon dernier APPLY de bout en bout :

* Gestion du clic et état React.
* Détection des modifications sauvegardées.
* État dirty du formulaire.
* Génération et persistance de l’Idempotency Key.
* Réutilisation éventuelle d’une ancienne intention terminale.
* Émission effective du POST APPLY.
* Réception backend et réponse HTTP.
* Comparaison des snapshots désirés et appliqués.
* Déduplication du Parent.
* Création éventuelle d’une nouvelle génération.
* Outbox et livraison Temporal.

Détermine précisément pourquoi aucune nouvelle opération n’est visible malgré la configuration CHANGES_PENDING.

Ne présume pas que la précédente correction du formulaire a résolu le problème.

2. Corriger le mécanisme générique

Le mécanisme Save puis APPLY doit fonctionner uniformément pour toutes les modifications :

* Project Budget.
* Identity Budget.
* Ajout ou modification de Model.
* Ajout d’utilisateur.

Une configuration sauvegardée et différente de l’état appliqué doit permettre une nouvelle intention de provisioning.

Une ancienne opération SUCCEEDED ne doit jamais bloquer une nouvelle intention valide ni être présentée comme le résultat de celle-ci.

Préserve l’idempotence HTTP : retransmettre une même intention doit retrouver son opération exacte, tandis qu’une nouvelle intention doit utiliser une nouvelle clé.

3. Corriger la visibilité dans l’UI

Distingue clairement :

* Le résultat du dernier provisioning terminé.
* Les modifications locales en attente.
* La soumission d’un nouvel APPLY.
* L’opération actuellement exécutée.
* Un éventuel échec de soumission.

Ne laisse pas indéfiniment l’interface dans l’état Submitting.

Le Project Manager doit comprendre immédiatement si sa nouvelle configuration a réellement été appliquée dans Orq.

4. Qualification avant mon prochain test

Reproduis réellement le parcours frontend/backend complet : projet provisionné, opération SUCCEEDED, modification du budget, Save, puis APPLY.

Ne te limite pas à des tests unitaires du formulaire ou du backend indépendamment.

Vérifie notamment :

* Montants équivalents représentés différemment, par exemple 90 et 90.00.
* Modification du montant seul.
* Modification du RPM seul.
* Modification de la période seule.
* Modification simultanée des trois paramètres.
* Nouvelle intention après une opération terminale.
* Réponse HTTP perdue.
* APPLY successifs.
* Rechargement de la page.
* Déclenchement effectif du plan BUDGET_ONLY.

Vérifie également les mécanismes communs utilisés par les Models et les Users pour éviter que les prochains scénarios de qualification échouent pour les mêmes raisons.

5. Résultat attendu

Je veux conserver lmc_test_7 et toutes ses ressources existantes.

Le prochain APPLY doit mettre à jour le Project Budget existant dans Orq, conserver son ID et synchroniser les nouvelles valeurs.

Aucune mutation inutile des Identities, Models ou Agents.

Préserve la baseline fonctionnelle 0038 et les qualifications déjà acquises.

Corrige les défauts dans la baseline cumulative de qualification actuelle, sans refactoring inutile.

Aucune mutation Orq distante sans autorisation, aucun Git, aucun déploiement et aucun nouveau chantier.

Mets à jour la mémoire projet et ne me demande de refaire un test réel qu’après avoir démontré le fonctionnement complet du parcours Save → APPLY → BUDGET_ONLY.