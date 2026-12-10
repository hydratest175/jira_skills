Le provisioning complet a enfin fonctionné sur mon précédent projet. En revanche, ce nouveau test révèle un défaut de récupération après indisponibilité de Temporal.

Corrige ce problème de manière générique, et pas uniquement pour mon nouveau projet de test.

* La déduplication doit tenir compte à la fois du statut métier du Parent et du statut de livraison de son outbox.
* Un Parent PENDING dont l’outbox est définitivement FAILED ne doit pas être considéré comme une opération normalement réutilisable.
* Implémente une reprise sûre après TEMPORAL_START_ATTEMPTS_EXHAUSTED, en privilégiant la relivraison idempotente avec le même Workflow ID lorsque cela est possible.
* Si une nouvelle génération est nécessaire, préserve l’historique et démontre préalablement l’absence de workflow actif ou de mutation engagée.
* Distingue une indisponibilité avant démarrage d’un résultat inconnu après une tentative de démarrage.
* Vérifie que le runtime détecte automatiquement le retour de Temporal après une interruption de connexion.
* Vérifie que l’UI affiche clairement l’indisponibilité de Temporal et l’état réel de la livraison.

Challenge également notre mécanisme de déduplication pour tous les autres états d’échec de livraison, afin d’éviter de découvrir le même défaut sous un autre code d’erreur.

Qualifie les scénarios suivants :

* Temporal indisponible au démarrage du LMC.
* Temporal indisponible au moment du premier APPLY.
* Temporal redevenu disponible après épuisement des tentatives.
* Réponse de démarrage perdue alors que le workflow existe.
* Second APPLY après échec de livraison.
* Plusieurs APPLY concurrents.
* Redémarrage du runtime pendant une livraison.

Je veux pouvoir conserver mon nouveau projet, relancer le LMC et terminer son provisioning sans intervention manuelle en base.

Ne remets pas en question les mécanismes de provisioning Orq qui viennent enfin de fonctionner.

Préserve toutes nos contraintes précédentes, effectue les corrections et tests ciblés, puis mets à jour la mémoire projet. Aucune mutation distante sans autorisation.