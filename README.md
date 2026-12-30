Nouvel incident après redéploiement.

Le retrait du dernier accès Engineering Companion a correctement supprimé le projet Orq. En revanche, la réattribution d'un accès à Aurélie échoue lors de la réconciliation Orq.

Le problème semble intermittent.

Ne modifie absolument aucun code, aucune configuration et ne redémarre aucun composant pour l'instant.

Identifie précisément :
- L'activité Temporal et l'appel API qui échouent.
- L'exception exacte et les logs des différentes tentatives.
- L'état réel du projet Orq, des associations PostgreSQL et de la saga après l'échec.
- Si l'erreur est réseau, vérifie la résolution DNS et la connectivité vers Orq depuis le conteneur exécutant réellement le worker.

Vérifie également que le worker exécute bien le dernier code déployé.

Distingue clairement un défaut applicatif d'un problème d'environnement, DNS, VPN ou réseau.

Présente les preuves et ton diagnostic. Ne réalise aucune correction avant notre revue.