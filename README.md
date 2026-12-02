Le nouveau parcours nominal échoue pratiquement au même endroit que le précédent. Ce n’est pas acceptable de devoir systématiquement utiliser Repair pour terminer un provisioning normal.

Analyse en profondeur la cause racine de BUDGET_READ_RETRYABLE à partir du code, des logs, des historiques Temporal et des preuves de cette qualification.

Je veux notamment comprendre :

* Pourquoi deux budgets distants sont créés mais aucun mapping local n’est persisté.
* Pourquoi le troisième Budget n’est jamais créé.
* Pourquoi une erreur de lecture retryable conduit à UNKNOWN_OUTCOME.
* Si les résultats sont persistés individuellement ou seulement à la fin du batch.
* Si le tunnel, les timeouts, la stratégie de retry ou notre implémentation sont réellement responsables.

Compare également ce comportement avec le Mock LMC.

Distingue les retries de lecture, qui peuvent être bornés et sûrs, des retries de mutation, qui restent interdits après un résultat incertain.

Identifie la cause exacte et propose une correction durable, simple et proportionnée. Ne rajoute pas une nouvelle couche de récupération pour masquer le problème initial.

Préserve le projet échoué et ses preuves. Aucun Repair, reset DB ou nouvelle mutation distante pour l’instant.

Présente-moi ton diagnostic et ta recommandation avant implémentation. Aucun nouveau chantier fonctionnel.