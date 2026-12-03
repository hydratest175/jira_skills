J’ai une proposition que je souhaite que tu évalues objectivement, sans implémentation pour l’instant.

Sur 20 résolutions DNS, j’obtiens actuellement 12 succès et 8 échecs. Puisque cette indisponibilité est intermittente, serait-il pertinent d’introduire une politique de retry bornée, potentiellement jusqu’à 10 tentatives avec un backoff progressif, spécifiquement pour les erreurs DNS et de connexion avant tout envoi de requête à Orq ?

Analyse :

* Ce que notre architecture permet déjà concernant ces retries.
* La possibilité de distinguer de manière fiable une erreur avant envoi d’une mutation d’un UNKNOWN_OUTCOME.
* La pertinence d’une politique commune aux gateways Project, Identity, Budget et aux futures ressources.
* L’articulation avec les retries et timeouts Temporal existants, sans multiplication des tentatives entre les différentes couches.
* Les bénéfices, risques et la complexité réelle d’implémentation.

L’objectif serait de rendre le provisioning résilient aux instabilités réseau sans jamais rejouer une mutation au résultat incertain.

Aucune modification de code, DNS, proxy, VPN ou infrastructure. Aucun nouveau test de provisioning. Je veux uniquement ton avis technique argumenté et ta recommandation.