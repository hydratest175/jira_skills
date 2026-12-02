Je valide ton diagnostic et les corrections proposées. Implémente-les directement dans une nouvelle étape isolée.

* Corrige le parser Budget conformément aux réponses réelles d’Orq et au comportement du SDK utilisé par le Mock. Valide strictement les données métier essentielles, mais accepte les champs optionnels, absents lorsqu’ils ne sont pas nécessaires, ou supplémentaires.
* Conserve les codes d’erreur précis et sanitizés pour faciliter les futurs diagnostics.
* Autorise jusqu’à trois tentatives bornées pour les lectures transitoires GET/LIST. Privilégie un retry limité aux lectures plutôt qu’un retry global de l’Activity mutative.
* Garantis qu’aucune mutation POST/PATCH n’est rejouée après réservation ou résultat incertain, y compris après crash ou redelivery Temporal.
* Aligne correctement les timeouts HTTP, Activity et Workflow.
* Préserve la persistance individuelle des résultats et toutes les garanties existantes.

Teste impérativement le véritable Gateway HTTPX utilisé par le runtime, avec des réponses représentatives d’Orq réel. Ne te limite pas au SDK ou au Fake Orq.

Ajoute les tests de non-régression correspondant aux erreurs réellement rencontrées, ainsi que les tests de replay Temporal nécessaires.

Une fois les corrections validées, prépare et enchaîne directement une nouvelle qualification nominale depuis un nouveau projet LMC, dans le périmètre de test autorisé.

Préserve les précédents projets et leurs preuves. Aucun Repair pendant le nouveau parcours nominal, aucun reset DB, aucun doublon.

Ne crée aucune abstraction, table ou migration supplémentaire sauf nécessité démontrée.

Actualise la mémoire projet. Aucun nouveau chantier fonctionnel.