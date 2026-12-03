Les corrections précédentes sont validées sur les opérations réussies : les mappings sont désormais persistés et aucun UNKNOWN_OUTCOME n’est apparu.

Cependant, le parcours nominal échoue encore sur le troisième Budget.

Avant de recommencer une qualification complète, identifie précisément la cause de ORQ_BUDGET_TRANSPORT_FAILURE.

* Retrouve l’exception HTTPX exacte : ConnectTimeout, ReadTimeout, ConnectError, RemoteProtocolError ou autre.
* Analyse les durées des trois tentatives.
* Vérifie le timeout HTTP de 5 secondes, la configuration proxy, TLS et la réutilisation des connexions HTTP.
* Vérifie si l’échec est lié au troisième appel, au scope Identity concerné ou à une indisponibilité générale.
* Reproduis le problème avec des appels LIST/GET bornés utilisant exactement le Gateway HTTPX du runtime. Compare si nécessaire avec le SDK du Mock.

Ne recrée aucun projet, aucune Identity, aucun Budget et aucun environnement pour ce diagnostic.

Une fois la cause identifiée, propose une correction minimale et durable. N’augmente pas arbitrairement les timeouts ou le nombre de retries.

Préserve toutes les corrections existantes. Aucune nouvelle migration, abstraction ou mutation distante.

Présente-moi le diagnostic avant de relancer une qualification nominale.