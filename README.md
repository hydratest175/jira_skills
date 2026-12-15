L’objectif est de rendre le MCP Jira fiable, robuste et fonctionnel, sans surengineering et sans régression GitLab.

Le périmètre des modifications est STRICTEMENT limité au repository ALM MCP.

* Annule uniquement tes modifications CI/CD. Nous ne touchons pas à la CI/CD. Tous les tests doivent être réalisés localement.
* Conserve les améliorations pertinentes déjà implémentées : gestion des erreurs par instance, rétrocompatibilité, tools détaillés, concurrence bornée, timeouts, pagination, observabilité et tests.
* Challenge les modifications présentant un risque de régression ou une complexité inutile, notamment sur les composants partagés avec GitLab.
* Concernant les connecteurs et pseudo-PAT, implémente uniquement une protection côté MCP si elle est nécessaire et fiable. Le MCP doit ignorer les pseudo-PAT formellement identifiables sans écarter de véritables credentials. Ne te fonde pas uniquement sur une heuristique de format.
* Aucun nettoyage, aucune création, suppression, migration ou modification de documents dans Vault. Le MCP doit uniquement lire les données existantes.
* Vérifie l’ensemble des tools Jira et corrige les problèmes fonctionnels identifiés : erreurs évitables, résultats incomplets, pagination, performances, paramètres et gestion des réponses.
* Assure-toi que les résultats partiels sont explicitement identifiés et qu’un échec n’est jamais présenté comme une liste vide valide.
* Préserve les contrats existants et vérifie la non-régression GitLab.
* Exécute les tests locaux les plus complets possibles, notamment avec des mocks représentatifs de Jira, GitLab et Vault.

Tu es autorisé à poursuivre directement les implémentations et les tests locaux dans ALM MCP.

Ne modifie absolument rien dans Engineering Companion, LMC, Orq, Vault, Kubernetes ou la CI/CD. Aucun push ni déploiement. Ne réintroduis pas le Project ID.

À la fin, fournis le bilan des modifications conservées, ajoutées ou annulées, leurs justifications, les résultats des tests réellement exécutés et les éventuels blocages restants. Ne bloque pas les développements locaux sur l’impossibilité de qualifier la préproduction.